# T05 · Compare Engine — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T05 |
| Companion PRD | `T05-Compare-Engine-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 → 2 / 🔵 |
| Date | 2026-06-16 |
| Stack | Vanilla JS (`compare.html`), static/curated v0 data, Travelpayouts `tp.media` deep-links, shared `hcs.js` (T08), exchangerate (T13) for display |
| Locked sources | `CLAUDE §6.1/§8/§12` · `API-SPEC §6` (affiliate) / `§5` (currency) / `§9` (caching) · `TRAVELLYAI_DESIGN.md §10` · `DEFINITION-OF-DONE.md` · `T08 Tech-Spec §7/§8` · `DECISIONS (D-001, D-002)` |

> Covers **how** compare cards, the affiliate deep-link, the total-cost X-ray, sort, and the HCS overlay are built. **What/why** in the PRD. v0 is curated/static-first; **no live fare API** and **no scraping**.

**Provenance tags:** **[mockup]** = `#compare` in `index.html`; **[live]** = built from families.

---

## 1. Architecture overview
```
curated v0 data (labeled non-live) ─► renderCards(category)
                                          │  card: provider, price(mono), facts, affiliate tag, CTA
                       getVenueHCS() ◄─────┤  hcs.js (T08) — stay/eat cards only, NEVER synthesize
                                          ▼
       sortByTotal()  ◄── xray(item) (static fee model) ─► true total (mono)
                                          │
       CTA ─► buildDeepLink(item) ─► https://tp.media/r?marker=…&p=…&u=…&sub_id=…   (full encoded brand URL)
       "show all options" toggle ─► includeNonAffiliate flag (D-002, never locked off)
```
- **No live rates** in v0 (T05.5 is the v1.x adapter). **No scraping** (`CLAUDE §12.12`). HCS is imported, not reimplemented.

## 2. Affiliate deep-link builder (`API-SPEC §6`)
```js
function buildDeepLink({ programId, brandUrl, subId }) {
  const u = encodeURIComponent(brandUrl);                 // FULL brand deep link (e.g. Booking search URL w/ aid, dates, dest_id, currency)
  return `https://tp.media/r?marker=${MARKER}&p=${programId}&u=${u}&sub_id=${subId}`;
}
```
- `MARKER`/`subId` are **client-safe** (public partner id + sub-tag). The **bulk partner-links token API is proxy-only** — never ship that token client-side (`API-SPEC §0`).
- Malformed/empty → fall back to the plain `brandUrl` (no broken redirect).

## 3. Card render & "show all options" toggle
- `renderCards(category, { includeNonAffiliate })` draws the comparison set; each affiliate CTA carries a visible **affiliate tag** (FR-T05-02).
- The **toggle** sets `includeNonAffiliate` (default the trust-safe state per D-002) and re-renders; the affiliate-only view is **never a locked state** — the toggle is always present and reversible.

## 4. Total-cost X-ray & sort (T05.4/T05.6)
```js
function xray(item) {                       // static v0 fee model (OQ-T05-4)
  const extras = (item.fees||[]).reduce((a,f)=>a+f.amount,0);
  return { base:item.base, extras, total:item.base+extras };  // mono display, labeled non-live
}
const sorted = items.slice().sort((a,b)=> xray(a).total - xray(b).total);  // sort by TRUE total, not headline (G2)
```
- v0 totals are static/curated and **caveated**; the seam for live rates (T05.5) is `fetchRates(query)` returning the same item shape — swap data source without touching render.

## 5. HCS overlay (T08)
```js
import { getVenueHCS } from '/assets/js/hcs.js';
const hcs = getVenueHCS(cityData, { venue_id });   // stay/eat cards
// renderBadge(hcs) + renderBreakdown(hcs); unverified → neutral chip, never a number (FR-T05-07)
```

## 6. Currency & freshness
- Display currency from the T20 preference; conversion via exchangerate (T13) where shown. Every price carries a **freshness/non-live caveat** in v0 (`CLAUDE §8`).

## 7. Errors & edge cases
| Case | Handling |
|---|---|
| No results | Empty state + adjust-filters hint. |
| Provider unavailable | "unavailable" card; others still compare. |
| Deep-link malformed | Fall back to plain brand URL. |
| HCS missing | Neutral chip (no number). |
| Currency unset | Locale default. |

## 8. Performance & resilience
- Static cards; render is O(items). No network in v0 except optional currency display. Lighthouse ≥ 90.

## 9. Security & integrity
- `marker`/`sub_id` client-safe; **token API proxy-only**. **No scraping** of OTA/airline sites. Urgency only on real signals (none in v0 — OQ-T05-5). No secrets in client.

## 10. v1.x extensions (seams stubbed)
- **Live rates (T05.5):** `fetchRates()` adapter (Amadeus/Duffel/Kiwi/Travelpayouts). · **Live X-ray** from real fee breakdowns. · Deeper workspace↔compare linking.

## 11. Open technical questions
- v0 data source (OQ-T05-1) · marker/program IDs (OQ-T05-2) · first live adapter (OQ-T05-3) · X-ray fee list (OQ-T05-4) · v0 urgency signals (OQ-T05-5, recommend none).

---

### Self-review
```bash
FILE="docs/tech-specs/T05-Compare-Engine-Tech-Spec-v1.0.md"
echo "== mechanisms =="; for k in "buildDeepLink" "tp.media" "includeNonAffiliate" "xray" "sortByTotal\|sort by" "getVenueHCS" "fetchRates"; do grep -qiE "$k" "$FILE" && echo "ok: $k" || echo "MISSING: $k"; done
echo "== doctrine =="; grep -qi "token api proxy-only\|proxy-only" "$FILE" && echo "ok: token proxy-only"; grep -qiE "no scraping|never scrap|not.*scrap" "$FILE" && echo "ok: no-scrape"; grep -qiE "never synthesize|never a number" "$FILE" && echo "ok: HCS honesty"
echo "== forbidden (should be empty) =="; grep -niE "shimmer|fatwa| TODO|lorem" "$FILE"
```
