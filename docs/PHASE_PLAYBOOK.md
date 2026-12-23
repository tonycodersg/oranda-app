# Phase Delivery Playbook

## Definition of Ready
Clear user story, acceptance tests, cross-repo API dependency, privacy/welfare check, test data, rollout plan. Issue labels indicate phase and owner but no team member is assigned by default.

## Definition of Done
Implementation + tests, OpenAPI/contracts updated, observability, error/loading states, migrations rollback, privacy/copyright review, acceptance on test device, documentation updates, no new secrets in git.

## Ownership boundaries
**oranda-app:** API, database, location lookup, check-in validation, event ledger, knowledge review, admin, media and shared CI.
**oranda-mobile-app:** Flutter UI, runtime permissions, map interaction, camera/manual species selection, state/cache, error UX, analytics, notifications, store release.
Coordinate through versioned API specs; mobile should not invent fields or award XP.

## MVP walkthrough
New user → choose Explorer → see nearby verified stores on map → open shop → visit and consent to check-in → select seen species (no AI needed) → add to Discovery Collection → earn XP via server ledger → see return quest.
Optional path: choose Keeper → register tank/fish and care log in P2.

## Product gates
No check-in rewards that incentivize trespassing or unsafe visits; don't imply stock status from static catalog; mobile maps must credit data providers; delete/export account and photos supported before public release.

## Pilot checklist
30–50 opted-in testers; curated 30–50 HCMC locations (verified/open and legally sourced); 20–50 reviewed species entries; 10–20 quests; first-day funnel analytics; clear support channel and incident response.
