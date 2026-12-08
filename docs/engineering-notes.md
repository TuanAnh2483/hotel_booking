# Engineering decisions and verification

[Back to README](../README.md) · [System architecture](system-architecture.md)

This document records implementation choices inferred from the source tree and their trade-offs. It is not a retrospective claim about individual authorship or a production certification.

## Design decisions

| Decision | Rationale / benefit | Trade-off and follow-up |
| --- | --- | --- |
| Single layered backend | Keep reservation, payment and partner operations close to their transactional data | Scale as one process; extract services only if requirements justify it |
| Date-level inventory | Availability must hold across the whole stay rather than a single room counter | More rows and contention for popular dates; test overlapping stays |
| Quote separate from reservation | Allow price/availability checks without blocking inventory | Price and availability can change before booking; revalidate on creation |
| Optimistic concurrency | Versioned inventory plus bounded retry handles competing writes | Conflicts can exhaust retry budget; validate contention against real PostgreSQL |
| Idempotent creation | Replay lookup for a client key avoids reserving twice on a repeated completed request | Unique key is global while lookup includes user ID; test simultaneous duplicate submissions and cross-user collision handling |
| Payment session + webhook | Confirm using provider evidence rather than browser success | Reconciliation, late transfers and refunds require operational procedures |
| Role and ownership checks | Restrict customer, partner and admin operations | Test horizontal authorization and token lifecycle, not just role names |
| Room type vs physical room unit | Sell capacity independently of operational assignment | Check assignment overlap and inventory/calendar consistency |
| Pricing model + generated explanation | Separate numerical price calculation from language generation, with fallback | Sparse feedback and changing demand can reduce reliability; track model quality |
| Versioned migrations | Reproducible schema evolution for new and existing databases | Baseline and legacy schemas require deliberate validation before upgrade |

## Verification

The repository contains the following test layers. Presence of code is not a claim that all tests currently pass.

| Layer | Evidence | Scope |
| --- | --- | --- |
| Service tests | [service tests](../backend/src/test/java/com/hotel/hotel_backend/service) | Booking concurrency and refund calculation |
| API integration | [controller tests](../backend/src/test/java/com/hotel/hotel_backend/controller) | Auth, search, booking, refunds, reviews, partner/admin operations, room assignment and villa flow |
| Real PostgreSQL | [pg tests](../backend/src/test/java/com/hotel/hotel_backend/pg) | Constraints, reservation concurrency, cancellation, webhook confirmation and pricing feedback |
| Browser UI | [Playwright spec](../frontend/tests/e2e/golden-path.spec.js) | Eight declared golden-path scenarios; APIs are mocked by [fixtures](../frontend/tests/e2e/fixtures.js) |
| Manual API | [Postman collection](../backend/docs/postman/hotel-backend-manual-smoke.postman_collection.json) | Role-based smoke and setup |
| Load | [k6 script](../performance/k6-load-test.js), [sample report](../performance/k6-sample-results.md) | Historical local measurements, not production |
| Build and delivery | [CI](../.github/workflows/ci.yml), [CD](../.github/workflows/cd.yml) | Backend build/test, artifact and image publishing; conditional VPS deployment |

At the reviewed source revision, the Maven POM excludes the `concurrency` tag by default. Run with `-Dtest.tags.exclude=none` to explicitly include tagged concurrency tests. Docker must be available for PostgreSQL Testcontainers; external-provider tests may require additional configuration.

### Reproducibility gaps

- The sample performance report lists 0.31% HTTP failures in its summary and 0.07% in its detailed section. Re-run k6 and retain raw output before quoting a failure rate; also reconcile scenario counts and request totals.
- The legacy [manual database guide](../backend/docs/db/README.md) says Flyway is not used. Current application configuration enables Flyway and includes V1–V7; follow the current migrations for fresh databases and inspect legacy baseline assumptions before upgrades.
- Older booking and payment plans describe intermediate implementations; use current controllers/services as the API authority.
- Root Compose includes Redis, but its presence does not demonstrate cache use, eviction correctness or distributed session management.
- Frontend CI coverage, successful live-provider settlement, production deployment, load capacity and current test pass counts are not established by this documentation review.

## Review checklist

Before claiming deployment readiness:

- Run backend default and tagged concurrency suites; retain test reports tied to a commit SHA.
- Run frontend lint, build and browser tests; add a live backend smoke path to complement mocked UI scenarios.
- Test duplicate webhook delivery, incorrect payment amount, expired booking, simultaneous booking requests and cross-account access.
- Exercise provider reconciliation and refund settlement in a safe test environment; document manual exception handling.
- Confirm schema migration from clean and representative legacy databases, backup and restore.
- Use production-specific credentials, restrict network access, disable debug-token exposure, configure monitoring and define recovery targets.
- Re-run performance tests with a documented dataset, environment, commit and raw results; distinguish test targets from service-level commitments.

## Source map

| Concern | Primary source |
| --- | --- |
| Application configuration | [application.yaml](../backend/src/main/resources/application.yaml) |
| Booking transaction | [BookingServiceImpl](../backend/src/main/java/com/hotel/hotel_backend/service/impl/BookingServiceImpl.java) |
| Inventory version | [DailyInventory](../backend/src/main/java/com/hotel/hotel_backend/entity/DailyInventory.java) |
| Payment | [BookingPaymentGatewayService](../backend/src/main/java/com/hotel/hotel_backend/service/BookingPaymentGatewayService.java) |
| Security | [SecurityConfig](../backend/src/main/java/com/hotel/hotel_backend/security/SecurityConfig.java) |
| Schema | [Flyway migrations](../backend/src/main/resources/db/migration) |
| AI | [AI architecture](ai-architecture.md), [pricing services](../backend/src/main/java/com/hotel/hotel_backend/service/price) |
| Frontend routing | [App.jsx](../frontend/src/App.jsx) |

Reviewed source revision: [3c39d9a](https://github.com/TuanAnh2483/hotel_booking/tree/3c39d9a470133797e691b245a92e692d58134c3a). Documentation-only review: no application build, live integration test or benchmark was executed as part of this change.
