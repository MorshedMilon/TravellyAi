# T08 · Halal Score (Halal Trust Score) — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T08 |
| Companion PRD | `T08-Halal-Score-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 |
| Date | 2026-06-18 |
| Supersedes | `T08-Halal-Confidence-Engine-Tech-Spec-v1.0` (HCS naming) |
| Stack | Vanilla JS, deterministic; imports Halal Core; Supabase anon (reviews, v1.x) |
| Locked sources | CLAUDE.md · HalalCore Tech-Spec · DECISIONS · API-SPEC · DEFINITION-OF-DONE.md |

> **How** the Halal Trust Score is composed and served. Primitives come from Halal Core; T08 owns only the composite. The **what/why** is in the PRD.

---

## 1. Architecture overview

The Halal Trust Score is a **deterministic, client-side function over sourced signals**. No AI, no server compute in v0.

```
Halal Core: SIGNAL_DEFS · loadCity() · venueProximity()
        │  (imported — not redefined)
        ▼
/assets/js/hcs.js   (T08 — composite only)
  ├─ VALUE_SCORE      // enum value → [0,1]  (T08's scoring opinion)
  ├─ computeHCS(signals) ──► { score, band, signals[], basis }
  └─ getVenueHCS(cityData, sel) ──► uses Halal Core loadCity result
        │
        └─ consumed by: T02 T03 T05 T25  (gated on T01 halalMode())
```

- **Boundary (key):** signal *enums + default weights* and dataset loading live in **Halal Core**; the *value-score mapping, coverage rule, banding, and `computeHCS`* live in **T08**. Single implementation each (DoD reuse rule).
- v1.x: `community` signal sources from Supabase `reviews`.

## 2. Imports from Halal Core

```js
import { SIGNAL_DEFS, loadCity, venueProximity } from '/assets/js/halal-core.js';
import { halalMode } from '/assets/js/values.js';
// SIGNAL_DEFS supplies: signal keys, value orderings, and default WEIGHT per signal.
```

## 3. Composite formula (T08-owned)

```js
const VALUE_SCORE = {
  food_cert: { certified:1.0, muslim_owned:0.85, self_declared:0.45, unknown:0.0 },
  alcohol:   { none:1.0, byob:0.5, served:0.15, unknown:0.3 },
  prayer:    { onsite:1.0, nearby:0.7, none:0.1, unknown:0.2 },
  modesty:   { yes:1.0, partial:0.6, no:0.1, unknown:0.3 },
  community: { strong:1.0, some:0.6, none:0.2, unknown:0.3 }
};
const WEIGHT = SIGNAL_DEFS.weights; // e.g. {food_cert:.35,alcohol:.25,prayer:.15,modesty:.10,community:.15}
const COVERAGE_MIN = 0.60;

export function computeHCS(signals){
  let raw=0, coverage=0, out={};
  for (const key of Object.keys(WEIGHT)){
    const s = signals[key];
    const known = s && s.value && s.value!=='unknown';
    const v = s ? (VALUE_SCORE[key][s.value] ?? 0) : 0;
    if (known) coverage += WEIGHT[key];
    raw += WEIGHT[key]*v;
    out[key] = s ? { ...s, points: Math.round(100*WEIGHT[key]*v) } : { value:'unknown', points:0 };
  }
  const score = coverage >= COVERAGE_MIN ? Math.round(100*raw) : null;  // never a score without coverage
  return { score, band: band(score, coverage), signals: out, basis:{ coverage } };
}
```

## 4. Bands & the unverified rule

```js
function band(score, coverage){
  if (coverage < 0.60 || score == null) return 'unverified';  // absence ≠ low
  if (score >= 80) return 'high';
  if (score >= 55) return 'moderate';
  return 'low';
}
```
- Thresholds proposed (PRD OQ-T08-2). **Never** output a numeric score when `coverage < 0.60`.

## 5. Honesty gate (the moat)

- `validate-halal-score.mjs` (CI): every venue matches schema; every non-`unknown` signal has a `source`; **no numeric score may exist with coverage < 0.60**; no fatwa/madhab tokens. Build fails otherwise (DoD L3).
- `computeHCS` is pure/synchronous/testable: known fixtures → expected score+band; missing → unverified; partial → capped.

## 6. Surfacing & gating

```js
export function getVenueHCS(cityData, sel){
  if (!halalMode()) return null;                 // score is a Halal-Mode feature
  const venue = pickVenue(cityData, sel);
  return computeHCS(venue.signals);              // { score, band, signals, basis } | unverified
}
// dietary:halal filter (FR-T08-12) may use Halal Core data WITHOUT a score, even when Halal Mode off.
```

## 7. Consumption contract (T02/T03/T05/T25)

```js
import { getVenueHCS } from '/assets/js/hcs.js';
const hcs = getVenueHCS(cityData, { venue_id });  // null if Halal Mode off
// render chip + breakdown only when hcs && hcs.band !== undefined
```
No consumer recomputes the score or redefines signals (DoD reuse rule).

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md)

Score chip in **mono** + band word; high=teal, verified/featured=gold, unverified=neutral grey (never red). Breakdown rows show per-signal points (mono) + source links. No devotional copy. No shimmer; reduced-motion honored; AA contrast.

## 9. Performance & resilience

- Pure function, O(signals) — negligible. City data cached by Halal Core.
- Halal Core/data failure → unverified, never a guessed score.

## 10. Security & integrity

- Client-safe; no secrets. Supabase anon (RLS) only for v1.x reviews.
- Honesty gates enforced in CI (no synthesized score; sources required; no fatwa/madhab).

## 11. Open technical questions

- Lock `SIGNAL_DEFS.weights` (OQ-T08-1) and band thresholds (OQ-T08-2) in DECISIONS before build.
- `prayer`/`modesty`/`community` value enums — confirm final value sets with Halal Core SIGNAL_DEFS.
- v1.x `community` from reviews: recompute strategy.

---

### Self-review
```bash
FILE="docs/tech-specs/T08-Halal-Score-Tech-Spec-v1.0.md"
grep -qi "COVERAGE_MIN" "$FILE" && echo "ok: coverage rule"
grep -qi "import.*halal-core" "$FILE" && echo "ok: imports Halal Core"
grep -qi "never.*score without coverage\|never a score\|never a guessed" "$FILE" && echo "ok: honesty"
grep -qi "halalMode" "$FILE" && echo "ok: Halal-Mode gate"
```
