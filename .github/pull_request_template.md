## EarthOS & `brinkberry` Pull Request Review

### Three-Layer Governance Reference
- **Layer 1 — Architectural Philosophy:** [`MANIFESTO.md`](../MANIFESTO.md) *(Canonical Authority: `destinations-cc/MANIFESTO.md` — immutable without explicit Owner approval)*
- **Layer 2 — Technical Implementation (Architecture Documentation):**
  - [`BRINKBERRY_STATUS.md`](../BRINKBERRY_STATUS.md) — Authoritative discovery architecture, epistemic labeling, community post privacy, and verified live baseline
  - [`CUTOVER.md`](../CUTOVER.md) & [`PREVIEW_VERIFICATION.md`](../PREVIEW_VERIFICATION.md) — Phase A `/api/feed` consumer cutover and preview verification rules
  - [`lib/freshness.js`](../lib/freshness.js) & [`lib/community-posts/community-posts.js`](../lib/community-posts/community-posts.js) — Freshness decay gates, spatial masking, and anti-abuse controls
- **Layer 3 — Operational Enforcement:** [`AGENTS.md`](../AGENTS.md) and this PR checklist

---

### Summary of Changes
<!-- Concise description of what changed, why it is needed, and how it was verified. -->


---

### Mandatory 10 EarthOS Considerations Evaluation
Every PR author and reviewer MUST evaluate all 10 considerations below (mark `[x]` and note `N/A — <reason>` only when strictly unaffected):

- [ ] **1. Canonical geographic identity:** Places, ports, terminals, venues, resorts, or corridors resolve to durable EarthOS / DCC entity IDs rather than ad-hoc local strings.
- [ ] **2. Geographic precision:** Exact berth, dock, pickup bay, meeting point, or venue entrance coordinates are distinguished from terminal complexes, city centroids, or derived estimates.
- [ ] **3. Temporal context:** Claim time (`as_of`), observed time (`observed_at`), recorded time (`recorded_at`), valid operational window, explicit IANA timezone, and `fresh_until` expiration decay are preserved.
- [ ] **4. Evidence and provenance:** Primary-source authority tier and SHA-256 snapshot/excerpt evidence are attached where applicable; verified facts, firsthand observations, opinions, and uncertainty remain strictly distinguishable; zero automatic date extensions.
- [ ] **5. Licensing and permitted reuse:** CC0 vs. CC BY-SA attribution, provider/marketplace API terms, media/image clearance ledgers, and reuse scopes are respected.
- [ ] **6. Privacy and voluntary participation:** Zero PII in URLs, logs, analytics, or cross-app tokens; coarse spatial quantization/masking for human presence; explicit, revocable consent-gated participation.
- [ ] **7. Cross-network interoperability:** Uses open DCC Protocol contracts (`/.well-known/dcc`, `/.well-known/dcc-site`, `/agent.json`, `/llms.txt`, `dcc_ctx_*` handoffs, signed invalidation/revocation) rather than trapping knowledge in one app.
- [ ] **8. Existing infrastructure reuse:** Reuses existing DCC Neon catalogs, Machine Layer v0.3 snapshots, shared transport/excursion contracts, and RollCall bridges rather than introducing duplicate tables, services, or frameworks.
- [ ] **9. Commercial usefulness:** Improves real traveler decisions, operational fit, or direct/attributed handoffs while keeping commercial incentives at zero weight in factual truth and decision ranking.
- [ ] **10. Operating costs:** Enforces hard spending circuit breakers, rate limits, bounded caches/ISR, bot/`HEAD`/prefetch DB-write guards, payload budgets, and deterministic fallbacks before any paid API/LLM or DB write path.

---

### Repository Safety & Verification Checklist
- [ ] Complies with all repository-specific invariants in [`AGENTS.md`](../AGENTS.md) (zero committed secrets, fail-closed auth in production/preview, attribution & partner isolation intact).
- [ ] Local typecheck, unit/integration tests, and production build checks executed and passing.
- [ ] `MANIFESTO.md` was NOT modified locally (or explicit Owner approval against `destinations-cc/MANIFESTO.md` is linked).
