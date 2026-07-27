# T04 · Price Intelligence Engine (v0) — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T04 |
| Companion PRD | `T04-Price-Intelligence-Engine-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 |
| Date | 2026-06-18 |
| Stack | Vanilla JS module, Travelpayouts `tp.media` links (client), partner-links token API (proxy), exchangerate (keyless client), Supabase anon (optional cache) |
| Locked sources | CLAUDE.md · API-SPEC.md §5/§6/§7 · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md · DECISIONS.md (D-001) |

> Covers **how** prices are normalized, totaled, and linked. The **what/why** is in the PRD. References locked docs; does not restate them. v0 = normalize + total + compliant affiliate links; **no live fare-API ingestion** (that is v1.x / T05).

---

## 1. Architecture overview

One module, `/assets/js/pricing.js`, is the **only** place itinerary cost is normalized and totaled, and the **only** place affiliate links are built. Deterministic; no AI; no server compute for the v0 math.

```
inputs (tagged by provenance):
  estimate (T02 planner)  user (entered)  affiliate (structured, where available)
        │
        ▼
/assets/js/pricing.js
  ├─ normalize(item) ──► { amount, currency, category, source, provenance, asOf }
  ├─ toDisplay(amount,ccy) ──► exchangerate §5  (daily rate cache)
  ├─ totalCost(items) ──► { total, byCategory[], partial:boolean }
  └─ affiliateLink(brandUrl, program) ──► tp.media/r?... §6   (marker client; token→proxy)
        │
        └─ consumed by: T05 (compare) · T06 (history, v1.x) · T08 · T25 · T13  (import; never recompute)
```

- v1.x adds: live fare ingestion (Amadeus/Duffel/Kiwi, proxy) → `provenance:'api'` line items, and the historical price graph that T06 prediction reads.

## 2. Normalized cost schema (the contract)

```js
// one line item — every priced thing in the app uses this shape
{
  amount:     number,        // in `currency`
  currency:   "USD"|"EUR"|…,  // original
  category:   "flight"|"hotel"|"train"|"transfer"|"food"|"activity"|"visa"|"esim"|"other",
  source:     "booking"|"skyscanner"|"planner"|"user"|…,   // where it came from
  provenance: "estimate"|"user"|"affiliate"|"api",          // honesty tag (PRD FR-05)
  asOf:       "YYYY-MM-DD"    // when this price was known
}
```

## 3. Normalization & totals (reference shape)

```js
export async function toDisplay(amount, fromCcy, displayCcy) {
  if (fromCcy === displayCcy) return amount;
  const rate = await dailyRate(fromCcy, displayCcy);   // exchangerate §5, cached per day
  return amount * rate;                                  // rate.asOf surfaced by caller
}

export async function totalCost(items, displayCcy) {
  let total = 0; const byCat = {}; let partial = false;
  for (const it of items) {
    if (it.amount == null) { partial = true; continue; }   // "price unavailable" → excluded, flagged
    const v = await toDisplay(it.amount, it.currency, displayCcy);
    total += v; byCat[it.category] = (byCat[it.category] || 0) + v;
  }
  return { total, currency: displayCcy, byCategory: toRows(byCat), partial };
}
```
- Estimates are summed but **kept tagged**; the breakdown renderer marks them (PRD §5). Never silently promote `estimate` → `affiliate`/`api`.

## 4. Affiliate link construction (Travelpayouts §6)

```js
const TP = 'https://tp.media/r';
export function affiliateLink({ brandUrl, programId, subId }) {
  const marker = TP_MARKER;                       // client-safe partner id (OQ-T04-2)
  const u = encodeURIComponent(brandUrl);         // FULL brand deep link, not shortened
  return `${TP}?marker=${marker}&p=${programId}&u=${u}&sub_id=${subId || ''}`;
}
```
- Brand URL per program: Booking carries `aid`+checkin/checkout+dest_id+selected_currency; Skyscanner/Kiwi/GYG/Rentalcars per each program's deep-link form (§6).
- **Bulk conversion** (raw → affiliate) uses the partner-links **token** API — **proxy-only**, never client (API-SPEC §0/§6). Pre-generate where possible (rate limits §300).
- Every returned link is rendered with an **affiliate label**; the page keeps the permanent **show-all** toggle. Default sort = **true total cost**, not commission (DoD §4).

## 5. Provenance & honesty gate

- `normalize()` requires a `provenance`; items without one are rejected (no untagged prices).
- A `scripts/validate-pricing.mjs` (CI) asserts: every line item has `provenance` + `asOf`; no affiliate CTA lacks a label; sort key is total-cost; **no urgency tokens in v0 copy** (D-001). Mirrors the HCS/Halal-Core validator pattern.

## 6. Data store & schema

- **v0:** compute on load from the trip's line items (T02 estimates + user entries). Optional Supabase cache of normalized items per trip (`trips`/related, RLS-scoped) — not required for correctness.
- **Currency rates:** exchangerate (§5), cached per (base,quote,date) for the day.
- **v1.x:** historical price graph store (route-level memory) — schema defined when T06 is specced.

## 7. Consumption contract (T05/T06/T08/T25/T13)

```js
import { totalCost, toDisplay, affiliateLink } from '/assets/js/pricing.js';
const cost = await totalCost(trip.items, user.displayCurrency);   // T03 budget bar, T13 ledger
const link = affiliateLink({ brandUrl, programId: 'booking', subId: tripId });  // T05 CTA
```
No consumer recomputes totals or rebuilds `tp.media` links (DoD reuse rule).

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md)

- Amounts in **mono**; budget bar colors flights `teal-700`/hotels `teal-500`/food `terracotta`/activities `gold-500` (SKILL §7).
- X-ray breakdown: per-category line, estimates marked ("≈"/"est." chip), `asOf` on hover.
- Affiliate label chip on every CTA + permanent show-all toggle. **No urgency copy (v0)**; no shimmer; reduced-motion honored.

## 9. Performance & resilience

- Totals are O(items); rates cached daily. exchangerate down → last-cached rate + "as-of" note (never block the total).
- Affiliate link build is pure string assembly (client); token API (proxy) pre-generated/batched to respect rate limits (§303).
- Missing price → partial total with a clear note, never a fabricated number.

## 10. Security & integrity

- **Proxy-only:** Travelpayouts partner-links token API; any v1.x inventory API. **Client-safe:** `tp.media` redirect links, keyless exchangerate. **No secret in client bundle** (CI grep gate).
- **Honesty gates (the trust moat):** never synthesize a price as fact; estimates always tagged; affiliate links always labeled; sort never by commission; no manufactured urgency in v0 (D-001). Validator (§5) enforces before deploy (DoD L3).

## 11. Open technical questions

- v0 scope lock (PRD OQ-T04-1) → log D-014.
- Marker + program IDs (OQ-T04-2 / OQ-T05-2) → from Travelpayouts dashboard.
- Estimate-vs-confirmed visual treatment (OQ-T04-3) → finalize with T05/T03 build.
- Supabase cache vs recompute (OQ-T04-4) → v0 recompute; revisit at v1.x.
- Display-currency source (OQ-T04-5) → T01 setting, locale fallback.

---

### Self-review
```bash
FILE="docs/tech-specs/T04-Price-Intelligence-Engine-Tech-Spec-v1.0.md"
grep -niE "shimmer|lorem|service[_-]?role.*client" "$FILE"   # should be clean
grep -qi "provenance" "$FILE"     && echo "ok: provenance gate present"
grep -qi "tp.media" "$FILE"       && echo "ok: affiliate pattern present"
grep -qi "token.*proxy\|proxy-only" "$FILE" && echo "ok: token proxy-only present"
grep -qi "true total cost\|total-cost\|totalCost" "$FILE" && echo "ok: total-cost present"
```
