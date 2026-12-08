# System architecture

[Back to README](../README.md) · [Engineering notes](engineering-notes.md) · [AI architecture](ai-architecture.md)

These diagrams describe selected implementation paths in the repository, rather than a proposed microservice architecture. Code and migrations remain authoritative.

## 1. Component view

```mermaid
flowchart TB
    C["Customer"] --> SPA
    P["Partner"] --> SPA
    A["Administrator"] --> SPA
    SPA["React SPA: routes, auth context, query hooks, Axios"] --> REST
    subgraph App["Java 17 / Spring Boot 4"]
        REST["REST controllers / JWT / validation"] --> AUTH["Auth, user, onboarding"]
        REST --> CAT["Hotel search, catalog, reviews"]
        REST --> BOOK["Booking, inventory, expiration"]
        REST --> OPS["Partner operations, room assignments"]
        REST --> AI["Chat and pricing"]
        BOOK --> PAY["Payment and refund services"]
        AUTH --> JPA
        CAT --> JPA
        BOOK --> JPA
        OPS --> JPA
        PAY --> JPA
        AI --> JPA
        JPA["Spring Data JPA repositories"]
    end
    JPA --> PG[(PostgreSQL 16)]
    F["Flyway V1–V7"] --> PG
    PAY <-->|"Webhook / API"| SEP["SePay / VietQR"]
    AUTH --> EMAIL["SMTP / Resend"]
    AI <--> GEM["Gemini"]
    OPS --> IMG["Storage provider router"]
    IMG --> LOCAL["Local files"]
    IMG --> CLOUD["Cloudinary"]
    IMG --> S3["S3"]
    SPA --> MAP["Leaflet / OSM / Nominatim"]
```

Redis 7 is defined in root Compose; the diagram does not assert that every read uses it. See [Compose](../docker-compose.yml), [backend dependencies](../backend/pom.xml), [frontend dependencies](../frontend/package.json) and [application configuration](../backend/src/main/resources/application.yaml).

## 2. Domain data model

Selected physical relationships from [V1](../backend/src/main/resources/db/migration/V1__initial_schema.sql), [V4](../backend/src/main/resources/db/migration/V4__add_booking_idempotency_key.sql) and [V6](../backend/src/main/resources/db/migration/V6__room_unit_assignment.sql). The dashed customer-booking relationship is logical: V1 stores bookings.user_id without a declared foreign key. This is a compact domain view, not a complete database dump.

```mermaid
erDiagram
    USERS ||--o{ HOTELS : owns
    USERS ||..o{ BOOKINGS : places
    HOTELS ||--o{ ROOMS : offers
    ROOMS ||--o{ ROOM_UNITS : contains
    ROOMS ||--o{ DAILY_INVENTORY : availability
    ROOMS ||--o{ DAILY_RATES : pricing
    BOOKINGS ||--o{ BOOKING_ITEMS : contains
    ROOMS ||--o{ BOOKING_ITEMS : selected
    BOOKINGS o|--o{ BOOKING_CONTACT : contact_records
    BOOKINGS ||--o{ PAYMENT_TRANSACTIONS : records
    BOOKINGS ||--o| REFUND_REQUESTS : may_have
    BOOKINGS ||--o| HOTEL_REVIEWS : may_receive
    HOTELS ||--o{ HOTEL_REVIEWS : receives
    USERS ||--o{ PARTNER_APPLICATION : submits
    ROOM_UNITS ||--o{ ROOM_UNIT_ASSIGNMENT : allocated
    BOOKINGS o|--o{ ROOM_UNIT_ASSIGNMENT : linked
    DAILY_INVENTORY {
        bigint room_id PK, FK
        date date PK
        int available_rooms
        int blocked_rooms
        int version
    }
    BOOKINGS {
        bigint id PK
        bigint user_id
        date check_in
        date check_out
        string status
        string idempotency_key UK
    }
    BOOKING_ITEMS {
        bigint id PK
        bigint booking_id FK
        bigint room_type_id FK
    }
    PAYMENT_TRANSACTIONS {
        bigint id PK
        bigint booking_id FK
        string payment_code UK
        string gateway_transaction_id UK
        string status
    }
```

The application treats contact as a single primary contact via JPA. The physical V1 schema does not express every application-level invariant. Daily inventory and rates use composite room/date keys; physical unit assignments represent a separate operational concern from room-type availability.

## 3. Reservation and concurrency

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant API as BookingController
    participant S as BookingServiceImpl
    participant I as InventoryService
    participant DB as PostgreSQL
    C->>API: POST /api/v1/bookings/quote
    API->>S: validate stay and calculate price
    S->>DB: read room, availability and rates
    S-->>C: quote (no reservation)
    C->>API: POST /api/v1/bookings (idempotency key)
    API->>S: createBooking
    loop Up to 3 attempts on optimistic-lock conflict
        S->>DB: lookup key and user
        alt Existing booking found
            DB-->>S: existing booking
        else New reservation
            S->>I: reserve inventory for stay
            I->>DB: update versioned daily inventory
            S->>DB: persist booking, contact and items
            Note over S,DB: One transactional attempt; conflict rolls back
        end
    end
    S-->>C: existing or new PENDING_PAYMENT booking
```

Source: [BookingServiceImpl](../backend/src/main/java/com/hotel/hotel_backend/service/impl/BookingServiceImpl.java), [InventoryServiceImpl](../backend/src/main/java/com/hotel/hotel_backend/service/impl/InventoryServiceImpl.java), [DailyInventory](../backend/src/main/java/com/hotel/hotel_backend/entity/DailyInventory.java). The diagram abstracts response and retry error details; it does not claim unlimited retry or exactly-once distributed execution.

## 4. Payment and reconciliation

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant API as Booking API
    participant G as BookingPaymentGatewayService
    participant DB as PostgreSQL
    participant S as SePay
    C->>API: Create payment session
    API->>G: create or reuse pending session
    G->>DB: store payment transaction and code
    G-->>C: QR / transfer information
    C->>S: Bank transfer
    S->>G: SePay webhook
    G->>G: Verify API key and deduplicate provider transaction
    G->>DB: Find pending transaction and booking
    alt Valid amount and payable booking
        G->>DB: Mark transaction SUCCESS and booking CONFIRMED
    else Duplicate or invalid / expired payment
        G->>G: Ignore replay or handle invalid state
    end
    opt Webhook missed
        C->>API: Reconcile payment
        API->>G: reconcilePayment
        G->>S: Query transaction API
        G->>DB: Apply shared confirmation logic if valid
    end
    C->>API: Read booking / payment status
```

The application does not treat a browser redirect as proof of settlement. The simulated pay endpoint is a separate path. Source: [gateway service](../backend/src/main/java/com/hotel/hotel_backend/service/BookingPaymentGatewayService.java), [webhook controller](../backend/src/main/java/com/hotel/hotel_backend/controller/PaymentWebhookController.java).

## 5. Booking lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT: create and reserve
    PENDING_PAYMENT --> CONFIRMED: valid payment
    PENDING_PAYMENT --> CANCELLED: expire or cancel
    CONFIRMED --> CHECKED_IN: partner check-in
    CHECKED_IN --> COMPLETED: partner completion
    CONFIRMED --> COMPLETED: allowed direct completion
    CONFIRMED --> CANCELLED: eligible cancellation
    CONFIRMED --> REFUNDED: eligible refund
```

Selected lifecycle transitions; not an exhaustive authorization or cancellation-policy matrix. Refunds have their own request state and policy calculations. See [BookingStatus](../backend/src/main/java/com/hotel/hotel_backend/entity/BookingStatus.java), [PartnerBookingService](../backend/src/main/java/com/hotel/hotel_backend/service/PartnerBookingService.java), [RefundRequestService](../backend/src/main/java/com/hotel/hotel_backend/service/RefundRequestService.java).

## 6. AI subsystems

```mermaid
flowchart LR
    U["Chat widget"] --> CS["ChatService"]
    CS <--> G["Gemini function calling"]
    CS --> R{"Write action?"}
    R -->|Yes| CONF["Pending action + user confirmation"]
    R -->|Read| TOOLS["Role-specific tools"]
    CONF -->|Confirmed| TOOLS
    TOOLS --> DOM["Existing domain services"]
    P["Partner pricing UI"] --> S["PriceSuggestionService"]
    S --> O["Occupancy forecast"]
    O --> E["Pricing rules + trained logistic model"]
    E --> V["Suggested price"]
    S --> X["Gemini explanation / rule fallback"]
    V --> P
    X --> P
    P --> F["Price feedback"]
    F --> M["Model training"]
    M --> E
```

Pricing recommendation and language explanation are separate concerns. The model is a feedback-driven logistic regression implementation, not a claimed large-scale custom LLM. See [detailed AI diagrams](ai-architecture.md).

## 7. Delivery pipeline

```mermaid
flowchart LR
    A["Push / PR to main or master"] --> B["GitHub Actions CI"]
    B --> C["Maven clean package + tests"]
    C --> D["Upload JAR artifact"]
    C -->|Successful CI| E["CD: build Docker image"]
    E --> F["GHCR: tags and SHA"]
    F --> G{"DEPLOY_ENABLED?"}
    G -->|true| H["SSH deploy to VPS"]
    H --> I["HTTP health check"]
    G -->|otherwise| J["Deployment skipped"]
    K["Manual CD dispatch"] --> E
```

Configured workflow, not evidence of deployment. The manual dispatch path does not require a preceding successful CI run. See [CI](../.github/workflows/ci.yml) and [CD](../.github/workflows/cd.yml).
