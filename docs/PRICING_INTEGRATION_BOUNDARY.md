# Pricing integration boundary — P0 contract evidence

Status: repository evidence reviewed on 2026-12-19; proposed contract only (Issue #60).
No HTTP client, external request, shared credential, state, production configuration, or deployment is introduced.

## Existing interface, not a promise of availability

Reviewed Bale-Med-Prices main at commit [47ff45b2b806](https://github.com/hosseintajdari/Bale-Med-Prices/commit/47ff45b2b806d23a2be5e4fd9e440020d13332dd):

| Interface | Observed code contract | Boundary |
| --- | --- | --- |
| [GET /goods/search](https://github.com/hosseintajdari/Bale-Med-Prices/blob/47ff45b2b806d23a2be5e4fd9e440020d13332dd/apps/api/src/controllers/goods-controller.ts) | Query q (query/term aliases), default structured JSON with items, total and webFallback; X-Search-Source catalog or web-aggregator; 429 on upstream rate limit | Search may call a remote aggregator when catalog is empty. Do not call from bale-med. |
| [GET /goods/:id](https://github.com/hosseintajdari/Bale-Med-Prices/blob/47ff45b2b806d23a2be5e4fd9e440020d13332dd/apps/api/src/services/goods-service.ts) | Catalog item identity, aliases, unit/package, activeStatus, listed price, source descriptors; 404 if absent | Listed price uses sellPrice or tempPrice and does not guarantee tax-inclusive calculated price or freshness; activeStatus is not stock. |
| [POST /pricing/calculate](https://github.com/hosseintajdari/Bale-Med-Prices/blob/47ff45b2b806d23a2be5e4fd9e440020d13332dd/apps/api/src/services/pricing-service.ts) | goodId and documentDate required; quantity defaults to 1 (positive, <= 10000), optional fee flag and warehouseId; returns consumerUnitPrice, finalConsumerPrice, tax/fee details, source hints and warnings; also returns internal cost/profit | Not a patient-safe wire contract. Do not expose raw response or internal fields. documentDate and appliedTaxDate are not price observation timestamps. |
| [Web fallback](https://github.com/hosseintajdari/Bale-Med-Prices/blob/47ff45b2b806d23a2be5e4fd9e440020d13332dd/apps/api/src/services/goods-service.ts) | webSource=true, source name/URL, crawledAt, priceRial mapped to consumerUnitPrice; unit and active status may be unknown | crawledAt is retrieval time, not proof of validity, stock, dispensing permission or freshness of the underlying listing. |
| [Routing](https://github.com/hosseintajdari/Bale-Med-Prices/blob/47ff45b2b806d23a2be5e4fd9e440020d13332dd/apps/api/src/server.ts) | Routes above are present in code | No live probe, deployment claim, or service availability evidence. |

The repositories are independent. There is no verified API version, request ID, idempotency-key protocol, or stable cross-service identity contract for these operations. The existing endpoints do not by themselves meet the following proposed contract.

## Proposed local/synthetic contract (not implemented)

Only a pharmacist-approved, resolved medicine identity may enter a future pricing boundary. Proposed request includes contract_version (v1), opaque random request_id, correlation_id generated locally per operation, resolved catalog identity or normalized generic/brand/strength/form/unit fields, and desired quantity/unit. Do not derive identifiers from patient or messaging identifiers. No free-text input.

A retry of the same logical lookup should reuse request_id and correlation_id; a new lookup uses new random IDs. A duplicate response must not create another intake or review record. The current bale-med inbound event idempotency stays authoritative; this proposal does not change it.

Proposed response includes version, request_id, correlation_id, match_status (exact/ambiguous/not_found), resolved identity, price_kind (listed_catalog/calculated_consumer), positive integer price_rial and explicit consumption unit, quantity if relevant, source_id and extraction timestamp, separately verified price observation/effective timestamp if available, freshness_status (fresh/stale/unknown), and optional non-sensitive warning codes. A future adapter must reject invalid or mismatched correlation, missing price/unit, invalid timestamps or version, and unknown trust status; never infer a price timestamp from a crawl timestamp or apply stale amounts. Stock status is unknown by default and not inferred.

## Data minimization and safety

Prohibited across this boundary: patient name, phone, chat ID, message ID, full message, transcript, prescription image, clinical notes, identifiers derived from those fields, tokens, shared database/state, raw pricing responses, cost and profit fields. Logs should use only random correlation IDs and normalized outcome codes; no user text or credentials.

The deterministic safety disposition remains the first layer, before any hypothetical lookup. D1/D2 review is preserved; no pricing response can alter review, triage, a prescription, substitution, inventory or dispensing. Display only informational price with source, time/freshness, precise identity/unit and notice that stock, clinical suitability, prescription validity and dispensing permission are not confirmed.

| Condition | Local contract outcome |
| --- | --- |
| unavailable, timeout, 429 | no price; explicit unavailable/retry-later outcome, no blind retries |
| malformed, missing units/timestamp, mismatched IDs or unsupported version | no price; invalid response |
| stale/unknown price age or unapproved source | no price; stale/unknown provenance |
| ambiguous/no match | no guessed medicine or price; resolve identity or pharmacist review |
| high-risk intake | keep existing D1/D2 review; no price lookup bypass |
| duplicate inbound message or response | no duplicate persistence/notification; retain prior review metadata |

## Local P1 and owner P2 gates

- Current bale-med local pipeline at [61fb336a6f5e](https://github.com/hosseintajdari/bale-med/commit/61fb336a6f5e1413e6ddfb187d22c47d53d85b06) retains [deterministic routing](https://github.com/hosseintajdari/bale-med/blob/61fb336a6f5e1413e6ddfb187d22c47d53d85b06/app/replies.py), [handler logic](https://github.com/hosseintajdari/bale-med/blob/61fb336a6f5e1413e6ddfb187d22c47d53d85b06/app/handlers.py), [SQLite persistence](https://github.com/hosseintajdari/bale-med/blob/61fb336a6f5e1413e6ddfb187d22c47d53d85b06/app/database.py), and [handler tests](https://github.com/hosseintajdari/bale-med/blob/61fb336a6f5e1413e6ddfb187d22c47d53d85b06/tests/test_handlers.py). CI: [validate](https://github.com/hosseintajdari/bale-med/actions/runs/50444160166). These verify existing local behavior only, not a pricing integration.
- P1 pending: agreed synthetic response fixtures and offline contract tests for the conditions above, including the safety and idempotency order and audit metadata. No external calls.
- P2 pending: owner boundary decision, source and freshness policy, exact timeout/bounded retry/rate-limit/cache/rollback semantics, approved versioned provider contract, feature flag disabled by default, human review evidence and separate implementation approval.
- BALE_ENABLE_SENDING stays false for safe test runs; no live LLM, price integration or deployment is authorized by this document.

P0 is a source-backed design draft, not a verified production API, and #60 remains open until its acceptance gates are met.
