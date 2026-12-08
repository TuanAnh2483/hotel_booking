# VLU Hotel Hub — v1.0.0 release notes

**Status: prepared, not yet published.**

This first release consolidates the existing project capabilities into a versioned snapshot without rewriting or squashing the prior development history. It represents a project milestone, not a production service-level guarantee.

## Highlights

| Area | Scope |
| --- | --- |
| Marketplace | Customer search, availability, booking, reviews and refund requests |
| Partner operations | Onboarding, accommodation management, rates, inventory, room assignment and analytics |
| Administration | Partner approval, user/property management and review moderation |
| Reliability | Transactional booking, optimistic locking, bounded retries, idempotency and reservation expiration |
| Payments | VietQR/SePay sessions, webhook verification, deduplication and reconciliation |
| AI | Gemini function calling, rule-based and feedback-trained pricing, occupancy forecasting |
| Delivery | Docker, GitHub Actions CI, GHCR image publishing and optional VPS deployment |
| Documentation | README, architecture, ERD, booking/payment sequences, state machine and engineering notes |

## Verification status

The source revision immediately before release preparation was [35553af](https://github.com/TuanAnh2483/hotel_booking/commit/35553af3707044c2f5b3b4deae29b58a5bc83f06). Its [backend CI run](https://github.com/TuanAnh2483/hotel_booking/actions/runs/48129951186) reported 193 tests, 0 assertion failures, 14 errors and 2 skipped tests (177 passed by subtraction). The errors occurred in setup for AuthFlowIntegrationTest and HotelDetailIntegrationTest, involving H2 foreign-key constraints. This is evidence of a test setup problem, not proof that the application itself is defect-free.

Following the H2 test-isolation fix ([PR #5](https://github.com/TuanAnh2483/hotel_booking/pull/5)), the [backend CI run](https://github.com/TuanAnh2483/hotel_booking/actions/runs/48139836404) for commit `a91c244` completed successfully: 193 tests reported, 191 passed, 0 failures, 0 errors and 2 skipped. The default suite still excludes concurrency-tagged tests; this does not establish frontend or live-provider acceptance.

No new benchmark or live settlement verification was executed as part of preparing these release files. Do not claim full release acceptance or production readiness. See the [release checklist](docs/RELEASE_CHECKLIST.md).

## Upgrade and installation

For fresh installations follow the [README](README.md#run-locally). For an existing database, back up the data and validate Flyway baseline assumptions before migration. This release-preparation change aligns package metadata only; it does not intentionally change the database schema or business logic.

## Versioning

- Backend Maven artifact: 1.0.0
- Frontend package and root lockfile entry: 1.0.0
- Planned annotated Git tag: `v1.0.0`
- Release title: `VLU Hotel Hub v1.0.0`

After the tag is published, preserve it as an immutable reference. Use patch versions for compatible fixes, minor versions for compatible functionality and major versions for breaking public-interface changes.

See [changelog](CHANGELOG.md), [architecture](docs/system-architecture.md) and [engineering notes](docs/engineering-notes.md).
