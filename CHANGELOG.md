# Changelog

Changes are recorded by release milestone using [Semantic Versioning](https://semver.org/). Existing Git history is retained. This first entry summarizes accumulated functionality rather than retroactively inventing version tags.

## [1.0.0] — Unreleased

First planned project release. See [release notes](RELEASE_NOTES_v1.0.0.md) and the [release checklist](docs/RELEASE_CHECKLIST.md).

### Added

- Customer, partner and administrator experiences with role-based access.
- Hotel and villa discovery, date-based inventory and pricing, and booking quote and reservation flows.
- Optimistic concurrency control, bounded retry, booking idempotency keys and unpaid-booking expiration.
- VietQR/SePay payment sessions, webhook handling and reconciliation; simulated payment and refund paths for development.
- Property onboarding, room-unit assignment, partner calendar, booking operations, reviews and revenue analytics.
- Gemini-assisted chat and pricing explanations, occupancy forecasting and feedback-trained pricing models.
- PostgreSQL schema migrations, API documentation, automated backend tests, mocked browser scenarios and k6 sample performance evidence.
- Docker Compose, GitHub Actions backend CI and image delivery, and optional VPS deployment configuration.
- Engineering README, system diagrams and source-backed design notes.

### Changed

- Align backend Maven and frontend npm package versions to 1.0.0.
- Introduce a release checklist and a consistent versioning policy.

### Known limitations

- Backend CI passed after fixing integration-test isolation (193 reported, 191 passed, 2 skipped); remaining release validation is incomplete.
- Live payment/refund settlement and production readiness are not established by the source review.
- Historical performance results require a reproducible rerun; the sample error-rate totals disagree.
- Frontend Playwright tests mock API responses; the default Maven suite excludes the concurrency tag.

Future changes should be listed in an Unreleased section and assigned the next appropriate patch, minor or major version when published.
