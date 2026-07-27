# T05 · Live Compare — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T05 |
| Companion PRD | `T05-Live-Compare-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 |
| Date | 2026-06-18 |
| Stack | Vanilla JS view module over T04/T08/T01 |
| Locked sources | CLAUDE.md · DECISIONS D-001 · T04 Tech-Spec §4 (affiliate) · T08 · T01 · API-SPEC §6 · DEFINITION-OF-DONE.md |

> **How** options are gathered, ranked, and rendered side-by-side. T05 is a **view over T04's model** — it owns no pricing math. The **what/why** is in the PRD.

---

## 1. Architecture overview

```
T04 pricing.js  (totals + affiliateLink)
T08 hcs.js      (Halal Score, gated)
T01 values.js   (ranking weights, halalMode)
        │
        ▼
/assets/js/compare.js   (T05 — view/orchestration only)
  ├─ buildOptions(trip|leg) ──► [{ provider, total, breakdown, provenance, link, hcs? }]
  ├─ rank(options)          ──► sort by true total cost (primary)
  └─ render(options)        ──► side-by-side cards/table
        │
        └─ renders into compare.html; results also embeddable in workspace (T03)
```
- T05 **never** computes a total or a score — it reads `totalCost()` (T04) and `getVenueHCS()` (T08).

## 2. Option assembly (reference shape)

```js
import { totalCost, affiliateLink } from '/assets/js/pricing.js';
import { getVenueHCS } from '/assets/js/hcs.js';
import { getRankingWeights, halalMode } from '/assets/js/values.js';

async function buildOptions(sources, displayCcy){
  const opts = [];
  for (const src of sources){                      // src = provider's line items (affiliate/estimate)
    const cost = await totalCost(src.items, displayCcy);
    opts.push({
      provider: src.provider,
      total: cost.total, breakdown: cost.byCategory, partial: cost.partial,
      provenance: src.provenance,                  // 'affiliate' | 'estimate'
      affiliate: src.isAffiliate === true,
      link: src.isAffiliate ? affiliateLink(src.linkSpec) : src.brandUrl,
      hcs: halalMode() ? getVenueHCS(src.cityData, src.sel) : null
    });
  }
  return opts;
}
```

## 3. Ranking (honest sort)

```js
function rank(options){
  const w = getRankingWeights();
  return options
    .filter(o => o.total != null)                  // missing price → excluded, shown separately
    .sort((a,b) => (a.total - b.total)             // PRIMARY: true total cost
                || tieBreak(a,b,w));               // secondary: T01 weights only on near-ties
}
// commission is never a sort input (DoD §4).
```

## 4. Affiliate compliance (inherited from T04)

- Every affiliate option renders an **affiliate label**; the page keeps a permanent **show-all** toggle (default on = show all incl. non-affiliate).
- Booking CTA = `affiliateLink()` (T04, `tp.media`); build failure → labeled plain `brandUrl`.
- A `scripts/validate-compare.mjs` (CI) asserts: sort key is total cost; every affiliate CTA labeled; show-all present; no urgency tokens (D-001).

## 5. Halal Score integration

```js
// only when Halal Mode on; null otherwise (PRD FR-06)
o.hcs = halalMode() ? getVenueHCS(cityData, sel) : null;
// render chip + breakdown when o.hcs is non-null
```

## 6. Data store & schema

No own store. Inputs: T04 line items (affiliate/estimate), T08 city data, T01 vector/weights. v1.x: live fare inventory (Amadeus/Duffel/Kiwi, proxy) feeds richer `sources` with `provenance:'api'`.

## 7. Consumption contract (T03)

```js
import { buildOptions, rank, render } from '/assets/js/compare.js';
const opts = rank(await buildOptions(sources, user.displayCurrency));
render(opts, container); // same component embeds in workspace right pane
```

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md)

Cards/table: provider logo tile, name + affiliate flag, meta, **total (mono)** + breakdown, Halal Score chip (gated), `btn-outline`/`btn-primary`. Lowest total → teal "Lowest total" flag. Footer: show-all toggle + "Ranked by true total cost · never by commission." Estimates marked. No urgency copy; no shimmer; reduced-motion; AA contrast; ≥40px.

## 9. Performance & resilience

- Totals come pre-cached from T04; ranking is O(n log n) over a small set.
- Missing price → excluded row + note (never fabricated).
- Currency/link failures degrade per T04 (cached rate / plain link).

## 10. Security & integrity

- Client-safe; affiliate token/inventory APIs stay proxy-side (T04). No secrets in bundle.
- Honesty gates: total-cost sort, labeled affiliate links, show-all, no manufactured urgency — enforced in CI (DoD L3).

## 11. Open technical questions

- Marker/program IDs (OQ-T05-2) via T04 dashboard.
- Tie-break weighting strength (OQ-T05-3).
- v0 categories beyond flights (OQ-T05-4) → propose flights + hotels.

---

### Self-review
```bash
FILE="docs/tech-specs/T05-Live-Compare-Tech-Spec-v1.0.md"
grep -qi "totalCost" "$FILE" && echo "ok: reads T04"
grep -qi "never a sort input\|never by commission" "$FILE" && echo "ok: honest sort"
grep -qi "show-all\|show all" "$FILE" && echo "ok: show-all"
grep -qi "halalMode" "$FILE" && echo "ok: halal gate"
```
