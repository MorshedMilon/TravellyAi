# T08 · Halal Confidence Engine — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T08 |
| Companion PRD | T08-Halal-Confidence-Engine-PRD-v1.0.md |
| Phase / Status | 1 / 🟢 v0 → 2 / 🔵 |
| Date | 2026-06-13 |
| Stack | Vanilla JS, static JSON (`/data/cities/*.json`), Supabase (v1.x community) |
| Locked sources | CLAUDE-TravellyAI-v1.0.md · API-SPEC.md · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md · DECISIONS.md |

> This spec covers **how** HCS is computed and served. The **what/why** lives in the PRD. References the locked docs; does not restate them.

---

## 1. Architecture overview
HCS is a **deterministic, client-side scoring function** over **sourced signal data**. No AI, no server compute in v0.

```
/data/cities/{city}.json  ──►  loadCity()  ──►  venues[]
                                                  │
                            computeHCS(signals) ──┤ (pure function, documented formula)
                                                  ▼
                          { score, band, signals[], basis }  ──►  renderBadge() / renderBreakdown()
                                                  │
                 read by:  T02 planner · T05 compare · T25 Near Me  (import the same module)
```
- **One module** (`/assets/js/hcs.js`) exports `computeHCS()`, `loadCity()`, `getVenueHCS()`. T02/T05/T25 import it — single implementation (DoD reuse rule).
- v1.x: the `community` signal sources from Supabase `reviews`; everything else stays static-first.

## 2. Signal model
Five signals, each: `value` (enum), `weight` (fixed), `confidence` (0–1), `source` (URL or `internal:*`). Enums and meaning are in PRD §6.1.

| Signal | Weight | Best value → worst |
|---|---|---|
| `food_cert` | 0.35 | certified > muslim_owned > self_declared > unknown |
| `alcohol` | 0.25 | none > byob > served ; unknown = neutral-low |
| `prayer` | 0.15 | on_site > nearby_masjid_200m > none |
| `modesty` | 0.10 | gender_sections > family_area > none |
| `community` | 0.15 | verified_reviews_n (scaled) > none |

Weights are the proposed defaults (PRD OQ-1); lock final values in DECISIONS.md before build.

## 3. Scoring formula
Each signal maps its enum value to a **value score** `v ∈ [0,1]`:

```js
const VALUE_SCORE = {
  food_cert: { certified:1.0, muslim_owned:0.85, self_declared:0.45, unknown:0.0 },
  alcohol:   { none:1.0, byob:0.5, served:0.15, unknown:0.3 },
  prayer:    { on_site:1.0, nearby_masjid_200m:0.7, none:0.2, unknown:0.2 },
  modesty:   { gender_sections:1.0, family_area:0.6, none:0.3, unknown:0.3 },
  // community scaled by review count, capped:
  community: (n) => Math.min(1, (n||0)/10)   // 10+ verified reviews → 1.0
};
const WEIGHT = { food_cert:0.35, alcohol:0.25, prayer:0.15, modesty:0.10, community:0.15 };
```

**Composite (confidence-aware):**
```
points_i  = 100 * weight_i * value_i           // contribution shown in the breakdown
raw       = Σ (weight_i * value_i)             // 0..1 over present signals
coverage  = Σ weight_i  for signals with value ≠ unknown / has data
score     = round( 100 * raw )                 // only when coverage ≥ COVERAGE_MIN
```

- **COVERAGE_MIN = 0.60** (at least the heaviest signals known). Below it → `band:"unverified"`, `score:null`.
- **confidence** per signal is *displayed* and can *cap the band* (see §4) but does not silently inflate the number.

## 4. Bands & "unverified" rule
```js
function band(score, coverage, minConf) {
  if (coverage < 0.60 || score == null) return "unverified";      // absence ≠ low
  if (coverage < 0.80 || minConf < 0.5) return "moderate";        // partial → cap at moderate
  if (score >= 80) return "high";
  if (score >= 55) return "moderate";
  return "low";
}
```
Thresholds (high ≥ 80, moderate 55–79, low < 55) are proposed — confirm (PRD OQ-2). **Never** output a numeric score when `coverage < 0.60`.

## 5. Reference implementation (shape)
```js
// /assets/js/hcs.js
export function computeHCS(signals) {
  let raw = 0, coverage = 0, minConf = 1;
  const out = {};
  for (const key of Object.keys(WEIGHT)) {
    const s = signals[key];
    const v = s ? scoreValue(key, s.value) : 0;
    const known = s && s.value !== "unknown" && s.value != null;
    if (known) { coverage += WEIGHT[key]; minConf = Math.min(minConf, s.confidence ?? 0.5); }
    raw += WEIGHT[key] * v;
    out[key] = { ...s, points: Math.round(100 * WEIGHT[key] * v) };
  }
  const score = coverage >= 0.60 ? Math.round(100 * raw) : null;
  return { score, band: band(score, coverage, minConf), signals: out };
}
```
Pure, synchronous, testable. Unit tests assert: known fixtures → expected score/band; missing data → unverified; partial → capped at moderate.

## 6. Data store & schema
- **v0:** `/data/cities/{slug}.json` (PRD §6.2). Client `fetch()` + cache in memory; key venues by `venue_id` and by rounded `lat,lng` for Near Me proximity matching.
- **Validation:** a `scripts/validate-hcs.mjs` checks every venue against the schema, asserts each non-unknown signal has a `source`, and fails CI if a numeric score lacks coverage. (Honesty gate.)
- **v1.x community:** Supabase `reviews` (API-SPEC §7) → aggregate verified count → feeds `community.value = verified_reviews_n`.

## 7. Consumption contract (T02 / T05 / T25)
```js
import { getVenueHCS } from '/assets/js/hcs.js';
const hcs = getVenueHCS(cityData, { venue_id }) // or by lat/lng
// → { score, band, signals, basis } | { band:'unverified', score:null }
```
- **T02:** attaches `hcs` to each planned stop's JSON; planner must not synthesize it.
- **T05:** renders the badge + breakdown on hotel/restaurant cards.
- **T25:** overlays the badge on Near Me results.
All three import the same `hcs.js`; no duplicate logic (DoD reuse rule).

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md)
- `renderBadge(hcs)` → `teal-50` chip, mono score, band cue; unverified = neutral chip.
- `renderBreakdown(hcs)` → `glass-light` popover: per-signal label, value, `points` (mono), source link, plus the "informational, not a ruling" line. No shimmer; `prefers-reduced-motion` respected.

## 9. Performance & resilience
- City JSON is small (~30 venues); load once, cache. Lazy-load per city.
- Missing/oversized fetch → treat all venues as `unverified`; never block the planner.
- Scoring is O(signals) per venue — negligible.

## 10. Security & integrity
- No secrets; static data only in v0.
- **Integrity gate (the moat):** the validator (§6) blocks any venue that has a numeric score without sufficient sourced coverage. This is what keeps HCS trustworthy — enforce it in CI before deploy (DoD L3).

## 11. Open technical questions
- Final weights & band thresholds (PRD OQ-1/OQ-2) → lock in DECISIONS.md.
- Proximity match radius for Near Me venue↔HCS lookup. → set (e.g. 40 m).
- When community moves to Supabase, recompute on read vs nightly job. → decide at v1.x.

---

### Self-review
```bash
FILE="docs/tech-specs/T08-Halal-Confidence-Engine-Tech-Spec-v1.0.md"
grep -niE "shimmer|fatwa|TODO|lorem|api[_-]?key" "$FILE"     # should be clean
grep -qi "formula" "$FILE" && echo "ok: formula present"
grep -qi "unverified" "$FILE" && echo "ok: unverified rule present"
```
