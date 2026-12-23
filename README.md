# Oranda — API, Admin & Knowledge Platform

Oranda is a location-based aquatic hobby discovery and real-fish companion game. Players can explore aquarium shops without owning fish, discover species, learn verified fishkeeping knowledge, and eventually register real fish as companions.

> Status: **planning / pre-implementation**. The repository currently has no application code. This README documents the proposed architecture, not a working implementation.

## Repositories and responsibilities
- **[oranda-app](https://github.com/tonycodersg/oranda-app)** — ASP.NET Core backend, admin/partner portal, verified knowledge pipeline, spatial data, gamification, infrastructure.
- **[oranda-mobile-app](https://github.com/tonycodersg/oranda-mobile-app)** — Flutter mobile client for Explorer and Fish Keeper journeys.

## Product pillars
1. **Explore** — locate verified aquarium shops/exhibitions, open place details, and check in with GPS + on-site QR when available.
2. **Learn** — consume reviewed species profiles, beginner guides, and knowledge-based quizzes.
3. **Collect** — unlock *discovered species* independently of owning a real fish.
4. **Care** — register real fish/tanks, log observations, and build a photo timeline without incentivizing harmful care actions.

## Release phases
| Phase | Goal | Core deliverable |
| --- | --- | --- |
| P0 | Foundation & knowledge governance | APIs, auth, schema, seed pipeline, admin review and telemetry |
| P1 (lean MVP) | Validate Explore → Collect | HCMC location map, place details, GPS/QR check-in, species catalog, collection, XP |
| P2 | Learn & companion | Fishkeeping academy, onboarding, aquarium/fish profile, safe care events, timeline |
| P3 | Partner growth | Claim workflow, moderation, inventory, events, analytics |
| P4 | Optional intelligence | On-device detection/classification experiments; no LLM in user scan path |
| P5 | Expansion | Re-ID research, AR, IoT, multi-region (gated by evidence) |

See [roadmap](docs/ROADMAP.md), [architecture](docs/ARCHITECTURE.md), [domain contracts](docs/DOMAIN_CONTRACTS.md), and [knowledge governance](docs/KNOWLEDGE_GOVERNANCE.md).

## Proposed technology (ADRs required before implementation)
- ASP.NET Core modular monolith; PostgreSQL + PostGIS; EF Core.
- Admin frontend: Angular **candidate**, pending setup decision.
- Object storage: S3-compatible (Cloudflare R2 candidate), private originals + transformed thumbnails.
- Map client: MapLibre; location backend must not depend on a specific tile vendor.
- Background jobs: initially hosted jobs or Hangfire, only when necessary.
- Deploy: Docker Compose on an appropriately secured VPS, HTTPS, backups, telemetry.
- No paid LLM inference required for user-facing MVP flows.

## Suggested domain modules
Identity, Player, Places, Discovery, Species, Collection, Quest, Rewards, Knowledge, Aquarium, Media, Partner, Admin/Audit.

## Local development (planned, not yet available)
The setup issue will introduce a pinned .NET SDK, Docker Compose services for PostgreSQL/PostGIS, migrations, seed commands, tests, linting, and secrets via environment variables. Do not assume `dotnet run` works until the bootstrap issue is complete.

## Security, privacy and content requirements
- Location opt-in, foreground-only for MVP. Avoid storing continuous location history.
- Check-in is anti-fraud best-effort, not authoritative proof of shop attendance; require on-site rotating QR for premium rewards later.
- No copied Pokémon branding/artwork or scraping restricted location datasets.
- Source-verified knowledge, human review, citation/version tracking; do not label model-generated material as verified solely on AI judgment.
- Health/medication/dosing advice requires stronger professional review; do not award XP for overfeeding or unnecessary water changes.
- AuthZ on player-owned resources; quotas/media validation, signed uploads, rate limiting, audit trails, backup/restore drills.
- Do not commit access keys, private maps/API tokens or copyrighted fish imagery.

## Workflow
Work from [GitHub issues](../../issues); create feature branches and PRs with acceptance criteria, automated tests and migration notes. Scope phases sequentially and keep optional AI out of P1's critical path.

## MVP success signals (hypotheses, not industry benchmarks)
Pilot with ~30–50 users in HCMC. Measure onboarding completion, first place discovery, first valid check-in, first species unlock, D1/D7 retention, and shop interest. Define baselines and stop/go gates before P3.

## Documents
- [ROADMAP](docs/ROADMAP.md)
- [ARCHITECTURE](docs/ARCHITECTURE.md)
- [DOMAIN_CONTRACTS](docs/DOMAIN_CONTRACTS.md)
- [KNOWLEDGE_GOVERNANCE](docs/KNOWLEDGE_GOVERNANCE.md)
- [PHASE_PLAYBOOK](docs/PHASE_PLAYBOOK.md)
