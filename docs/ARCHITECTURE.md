# Architecture and Engineering Decisions

## Bounded contexts
- **Identity & Player:** authentication, profile, role permissions.
- **Location & Place:** geospatial search, curated shop records, verified status, provenance.
- **Discovery & Collection:** species observation/unlock, separate `discovered` vs `owned`.
- **Quest & Rewards:** immutable XP ledger, cooldowns and achievements.
- **Knowledge:** source-backed structured content, review and versioned publication.
- **Aquarium & Companion:** user-owned tanks/fish, care events and photo timeline.
- **Media:** signed upload, validation, size quotas and thumbnails.
- **Partner/Admin:** claim evidence, verification and audit logs.

## Reference deployment
Flutter → HTTPS API (ASP.NET Core modular monolith) → PostgreSQL + PostGIS.
Object storage for media, admin UI using same API with RBAC. Scheduled jobs only for time-based tasks. Keep deployment simple and observable before extracting shared packages.

## Privacy and abuse
MVP location access while app in use only. Nearby search may use a coarse location, while optional check-in sends coordinates transiently to server and stores only normalized outcome, place ID and timestamp where feasible. Prevent GPS replay/spoof at best effort through server distance, cooldown, velocity sanity checks and partner QR for high-value check-ins. Make clear GPS check-in is not perfect proof of in-store visit.

## Important constraints
- Never use prohibited scraped maps/places for persistence. Confirm OpenStreetMap and map tile usage licenses/attribution, and provider costs.
- Place status and inventory are not live unless verified/updated by partner.
- API resources filtered by authenticated owner and role.
- Reward idempotency must withstand retries/concurrency.
- Quests encourage observation and learning, never unsafe care.
- Source-backed content with human approval, uncertainty notes and publication version.
- Content and image licensing, privacy deletion/export flows before public launch.

## Candidate ADRs
1. Flutter vs native mobile (Flutter currently preferred).
2. Identity provider vs self-hosted identity.
3. Map tile/geocoding vendor and budget.
4. Database migrations and API versioning.
5. Blob storage/retention.
6. Knowledge format: JSON Schema + references + human approval.
7. Event ledger patterns and abuse thresholds.

## Observability
Structured logs with trace IDs, health endpoints, API latency/error rate, geo query performance, upload failures, check-in validation failures, quest ledger duplicates, publish audit, Crashlytics or equivalent. Define PII redaction before log collection.

## CI/CD
Lint/format, unit tests, API integration tests against PostGIS, migration safety checks, dependency scanning, container build, preview deploy, backup/restore checks. Use no production credentials in CI logs.
