# T16 · Discover — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T16 |
| Companion PRD | `T16-Discover-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP (D-012) |
| Date | 2026-06-18 |
| Stack | Vanilla JS, curated dataset, T01/T02/T04/HalalCore/T08 |
| Locked sources | CLAUDE.md · DECISIONS D-012/D-011 · T01/T02/T04/T08/HalalCore · TRAVELLYAI_DESIGN §8.2 · DEFINITION-OF-DONE.md |

> **How** the discovery hub is built. Curated/data-driven for MVP (no AI feed — that's deferred T24). The **what/why** is in the PRD.

---

## 1. Architecture overview

```
/data/discover/*.json (curated destinations + collections + fit metadata)
        │ loadDiscover()
        ▼
/assets/js/discover.js   (T16)
  ├─ filter(items, vector|chips)  ──► T01 enum filters (incl. halal-friendly)
  ├─ order(items, vector)         ──► better-fit first (T01), without hiding others
  ├─ estimate(item)               ──► T04 (display ccy, provenance:estimate)
  └─ planThis(item)               ──► T02 brief (city + theme + constraints)   (T16.6 → T02)
        │
        └─ MVP: curated only. Deferred (v1.x): heritage circuits + personalized feed (T24).
```

## 2. Destination/collection model

```js
// /data/discover/cities.json (curated)
{ "id":"tokyo", "name":"Tokyo",
  "tags":["foodie","culture","walkable","mid"],          // map to T01 vibes/budget
  "halal_friendly": true,                                  // from Halal Core/T08 data
  "fit_reasons":["great street food","excellent transit","mid-budget"],
  "est_from": { "amount":1842, "currency":"USD" }          // rendered via T04, marked estimate
}
```

## 3. Filtering & ordering

```js
import { getVector, halalMode } from '/assets/js/values.js';
export function filter(items, chips){
  return items.filter(it =>
    chips.vibes.every(v => it.tags.includes(v)) &&
    (!chips.budget || it.tags.includes(chips.budget)) &&
    (!chips.halalFriendly || it.halal_friendly === true)   // works even with Halal Mode off
  );
}
export function order(items, vector){ /* score by overlap with vector; stable, hides nothing */ }
```

## 4. Estimate + plan-this handoff

```js
import { toDisplay } from '/assets/js/pricing.js';
async function estimate(it, ccy){ return it.est_from ? await toDisplay(it.est_from.amount, it.est_from.currency, ccy) : null; }
// "Plan this":
function planThis(it){ return { brief: briefFrom(it), source:'discover' }; } // → T02 generate()
```

## 5. Honesty

- Curated data only; fit-reasons come from the dataset, never invented at runtime.
- Prices are T04 estimates, marked ("≈"); never a fabricated confirmed price.
- No matches → fewer/zero cards honestly; never padded with invented destinations.

## 6. Data store & schema

- Static `/data/discover/*.json` (MVP). No user writes here; "Plan this" creates a trip via T02/T03 (Supabase). v1.x: T24 personalized feed adds dynamic sourcing.

## 7. Consumption contract

```js
import { loadDiscover, filter, order, planThis } from '/assets/js/discover.js';
const items = order(filter(await loadDiscover(), chips), await getVector());
// card "Plan this" → T02.generate(planThis(item).brief)
```

## 8. UI rendering (bind to TRAVELLYAI_DESIGN §8.2)

Filter chips (T01 vocab + halal-friendly); destination cards = procedural gradient + SVG silhouette header + name overlay + fit-reasons + estimate (mono, "≈") + "Plan this"; themed rails. Hover lift, no shimmer; Halal Score chips only with Halal Mode on; reduced-motion; AA.

## 9. Performance & resilience

- Static dataset loads fast + caches; filtering/ordering O(n) over a modest set.
- Estimate/halal data unavailable → card without price / fewer cards; never fabricated.

## 10. Security & integrity

- Public browse; "Plan this" that *saves* uses the T00 session (sign-in prompt if needed).
- No fabricated content; curated dataset is the source of truth for MVP.

## 11. Open technical questions

- Dataset scope (OQ-T16-1, align with T08 launch cities); fit-reason authoring (OQ-T16-2); v1.x order heritage vs feed (OQ-T16-3).

---

### Self-review
```bash
FILE="docs/tech-specs/T16-Discover-Tech-Spec-v1.0.md"
grep -qi "curated" "$FILE" && echo "ok: curated/no-AI-feed (MVP)"
grep -qi "planThis\|Plan this" "$FILE" && echo "ok: T02 handoff"
grep -qi "halal_friendly\|halal-friendly" "$FILE" && echo "ok: halal filter w/ mode off"
grep -qi "never fabricated\|never invented\|never padded" "$FILE" && echo "ok: honesty"
```
