# Brinkberry (`brinkberry.com`) — Repository & EarthOS Agent Governance (`AGENTS.md`)

All human engineers and AI coding agents modifying `brinkberry` MUST uphold these permanent factual-discovery, provenance-labeling, civic-neutrality, and privacy invariants.

## 1. EarthOS Three-Layer Governance & Brinkberry Discovery Architecture

This repository participates in the **EarthOS / Destination Command Center (DCC)** governance framework, separated strictly into three layers:

1. **Layer 1 — Permanent Architectural Philosophy ([`MANIFESTO.md`](./MANIFESTO.md)):**
   - Defines permanent EarthOS architectural principles (Canonical Authority: `destinations-cc/MANIFESTO.md`, Version `1.0.0`, SHA-256 `1e80acad9be1bf4776cd291d5a517b8074eefd4d00add8e45e0a7ba0fcae258e`).
   - Immutable locally: never edit `MANIFESTO.md` inside an individual repository without explicit Owner approval against the canonical authority and verbatim network synchronization.
2. **Layer 2 — Technical Implementation (Repository Architecture Documentation):**
   - Defines technical schemas, data flow, runtime boundaries, and operational contracts for `brinkberry`:
   - [`BRINKBERRY_STATUS.md`](./BRINKBERRY_STATUS.md) — Authoritative discovery architecture, epistemic labeling, community post privacy, and verified live baseline
   - [`CUTOVER.md`](./CUTOVER.md) & [`PREVIEW_VERIFICATION.md`](./PREVIEW_VERIFICATION.md) — Phase A `/api/feed` consumer cutover and preview verification rules
   - [`lib/freshness.js`](./lib/freshness.js) & [`lib/community-posts/community-posts.js`](./lib/community-posts/community-posts.js) — Freshness decay gates, spatial masking, and anti-abuse controls
3. **Layer 3 — Operational Enforcement ([`AGENTS.md`](./AGENTS.md) & [`.github/pull_request_template.md`](./.github/pull_request_template.md)):**
   - Defines binding day-to-day engineering invariants for AI agents and human contributors, enforced at authoring time and pull-request review.

## 2. Brinkberry Repository-Specific Operational Invariants
1. **Zero Fabricated Events & Production Isolation:** Never fabricate events, auto-promote quarantined intake candidates (`isDisplayable: false`), or perform production database writes during local development or test runs (`lib/test-isolation-harness.js`).
2. **Explicit Source Quality & Epistemic Labeling:** Every event must distinguish verified facts from unverified submissions (`Official government calendar`, `Official venue schedule`, `Verified ticket link`, `Public community listing`, `Community submitted — not independently verified`). Maintain neutral, non-editorialized civic & open-meetings indexing and ticketing optionality (`Meeting Agenda ->`, `Free Event ->`, `View Details ->`).
3. **Temporal & Spatial Privacy Hygiene:** Enforce accurate local civil dates, explicit IANA timezones, `lib/freshness.js` expiration gates, rolling 48-hour decay on autonomous community posts, and privacy-safe address masking / coordinate jitter for private gatherings (`lib/community-posts/community-posts.js`).
4. **Consumer Cutover Contract:** Consumer root reads `/api/feed` (never retired `410` `/api/brink`). Run `npm test` before opening any pull request.

### Mandatory 10 EarthOS Engineering & Review Considerations
Every automated agent change, architectural proposal, and human pull-request review MUST explicitly evaluate all 10 considerations below:

1. **Canonical geographic identity** — Resolve places, ports, berths, terminals, venues, resorts, and corridors to durable EarthOS / DCC entity IDs rather than ad-hoc local strings or unlinked slugs.
2. **Geographic precision** — Distinguish exact berth, dock, pickup bay, meeting point, or venue entrance coordinates from terminal complexes, property bounds, city centroids, or derived estimates.
3. **Temporal context** — Distinguish provider claim time (`as_of`), independent observation time (`observed_at`), append-only record time (`recorded_at`), valid operational window, explicit IANA timezone, and `fresh_until` decay.
4. **Evidence and provenance** — Attach primary-source authority tier and SHA-256 snapshot/excerpt evidence; keep verified facts, firsthand observations, opinions, and uncertainty strictly distinguishable; enforce zero automatic date extensions.
5. **Licensing and permitted reuse** — Respect CC0 vs. CC BY-SA attribution requirements, provider/marketplace API terms, image/media clearance ledgers, and explicit reuse scopes.
6. **Privacy and voluntary participation** — Enforce zero PII in URLs, logs, analytics, or cross-app tokens; apply coarse spatial quantization/masking for human presence; require explicit, revocable consent-gated participation.
7. **Cross-network interoperability** — Expose and consume open DCC Protocol contracts (`/.well-known/dcc`, `/.well-known/dcc-site`, `/agent.json`, `/llms.txt`, `dcc_ctx_*` handoffs, signed cache/revocation signals) rather than trapping knowledge inside a single application.
8. **Existing infrastructure reuse** — Inspect and reuse authoritative DCC Neon catalogs, Machine Layer v0.3 snapshots, shared transport/excursion contracts, and RollCall bridges before proposing new tables, services, schemas, or frameworks.
9. **Commercial usefulness** — Prioritize real traveler decisions, operational fit, usable direct/attributed handoffs, and measurable commercial outcomes while keeping commercial incentives at zero weight in factual truth and decision ranking.
10. **Operating costs** — Enforce hard spending circuit breakers, rate limits, bounded caches/ISR, bot/`HEAD`/prefetch database-write guards, slim DTO payload budgets, and deterministic fallbacks before any paid API/LLM call or database write path.
