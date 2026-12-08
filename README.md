# VLU Hotel Hub

[![Version](https://img.shields.io/badge/version-1.0.0-blue)](CHANGELOG.md)
[![Releases](https://img.shields.io/github/v/release/TuanAnh2483/hotel_booking?display_name=tag&sort=semver)](https://github.com/TuanAnh2483/hotel_booking/releases)

[![Backend CI](https://github.com/TuanAnh2483/hotel_booking/actions/workflows/ci.yml/badge.svg)](https://github.com/TuanAnh2483/hotel_booking/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-17-007396)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.2-6DB33F)
![React](https://img.shields.io/badge/React-19-087EA4)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1)

A full-stack hotel booking marketplace connecting travelers, accommodation partners, and platform administrators. It combines date-based availability, transactional reservations, bank-transfer payment reconciliation, property operations, and AI-assisted pricing and customer support.

[Architecture & diagrams](docs/system-architecture.md) · [Engineering decisions & verification](docs/engineering-notes.md) · [AI internals](docs/ai-architecture.md) · [API smoke tests](backend/docs/postman/README.md)

**Release status:** Version 1.0.0 metadata is prepared for the first project milestone. Backend CI passed on `a91c244` (193 tests reported, 191 passed, 2 skipped). Publication is pending remaining release checks; see [release checklist](docs/RELEASE_CHECKLIST.md) and [release notes](RELEASE_NOTES_v1.0.0.md).

## Product capabilities

| Actor | Workflows |
| --- | --- |
| Customer | Search and filter properties, inspect availability and rates, quote and reserve stays, pay via VietQR/SePay, manage bookings, request refunds, leave reviews |
| Partner | Onboarding, property and room management, physical room-unit assignment, availability and pricing calendar, check-in/check-out, refund review, revenue analytics, AI price suggestions |
| Administrator | Partner approval, user and property management, review moderation, system dashboard and audit records |

The frontend provides separate customer, partner, and administrator experiences, with Vietnamese and English translation resources. Hotels and villas are represented in the booking domain.

## System architecture

```mermaid
flowchart LR
    U["Customer / Partner / Admin"] --> WEB["React 19 / Vite"]
    WEB -->|"REST / SSE"| API
    subgraph BE["Spring Boot modular backend"]
        API["Controllers + JWT security"] --> B["Booking & inventory"]
        API --> P["Property & partner operations"]
        API --> A["Chat & pricing"]
        B --> PAY["Payment & refund"]
        B --> DB[(PostgreSQL)]
        P --> DB
        A --> DB
        PAY --> DB
    end
    PAY <-->|"Webhook / reconciliation"| SEP["SePay / VietQR"]
    A <--> GEM["Gemini API"]
    P --> IMG["Local / Cloudinary / S3"]
    API --> MAIL["Email providers"]
    WEB --> MAP["Leaflet / OpenStreetMap"]
```

The backend is a single deployable, layered Spring Boot application, not a microservice system. REST controllers delegate to domain services and JPA repositories. PostgreSQL is the transactional store; Flyway manages versioned schema changes. Docker Compose also provisions Redis (its presence alone does not establish active distributed caching).

## Engineering highlights

| Problem | Implementation |
| --- | --- |
| Concurrent reservations | Per-room, per-date inventory with JPA optimistic locking; booking creation retries up to three transactional attempts |
| Duplicate client requests | Optional booking idempotency key with a database uniqueness constraint and user-scoped replay lookup |
| Unpaid reservations | Pending-payment holds, expiration processing and inventory release |
| Payment consistency | QR payment sessions, API-key-verified SePay webhooks, gateway transaction deduplication, amount/state checks and reconciliation fallback |
| Accommodation operations | Separate room types, physical units and date-range assignments; daily rates and inventory |
| Access control | JWT, refresh tokens, method-level role checks, partner ownership checks, email verification and password reset |
| AI-assisted operations | Gemini function calling with confirmation for supported write actions; rule-based pricing, occupancy forecasts and feedback-trained logistic regression |
| Delivery | Maven CI, JAR artifacts, Docker image publishing to GHCR, optional VPS deployment and health check |

See [design decisions and trade-offs](docs/engineering-notes.md) and [booking, payment, ERD and delivery diagrams](docs/system-architecture.md).

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite 8, React Router, TanStack Query, Axios, React Hook Form, Zod, Tailwind CSS, Leaflet |
| Backend | Java 17, Spring Boot 4.0.2, Spring Security, Spring Data JPA, Maven, OpenAPI |
| Data & integrations | PostgreSQL 16, Flyway, SePay/VietQR, Gemini, Cloudinary/S3/local storage, Google sign-in, SMTP/Resend |
| Quality & delivery | JUnit, H2, Testcontainers PostgreSQL, Playwright, Postman, k6, GitHub Actions, Docker, Qodana configuration |

## Run locally

**Prerequisites:** Git, Docker with Compose, Node.js compatible with Vite 8 (use Node 22.12+), and Java 17 for host-side Maven commands.

Clone and prepare configuration (PowerShell, from the repository root):

```powershell
git clone https://github.com/TuanAnh2483/hotel_booking.git
cd hotel_booking
Copy-Item backend/.env.example backend/.env
Copy-Item frontend/.env.example frontend/.env
```

Edit the backend environment before startup. For the bundled Compose database, use:

| Variable | Local configuration |
| --- | --- |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://postgres:5432/hotel_db` |
| `SPRING_DATASOURCE_USERNAME` / `SPRING_DATASOURCE_PASSWORD` | Match the local PostgreSQL service in Compose |
| `JWT_SECRET` | Generate a private random secret of at least 32 bytes |
| `JPA_DDL_AUTO` | `validate` for the migration-managed schema |
| `UPLOAD_PROVIDER` / `UPLOAD_CLOUDINARY_ENABLED` | `local` / `false` for local files |
| `ADMIN_PASSWORD` | Set a private strong password if seeding an administrator |
| Mail, payment and AI settings | Configure from the environment template for the integrations you intend to exercise |

Supply required placeholders in [application.yaml](backend/src/main/resources/application.yaml), including mail and payment settings even if an integration is not being exercised. Do not use live payment credentials in local tests. For local-only email verification without SMTP, follow the [Postman guide](backend/docs/postman/README.md). Disable debug tokens and bootstrap credentials in deployed environments. Do not commit populated environment files.

```powershell
docker compose up -d --build
docker compose logs -f app
```

In another terminal:

```powershell
cd frontend
npm ci
npm run dev
```

| Interface | URL |
| --- | --- |
| Web application | http://localhost:5173 |
| API health | http://localhost:8080/api/v1/health |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI document | http://localhost:8080/v3/api-docs |

Vite proxies `/api` and `/uploads` to the local backend. For a separate API origin set `VITE_API_BASE_URL` and configure backend CORS. A fresh database needs property/room data before customer booking flows can be exercised; use the onboarding and inventory steps in the Postman guide.

## API and verification

Selected endpoints (versioned routes; legacy aliases are also present):

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/v1/auth/login` | Authenticate |
| GET | `/api/v1/hotels/search` | Search properties |
| GET | `/api/v1/hotels/{id}/available-rooms` | Stay availability |
| POST | `/api/v1/bookings/quote` | Price without reserving |
| POST | `/api/v1/bookings` | Reserve and create booking |
| POST | `/api/v1/bookings/{id}/payment-session` | QR payment session |
| POST | `/api/v1/payments/webhooks/sepay` | Provider notification |
| POST | `/api/v1/bookings/{id}/payment-session/reconcile` | Reconcile payment |

```powershell
# Backend (from repository root; Docker needed for PostgreSQL integration tests)
cd backend
.\mvnw.cmd clean verify

# Frontend (from repository root)
cd frontend
npm ci
npm run lint
npm run build
npx playwright install chromium
npm run test:e2e
```

The default Maven test configuration excludes the `concurrency` tag. To include it, run `mvn clean verify -Dtest.tags.exclude=none` (or use the Maven wrapper). Playwright golden-path scenarios use mocked API responses, rather than proving a live full-stack transaction. See [verification scope](docs/engineering-notes.md#verification).

## Performance evidence

The repository contains a [k6 sample report](performance/k6-sample-results.md) dated June 10, 2026, describing a two-minute local run with 100 peak virtual users and 8,742 requests.

| Metric | Reported p95 | Configured target |
| --- | ---: | ---: |
| Overall HTTP | 487 ms | 2,000 ms |
| Hotel search | 312 ms | 1,500 ms |
| Booking creation | 891 ms | 3,000 ms |

These are historical, self-reported sample measurements, not independently reproduced results or a production SLA. The report contains inconsistent error-rate totals; that metric is intentionally omitted until reconciled. The [k6 script](performance/k6-load-test.js) is available for repeatable local testing with a dedicated test account and valid stay dates.

## Repository layout

```text
backend/       Spring Boot application, migrations, integration tests, API docs
frontend/      React application, role-based pages, Playwright tests
docs/          System design and AI architecture
performance/   k6 load-test script and sample report
.github/       CI, image delivery and code-quality workflows
```

## Current boundaries

- The source includes real SePay integration code and a simulated payment path; live settlement and refunds must be verified separately with a configured provider.
- CI builds and tests the backend. Frontend lint/build/E2E are documented local commands; they are not claimed as CI gates.
- The deployment workflow contains a conditional VPS job; this is not evidence of a running public production deployment.
- Further work: publish reproducible benchmark output, exercise real-provider and concurrent edge cases, add frontend CI, and validate operational readiness (monitoring, backups, secret management and recovery).

## Documentation

| Document | Contents |
| --- | --- |
| [System architecture](docs/system-architecture.md) | Component view, domain ERD, booking/payment sequences, state machine and CI/CD |
| [Engineering notes](docs/engineering-notes.md) | Source-backed decisions, test coverage scope, limitations and next steps |
| [AI architecture](docs/ai-architecture.md) | Chat orchestration and pricing model internals |
| [Postman smoke guide](backend/docs/postman/README.md) | Setup and role-based API walkthrough |
| [Pre-deployment smoke](backend/docs/predeploy-real-smoke.md) | Integration and configuration checks |

Maintained in [TuanAnh2483/hotel_booking](https://github.com/TuanAnh2483/hotel_booking).
