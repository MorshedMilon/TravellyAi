# T06 · Live Pricing Dashboard (Insights & Prediction) — Functional Specification v1.0

| Field | Value |
|---|---|
| Module ID | T06 |
| Page | `insights.html` |
| Companion PRD | `T06-Insights-Prediction-PRD-v1.0.md` |
| Companion Tech Spec | `T06-Insights-Prediction-Tech-Spec-v1.0.md` |
| Phase / Status | 2 / 🔵 (pulled toward MVP) |
| Date | 2026-06-18 |
| Doc type | **Functional** — behaviour layer |

> Screen behaviour for the trends/prediction dashboard, the observed-vs-predicted separation, and acceptance criteria.

---

## 1. Scope & surfaces

`insights.html` — route trend + prediction. A compact version (trend + verdict) embeds in `workspace.html`. Trends/prediction **only** — comparison lives in `compare.html`, live deals in `deals.html`.

## 2. Screen behaviour

- **Route selector** — pick/switch the route or trip leg.
- **Fare chart** — observed (solid) and predicted (dashed) with a legend; confidence band around the predicted segment; the observed→forecast boundary is explicit.
- **Verdict module** — plain call (Book now / Wait / Watch / Not enough signal) + confidence meter (mono %).
- **Observed tiles** — today's low/high, 7-day trend, route average (mono).
- **Event-context strip** — known events affecting the route, labeled as context (not prediction).
- **Preview chip** — "Preview · sample data" until live data is wired.
- **Alert CTA** — set a price alert for the route.

## 3. State behaviour (the honesty core)

| Data state | Predicted panel | Verdict |
|---|---|---|
| No history | hidden — "collecting data" | — |
| Below threshold | hidden — "predictions arrive as we learn this route" | — |
| Enough history, low confidence | shown with wide band | "Watch / not enough signal" |
| Enough history, good confidence | shown with band | Book / Wait |
| T04 down | cached snapshot + "as of" | from cache, marked |

Observed is always shown when any data exists; predicted is **never** shown without sufficient history, and the two are never merged into one unlabeled line.

## 4. End-to-end flows

**Flow A — Mature route**
Open insights → observed chart + tiles → enough history → dashed forecast + band → "Book now, 81% confidence" → set alert or go to compare.

**Flow B — New route (no history)**
Open insights → observed chart only → predicted panel replaced by "collecting data — predictions arrive as we learn this route." No verdict, no fabricated forecast.

**Flow C — Volatile/low-confidence**
Forecast shown with a wide band → verdict "Watch — not enough signal yet." No false precision, no urgency copy.

## 5. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | Observed panel shows low/high, 24h + 7d trend, average from T04 data. | FR-T06-01 |
| AC-2 | Predicted panel appears only at/above the history threshold; else "collecting data." | FR-T06-02 |
| AC-3 | Observed and predicted are visually + textually distinct, never merged. | FR-T06-03 |
| AC-4 | Predictions show confidence; low confidence widens band / withholds verdict. | FR-T06-04 |
| AC-5 | Urgency/"best time to book" copy appears only with model-backed output. | FR-T06-05 |
| AC-6 | Verdict is given only when confidence supports it. | FR-T06-06 |
| AC-7 | Event context is shown where data exists, labeled as context. | FR-T06-07 |
| AC-8 | All numbers are display-currency, in mono. | FR-T06-08 |
| AC-9 | Series come from T04; T06 computes/stores no prices. | FR-T06-09 |
| AC-10 | No/low history or T04 down → graceful state, never a fabricated line. | FR-T06-10 |
| AC-11 | Fully usable with Halal Mode off. | FR-T06-11 |
| AC-12 | Route trend/verdict is embeddable in the workspace via a shared module. | FR-T06-12 |

## 6. Empty / error / loading catalogue

| Context | Loading | Error | Empty |
|---|---|---|---|
| Chart | skeleton line | "couldn't load history" + retry | "collecting data" |
| Verdict | — | "unavailable" | "not enough signal yet" |
| Event strip | — | omit | omit (absence ≠ none) |

## 7. Out of scope / handoffs

- **Provider comparison →** T05 (`compare.html`).
- **Live deals listing →** T04 (`deals.html`).
- **Normalization / history collection →** T04.
- **Alert delivery →** notifications (later).

## 8. Self-review
```bash
FILE="docs/functional/T06-Insights-Prediction-Functional-v1.0.md"
grep -cE "AC-[0-9]+ " "$FILE"   # expect 12
grep -cE "FR-T06-[0-9]{2}" "$FILE"
grep -qi "collecting data" "$FILE" && echo "ok: history-gate state"
grep -qi "never merged\|never be merged\|distinct" "$FILE" && echo "ok: split"
```
