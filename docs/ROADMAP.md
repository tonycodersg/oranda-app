# Oranda Phased Roadmap

Status: design proposal. Complexity and duration are estimates and must be refined after technical discovery.

## Phase P0 — Foundations (backend-led)
**Objective:** reproducible development environment and publishable knowledge governance.
- Set up .NET solution, API contract/OpenAPI, health endpoints, structured logging, DI and tests.
- PostgreSQL + PostGIS, migrations, seed mechanism and geo index.
- Define auth identity, player, species/place, collection, quest/event schema and idempotency.
- Knowledge pipeline: source registry, claim evidence, reviewer approval, immutable published version; build schema validators.
- Admin review shell and seed of *verified* HCMC places/species (use allowed data and check licensing).
**Exit:** CI green, 1-command dev bootstrap, seed import idempotent, no unreviewed knowledge published.

## Phase P1 — Lean MVP: Explore → Collect
**Objective:** test whether non-keepers visit and discover real fish shops.
- Public nearby places search with pagination, distance, place details, verification timestamp.
- Check-in with consented foreground GPS, server-side radius validation and cooldown; pilot QR confirmation when partners support it.
- Species discovery: user-selected species + photo evidence (optional); do not claim automatic computer vision verification.
- Discovered species collection distinct from owned fish.
- Event-driven quest and XP ledger with exactly-once award semantics per idempotency key.
- Metrics for activation, D1/D7, repeat visits, and abuse; pilot partner outreach.
**Exit:** exploratory journey works end-to-end on real device; meaningful engagement after pilot; documented false check-in limitations.

## Phase P2 — Learn + Care
- Beginner Academy from published knowledge only; version-locked quiz answers.
- Aquarium and owned-fish registration, photos and growth timeline.
- Safe care schedules based on user settings and verified constraints; avoid reward for feeding frequency.
- Notification preferences and opt-out.
**Exit:** fishkeeping content audit; no invented health diagnosis; clear analytics separation between explorers and keepers.

## Phase P3 — Partner ecosystem
- Shop claim verification with evidence and manual moderation.
- Shop update workflows; optional inventory with freshness/availability labels.
- Limited events and sponsored quests with transparent labeling, anti-spam.
- Basic partner analytics, privacy and moderation policy.
**Exit:** several active pilot partners; demonstrable value without incentivizing animal impulse purchases.

## Phase P4 — On-device vision (research gate)
- Gather explicitly consented, licensed dataset with label provenance and delete controls.
- Benchmark fish object detection on fish shops and home aquaria; export ONNX/TFLite/CoreML depending target platform.
- Evaluate latency, battery, low light, false positives, privacy. Keep manual fallback.
- Optional species classification as experimental; never equate detection with individual identity.
**Exit:** measured accuracy on held-out device/shop tanks and practical on-device performance.

## Phase P5 — Research / growth
- Individual Fish Re-ID using temporal appearance data, explicit uncertainty and manual correction.
- AR overlays, IoT telemetry (optional), internationalization, expanded community features.
- Re-evaluate operational and legal costs before scale.

## Non-goals for P1
Custom LLM per scan, microservices, Kafka, advanced 3D aquarium, real-time inventory guarantees, fish diagnosis, automated seller ranking, background geolocation, cash-value rewards.

## Delivery order and dependencies
Backend P0 API/contracts → mobile shell → place discovery → check-in → collection/XP → pilot. Knowledge review can run in parallel, but published species data is a prerequisite for Learn. Partner and AI phases must not block MVP.

## Product experimentation
Primary hypotheses: (H1) explorers discover places without owning fish; (H2) users complete ethical check-ins and unlock real species; (H3) owners use fish journal; (H4) participating shops see useful visits. Track funnel events with minimal private data and no raw precise coordinates in analytics.
