# T06 · Live Pricing Dashboard (Insights & Prediction) — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T06 |
| Companion PRD | `T06-Insights-Prediction-PRD-v1.0.md` |
| Phase / Status | 2 / 🔵 (pulled toward MVP) |
| Date | 2026-06-18 |
| Stack | Vanilla JS + SVG charts; reads T04 price graph; Supabase anon (alerts) |
| Locked sources | CLAUDE.md · DECISIONS D-001 · T04 Tech-Spec · API-SPEC · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md |

> **How** trends and predictions are derived and drawn. T06 reads T04's history; it owns no price data. The **what/why** is in the PRD.

---

## 1. Architecture overview

```
T04 price graph (route history)  +  event data
        │
        ▼
/assets/js/insights.js   (T06)
  ├─ observed(route)   ──► { lowToday, highToday, trend24h, trend7d, avg }
  ├─ predict(route)    ──► { likelyChange, bestBookBy, confidence, band } | { ready:false }
  ├─ verdict(pred)     ──► 'book' | 'wait' | 'watch' | 'insufficient'
  └─ render(route)     ──► SVG chart (observed solid / predicted dashed) + verdict + tiles
        │
        └─ embeds route trend/verdict into workspace (T03)
```
- **Observed** can render from partial data. **predict()** returns `{ready:false}` until history ≥ `MIN_HISTORY` (OQ-T06-1).
- T06 stores no prices; only optional user alert prefs (Supabase, RLS).

## 2. Observed (reference shape)

```js
export function observed(series){            // series = T04 route history points
  if (!series || !series.length) return { ready:false, reason:'no-data' };
  const today = series.filter(isToday);
  return {
    ready:true,
    lowToday: min(today), highToday: max(today),
    trend24h: pctChange(series, 1), trend7d: pctChange(series, 7),
    avg: mean(series), asOf: latest(series).t
  };
}
```

## 3. Predicted (gated, never fabricated)

```js
const MIN_HISTORY = /* days, OQ-T06-1 */ 21;
export function predict(series){
  if (history(series) < MIN_HISTORY) return { ready:false, reason:'collecting' };  // no guess
  const f = model(series);                    // transparent baseline first (OQ-T06-2)
  return { ready:true, likelyChange:f.delta, bestBookBy:f.window,
           confidence:f.conf, band:f.band };  // band widens as conf falls
}
export function verdict(p){
  if (!p.ready) return 'insufficient';
  if (p.confidence < 0.55) return 'watch';     // low conf → no strong call
  return p.likelyChange > 0 ? 'book' : 'wait';
}
```
- **Observed vs predicted never merged:** they are separate series with separate styles and a legend (PRD FR-03).
- Urgency copy is emitted **only** from a `ready` prediction with sufficient confidence (D-001).

## 4. Chart rendering (SVG)

- Observed = solid teal path (+ soft area). Predicted = **dashed gold** path from the last observed point. Confidence band = gold-tint polygon around the predicted path, widening with uncertainty.
- A live "current point" pulse uses the sanctioned online-pulse animation; freezes under reduced-motion.
- X-axis labeled with the observed→forecast boundary explicit.

## 5. Honesty gate

- `validate-insights.mjs` (CI): no predicted output when history < `MIN_HISTORY`; observed and predicted series carry distinct labels; urgency strings appear only when a `ready` verdict exists. Build fails otherwise (DoD L3, D-001).

## 6. Data store & schema

- **Reads:** T04 historical price graph (route-level), display-currency via T04, event data source.
- **Writes:** optional alert prefs (`alerts` table, RLS) — route, target, channel.
- No price persistence in T06.

## 7. Consumption contract (T03)

```js
import { observed, predict, verdict, render } from '/assets/js/insights.js';
const o = observed(series); const p = predict(series);
// workspace embeds a compact trend + verdict(p); full view lives on insights.html
```

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md)

Mono numerics; serif verdict call with gold-italic emphasis; confidence meter; "Preview · sample data" chip until live. Purposeful live-data motion only (no decorative shimmer); reduced-motion freezes it; AA contrast.

## 9. Performance & resilience

- Series math is O(n) over route points; charts are static SVG with one pulsing node.
- T04 unavailable → cached snapshot + "as of" note; never a fabricated series.

## 10. Security & integrity

- Client-safe; Supabase anon (RLS) for alerts only. No secrets.
- Honesty gates (no ungrounded prediction; labeled split; earned urgency) enforced in CI.

## 11. Open technical questions

- `MIN_HISTORY` value (OQ-T06-1); model approach (OQ-T06-2); confidence→band/verdict mapping (OQ-T06-3); event data source (OQ-T06-4); MVP slice = observed-only? (OQ-T06-5).

---

### Self-review
```bash
FILE="docs/tech-specs/T06-Insights-Prediction-Tech-Spec-v1.0.md"
grep -qi "MIN_HISTORY" "$FILE" && echo "ok: history gate"
grep -qi "never merged\|never fabricated\|no guess" "$FILE" && echo "ok: honesty"
grep -qi "dashed" "$FILE" && echo "ok: observed/predicted split"
grep -qi "validate-insights" "$FILE" && echo "ok: CI gate"
```
