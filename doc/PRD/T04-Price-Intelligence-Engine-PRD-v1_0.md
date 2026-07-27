# T04 · Price Intelligence Engine (v0) — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | T04 |
| Companion Tech Spec | `T04-Price-Intelligence-Engine-Tech-Spec-v1.0.md` |
| Companion Functional | `T04-Price-Intelligence-Engine-Functional-v1.0.md` (light — engine/backend) |
| Phase / Status | 1 / 🟢 v0 → 2 / 🔵 ⭐ |
| Date | 2026-06-18 |
| Layer | Layer 3 · Pricing Intelligence |
| Locked sources | CLAUDE.md · API-SPEC.md §6 (affiliate) §5 (exchangerate) §7 (Supabase) · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md · DECISIONS.md (D-001) · Master Module List v1.3 |

> T04 is the **engine room**: it **normalizes** disparate travel costs into one model and computes an itinerary's **true total cost**, not headline ticket prices. **Scope honesty (v0):** the only client-safe live pricing source in MVP is **Travelpayouts affiliate deep-links** (redirect URLs, not price feeds); **live fare-API ingestion (Amadeus/Duffel/Kiwi) is Phase 2/v1.x and feeds T05**. So T04-v0 normalizes prices from planner estimates, user-confirmed inputs, and any structured affiliate data — and never fabricates a price as fact.

---

## 1. Overview & Purpose

Every other pricing-aware surface needs numbers that are *comparable*. Without a normalization layer, T05 can't compare apples-to-apples, T08 can't price a halal venue, T25 can't price a nearby option, and T13 can't track planned-vs-actual. T04 provides that layer once.

**v0 (MVP)** does three things: (1) **normalize** any price input into one schema and one display currency; (2) **compute true total cost** for an itinerary across all categories (flights, hotels, trains, transfers, food, activities, visas, eSIM); (3) **construct compliant affiliate booking links** for the booking handoff.

**v0 explicitly does not** ingest live fares from inventory APIs — that is the Phase-2 "full" engine (historical price graph + route memory) that T06 prediction later depends on.

## 2. Goals & Success Metrics

| Goal | Metric | Target (v0) |
|---|---|---|
| One cost model | Distinct itinerary cost implementations in codebase | exactly 1 (T04) |
| True total, not headline | Itinerary total includes all categories + fees/taxes where known | all categories represented |
| Currency-correct | All amounts normalized to one display currency | 100% |
| Affiliate compliance | Affiliate links labeled + show-all toggle present + sorted by total cost | 100% (hard gate) |
| Price honesty | Prices fabricated/synthesized as fact | 0 — estimates are tagged as estimates |

## 3. User Stories & Personas

- **Budget traveler (Amina):** "Show me what this trip *really* costs all-in — flights, hotel, transfers, food — not just the airfare."
- **Comparison shopper (Yusuf):** "When two options are shown, I want the totals to be comparable, in my currency."
- **Consuming module (T05):** "Give me one normalized cost per option so my side-by-side is honest."
- **Consuming module (T08/T25):** "Give me a venue/nearby price in the user's currency."
- **Consuming module (T13):** "Give me the planned cost model so I can track actual spend against it."

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-T04-01 | T04 MUST normalize any price input into one schema: `{ amount, currency, category, source, provenance, asOf }`. |
| FR-T04-02 | T04 MUST support all v0 categories: `flight, hotel, train, transfer, food, activity, visa, esim, other`. |
| FR-T04-03 | T04 MUST convert all amounts to one user display currency via exchangerate (API-SPEC §5), caching daily rates. |
| FR-T04-04 | T04 MUST compute an itinerary **true total cost** = sum of normalized category line items, exposing the per-category breakdown. |
| FR-T04-05 | T04 MUST tag every line item's `provenance` as one of `estimate` (planner), `user` (entered), or `affiliate`/`api` (sourced) — and MUST NOT present an `estimate` as a confirmed price. |
| FR-T04-06 | T04 MUST construct affiliate booking links using the Travelpayouts `tp.media/r` pattern (API-SPEC §6) with marker, program id, URL-encoded brand deep link, and sub_id. |
| FR-T04-07 | Every affiliate link surfaced through T04 MUST be **labeled as affiliate**, and any consuming page MUST keep a permanent **"show all options incl. non-affiliate"** toggle (CLAUDE §6.1, DoD §4). |
| FR-T04-08 | Default sort of priced options MUST be by **true total cost**, never by commission (DoD §4). |
| FR-T04-09 | T04 MUST serve the normalized cost model to consumers (T05, T06, T08, T25, T13) via one shared module — no consumer recomputes totals. |
| FR-T04-10 | T04 MUST NOT use urgency/scarcity copy in v0 (no live availability); such copy is permitted only when grounded in real T06 model output (D-001), which does not exist in v0. |
| FR-T04-11 | T04 MUST degrade gracefully: missing price → labeled "price unavailable" line, excluded from total with a note; currency API down → last-cached rate with an "as-of" note. |
| FR-T04-12 | T04 MUST keep all secrets server-side: the Travelpayouts partner-links **token** API and any inventory API are proxy-only; only `tp.media` redirect links and the keyless exchangerate option run client-side (API-SPEC §0). |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN.md)

T04 is largely **headless** — it owns the cost model; rendering happens in consumers. It defines the **rendering contract**:

- **All amounts in JetBrains Mono** (SKILL §2), with the display-currency symbol.
- **Budget bar** (T03) segmentation + colors: flights `teal-700`, hotels `teal-500`, food `terracotta`, activities `gold-500`, with a 2-col mono legend (SKILL §7).
- **Total-cost X-ray** breakdown panel: per-category line items, each with provenance cue — `estimate` shown distinctly (e.g. "≈" prefix or a subtle "est." chip), never styled identically to a confirmed price.
- **Affiliate label** chip on every affiliate CTA + the permanent **show-all** toggle (governance, FR-07).
- **No urgency copy** in v0 (FR-10). No shimmer; `prefers-reduced-motion` honored.

## 6. Data Model & API Integration (ref API-SPEC.md)

- **Affiliate deep-links — Travelpayouts (§6):** `https://tp.media/r?marker={MARKER}&p={PROGRAM_ID}&u={ENCODED_BRAND_DEEP_LINK}&sub_id={SUBID}`. Full brand links (Booking `aid=`+dates+dest_id+currency; Skyscanner/Kiwi/GetYourGuide/Rentalcars per their deep-link form). The **partner-links token API is proxy-only**.
- **exchangerate (§5):** keyless option client-side for currency normalization; cache daily.
- **Normalized cost schema:** `{ amount, currency, category, source, provenance, asOf }` line items → itinerary total + breakdown.
- **Supabase (§7):** optional caching of normalized line items per trip (RLS-scoped); not required for v0 compute.
- **Deferred to v1.x:** Amadeus/Duffel/Kiwi live fare ingestion (Phase 2, proxy, feeds T05) and the historical price graph (feeds T06).

## 7. AI Behavior & Prompts

**No price generation by AI in T04.** Planner (T02) may *supply estimate inputs* ("set realistic costs", API-SPEC §2.2), but T04 ingests those strictly tagged as `provenance:estimate` and never promotes them to confirmed prices. T04 itself runs no Claude calls. This is the pricing honesty gate, parallel to the HCS "never synthesize a score" and Halal Core "never generate a prayer time" rules.

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| No price for a line item | Show "price unavailable", exclude from total, note that the total is partial. |
| Currency API unavailable | Use last-cached rate; show "rates as of {date}". |
| Affiliate link build fails | Fall back to a plain (non-affiliate) brand link, still labeled; never a dead CTA. |
| Stale estimate | Show `asOf`; estimates older than a threshold flagged "estimate may be outdated". |
| Provider terms forbid showing price | Show the option without a number ("see price on {brand}"), still via labeled link. |
| Mixed currencies in one itinerary | Normalize all to display currency; keep original in tooltip. |

## 9. Dependencies & Cross-Module Links

- **Depends on:** T00 (`user_id`/session); affiliate/provider APIs (Travelpayouts now; Amadeus/Duffel/Kiwi at v1.x); exchangerate.
- **Consumed by:** T05 (compare off the normalized model), T06 (trends/prediction — needs the v1.x history), T08 (venue pricing), T25 (near-me pricing), T13 (planned-vs-actual).
- **Shared module:** one `/assets/js/pricing.js` (or `cost-model.js`); no consumer recomputes totals or rebuilds affiliate links (DoD reuse rule).

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0 (this doc):** 11 sections; FRs testable + numbered; forbidden-pattern grep clean; open questions mirrored to §11 / DECISIONS.md.
- **L1 (built):** single cost-model module; unit tests for normalization, multi-currency totals, provenance tagging, partial-total handling, and affiliate-link construction; **affiliate compliance gate** (every link labeled, show-all toggle present, sort-by-total-cost) verified; **no secrets in client bundle** (token/inventory APIs proxy-only); no urgency copy in v0.
- **AI gate:** N/A — declared (§7); estimates always tagged.
- **Data gate:** provenance present on every line item; currency normalization correct.

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

| ID | Question | Proposed | Status |
|---|---|---|---|
| OQ-T04-1 | Confirm v0 scope = normalization + total over estimate/user/affiliate inputs (no live fare API). | Yes — lock as the honest v0 boundary; live fares are v1.x/T05. | Open → log D-014 |
| OQ-T04-2 | Travelpayouts **marker** + per-program **program IDs** (shared with OQ-T05-2). | Obtain from Travelpayouts dashboard; store marker client-ok, token proxy-only. | Open |
| OQ-T04-3 | How visibly to distinguish `estimate` vs confirmed price in the X-ray. | "≈" + "est." chip; estimates never styled as confirmed. | Open |
| OQ-T04-4 | Cache normalized line items in Supabase per trip, or recompute on load? | v0 recompute on load; cache at v1.x with the price graph. | Open |
| OQ-T04-5 | Display-currency source — profile setting (T01) or geo/IP default? | T01 profile setting; fall back to locale. | Open |

> Locked inheritance: **D-001** — urgency/scarcity copy permitted in TravellyAI *only* when grounded in real T06 output; therefore **off in v0**. Affiliate house rules (CLAUDE §6.1 / DoD §4) are non-negotiable.

---

### Self-review
```bash
FILE="docs/prd/T04-Price-Intelligence-Engine-PRD-v1.0.md"
for h in "Overview & Purpose" "Goals & Success Metrics" "User Stories" "Functional Requirements" \
         "UX & UI" "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do
  grep -qi "$h" "$FILE" && echo "ok: $h" || echo "MISSING: $h"; done
grep -niE "shimmer|fatwa|lorem|commission.*sort|sort.*commission" "$FILE"   # should be clean
grep -qi "show all options" "$FILE" && echo "ok: show-all toggle rule present"
grep -cE "FR-T04-[0-9]{2}" "$FILE"                                          # expect 12
```
