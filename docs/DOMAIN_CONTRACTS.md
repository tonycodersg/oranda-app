# Domain Models and API Contracts (Proposed)

These schemas are conceptual and should evolve via ADRs and OpenAPI; not claims of implemented endpoints.

## Core entities
- `Player(id, accountId, displayName, xpBalance?, createdAt)` — derive balance from reward ledger or validated projection.
- `Place(id, name, geoPoint, category, address, source, verifiedAt, claimStatus, updatedAt)`.
- `Species(id, scientificName, commonNames, taxonomy, careVersionId, publicationStatus)`.
- `Observation(id, playerId, speciesId, placeId?, mediaId?, observedAt, evidenceStatus)`.
- `CollectionEntry(id, playerId, speciesId, firstObservationId, discoveredAt)` — unique (playerId, speciesId).
- `Aquarium(id, playerId, sizeLiters?, equipment, createdAt)`.
- `OwnedFish(id, playerId, aquariumId?, speciesId, nickname, acquiredAt?, retiredAt?)`.
- `CareEvent(id, ownedFishId?, aquariumId, actorId, type, occurredAt, notes, mediaId?)`.
- `QuestDefinition(id, ruleVersion, eventType, constraints, rewardXp, validFrom, validTo)`.
- `RewardLedger(id, playerId, eventId, questId, rewardType, amount, idempotencyKey, awardedAt)`; unique idempotency key.
- `KnowledgeClaim(id, subjectId, fieldPath, value, evidenceRefs, status, reviewerId, reviewedAt, version)`.
- `KnowledgeSource(id, title, publisher, url, accessedAt, license, evidenceType)`.

## Event contract
```json
{
  "eventId": "uuid",
  "type": "PlaceCheckedIn",
  "schemaVersion": 1,
  "playerId": "uuid",
  "subjectId": "place-id",
  "occurredAt": "ISO-8601 UTC",
  "idempotencyKey": "client-generated-uuid",
  "evidence": { "method": "gps_or_qr" }
}
```

## Candidate API endpoints
| Method | Endpoint | Description |
| --- | --- | --- |
| GET | /api/v1/places?lat=&lon=&radiusKm= | nearby curated places |
| GET | /api/v1/places/{id} | place with provenance and verification |
| POST | /api/v1/places/{id}/check-ins | check-in with explicit location consent |
| GET | /api/v1/species | published species |
| GET | /api/v1/species/{id} | cited knowledge version |
| POST | /api/v1/observations | mark sighting with species selection |
| GET | /api/v1/me/collection | player's discovered species |
| GET | /api/v1/me/quests | eligible quests and progress |
| GET | /api/v1/me/rewards | XP event ledger |
| POST | /api/v1/me/aquariums | register tank (P2) |
| POST | /api/v1/me/fish | register owned fish (P2) |

## API integrity
Pagination and caps; geo radius bound; UTC timestamps; validation/problem+json; authorization and ownership; rate limits; idempotency on mutating events; no arbitrary client-provided XP; media size/type restrictions.

## Analytics taxonomy (non-sensitive)
`onboarding_completed`, `map_opened`, `place_viewed`, `checkin_attempted`, `checkin_succeeded`, `species_discovered`, `quest_completed`, `fish_registered` (P2). Avoid storing exact lat/lon in analytics events.
