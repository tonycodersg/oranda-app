# Knowledge Governance and AI Verification

**Principle:** AI may help draft and cross-check information but cannot independently certify truth. Player-facing care knowledge must have traceable evidence and human approval.

## Workflow
1. **Research:** identify primary sources (veterinary/aquaculture research, established specialist organizations, reputable husbandry guides); record retrieval date, license and URL.
2. **Extract claims:** one atomic claim per field (species taxonomy, care range, diet, compatibility), context and units; store a verbatim short evidence excerpt only when license permits.
3. **AI cross-check:** independently compare claims to distinct sources, flag conflicts, ambiguity, unsupported inference and dated claims.
4. **Deterministic validation:** JSON Schema, required metadata, unit conversion, valid numeric ranges, duplicate detection, legal citations and null-not-guessed values.
5. **Human review:** approve, reject or request sources; medical advice/dosages require qualified specialist input and stricter review.
6. **Publish immutable version:** approved claims become live and quiz content pins to version.
7. **Revalidation:** change in source/new evidence triggers needs-review; maintain changelog and rollback.

## Claim record example (illustrative, not biological guidance)
```json
{
  "claimId": "claim-uuid",
  "subject": {"speciesId":"carassius-auratus","variety":"oranda"},
  "field": "care.temperatureCelsius",
  "value": null,
  "evidence": [],
  "aiReview": {"status": "not_started", "model": null, "promptVersion": null},
  "humanReview": {"status": "pending", "reviewer": null},
  "publication": {"status": "draft", "version": 1},
  "updatedAt": "2026-12-23T00:00:00Z"
}
```

## Acceptance rules
- Null is preferable to an invented husbandry value.
- No publishing species-care numeric recommendations with no cited evidence.
- Distinguish species from ornamental varieties, and common names from scientific names.
- Give ranges with context, not universal guarantees.
- A second model agreeing is **not** independent evidence.
- Cite original sources and record permitted reuse terms.
- Quizzes must reference published claims; obsolete answers must be retired/versioned.
- Knowledge ingestion uses batch generation and review, never user-request LLM calls in core paths.
- No automated fish disease diagnosis or medication protocol in MVP.

## AI cost control
Use scheduled batches, dedupe source URLs, cache evidence, run cheap validation before model calls, use structured-output validation, and only re-review diffs. Track tokens and cost per published claim.

## Suggested content initial seed
Common goldfish varieties (including Oranda, Ranchu, Ryukin), Betta, popular beginner species; nitrogen cycle, tank setup, welfare, quarantine, and safe introduction. Publish only entries with verified evidence.

## Required later artifacts
`knowledge/schemas/*.schema.json`, `knowledge/sources/*.json`, `knowledge/species/*.json`, `knowledge/quiz/*.json`, CLI validator and admin reviewer workflow.
