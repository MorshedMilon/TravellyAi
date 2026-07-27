# T06 · Live Pricing Dashboard (Insights & Prediction) — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | T06 |
| Page | `insights.html` (trends/prediction only) |
| Companion Tech Spec | `T06-Insights-Prediction-Tech-Spec-v1.0.md` |
| Companion Functional | `T06-Insights-Prediction-Functional-v1.0.md` |
| Phase / Status | 2 / 🔵 (pulled toward MVP) ⭐ |
| Date | 2026-06-18 |
| Layer | Layer 3 · Pricing Intelligence |
| Locked sources | CLAUDE.md · POSITIONING v1.0 · DECISIONS D-001 · T04 PRD/Tech-Spec · T01 · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md |

> *Canonical positioning (quote verbatim, POSITIONING v1.0):*
> **TravellyAI is an AI travel-intelligence platform that helps anyone plan, price, predict, and book better trips from one intelligent workspace. Users set their preferences, describe a dream journey in plain language, and TravellyAI compares live travel data across providers in real time — surfacing true total cost, price trends, and when to book, all grounded in real market data. For travelers who want it, an optional Halal Mode adds halal-aware scoring, prayer-friendly scheduling, and a dedicated Hajj & Umrah suite — off by default, and never required to get full value from the platform.**

> This is the **"predict"** in plan · price · predict · book — the stock-market-style view. It **shows** trends and prediction; it does not normalize (T04) or compare (T05). **Brand-new module — no prior spec.**

---

## 1. Overview & Purpose

T06 is the per-route/per-trip dashboard that shows **how fares move** and, where the data supports it, **when to book**. It has two clearly separated halves:

- **Observed** (ships as soon as T04 has collected any data): today's low/high, 24h and 7-day trend, route average.
- **Predicted** (activates only once T04's historical price graph has enough history): likely price change, best-time-to-book window, and a confidence band.

The non-negotiable rule: **observed and predicted are labeled distinctly and never blended.** Prediction is a model over real collected history — never an AI guess, never a fabricated number. This honesty is what *earns* the right (D-001) to show "best time to book" urgency copy at all.

## 2. Goals & Success Metrics

| Goal | Metric | Target |
|---|---|---|
| Honest split | Observed and predicted ever visually merged | 0 (hard rule) |
| Grounded prediction | Predicted values shown without sufficient history | 0 |
| Decision support | Routes with a clear book/wait verdict (when data allows) | as data permits |
| Earned urgency | "Best time to book" copy not backed by model output | 0 (D-001) |
| Useful day one | Observed dashboard usable before prediction exists | yes |

## 3. User Stories & Personas

- **Deal-timer (Sara):** "Show me how this fare has moved and whether to buy now or wait."
- **Skeptic (Tom):** "If you're predicting, show me the confidence — and don't dress up a guess as data."
- **Planner (Maya):** "Tell me the best window to book so I can plan around it."
- **Consuming surface (T03):** "Embed the route's trend + verdict into the workspace."

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-T06-01 | T06 MUST render a per-route **observed** panel: today's low/high, 24h trend, 7-day trend, route average — sourced from T04 collected data. |
| FR-T06-02 | T06 MUST render a **predicted** panel (likely change, best-book window, confidence band) **only when** T04 history meets a minimum-history threshold; otherwise it MUST show a "collecting data" state, not a guess. |
| FR-T06-03 | Observed and predicted MUST be **visually and textually distinct** (e.g. solid vs dashed, labeled) and MUST NOT be blended into a single unlabeled series. |
| FR-T06-04 | Any predicted value MUST display its **confidence** (band and/or %); low confidence MUST widen the band or withhold the verdict, never silently inflate certainty. |
| FR-T06-05 | "Best time to book" / urgency copy MAY appear **only** when it reflects real model output (D-001); it MUST NOT be manufactured. |
| FR-T06-06 | T06 MUST give a plain **verdict** (book now / wait / watch) only when confidence supports it; otherwise "not enough signal yet." |
| FR-T06-07 | T06 MUST support **event-collision awareness** (flagging known events that affect price/crowds on the route) where data exists, labeled as context not prediction. |
| FR-T06-08 | All numbers MUST be in the user's display currency and rendered in **mono**. |
| FR-T06-09 | T06 MUST read history/series from **T04** (the price graph); it MUST NOT compute or store its own prices. |
| FR-T06-10 | T06 MUST degrade gracefully: no/low history → observed-only or "collecting data"; T04 unavailable → cached snapshot + "as of" note, never a fabricated line. |
| FR-T06-11 | T06 MUST be universal-first (no Halal-Mode dependency); halal context is not required to use it. |
| FR-T06-12 | T06 MUST expose its route verdict/series for embedding in `workspace.html` (T03) via a shared module. |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN.md)

`insights.html` — route selector; **fare chart** with observed (solid teal) and predicted (dashed gold) clearly legended, plus a confidence band (gold tint); a **verdict module** (serif call + confidence meter, mono %); observed stat tiles (low/high, 7-day trend, average); an event-context strip; a price-alert CTA. A persistent **"Preview · sample data"** chip until live data is wired. Numbers in mono. No shimmer; the live-data motion (ticker/point pulse) is purposeful, not decorative, and freezes under reduced-motion (SKILL §15). No urgency copy unless model-backed.

> Note: the existing `insights.html` draft mixed in compare/deals content; under the locked page split it is **trimmed to trends/prediction only** at build time. Live compare → `compare.html`; live pricing/deals → `deals.html`.

## 6. Data Model & API Integration

- **Source:** T04's **historical price graph** (route-level price memory) — the v1.x half of T04. Observed metrics can derive from partial data; prediction requires the min-history threshold.
- **Events:** an event/calendar data source for collision awareness (labeled context).
- **Currency:** display-currency normalization via T04.
- **No own price store** — T06 reads T04; it persists only user dashboard prefs/alerts (Supabase, RLS) if any.

## 7. AI Behavior & Prompts

Prediction is a **statistical/model output over real collected history**, not generative AI text. The model never invents a price; below the history threshold it withholds prediction. If AI is used to *phrase* a verdict, the underlying numbers still come from the model, and the phrasing must not overstate confidence. This is the load-bearing "grounded in real market data / never fabricated prices" claim (POSITIONING rule 2).

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| No history | Observed-only or "collecting data — predictions arrive as we learn this route." |
| Below history threshold | No predicted panel; explain why. |
| Low confidence | Wider band, withhold verdict ("not enough signal yet"). |
| T04 unavailable | Cached snapshot + "as of {time}"; never a fabricated series. |
| Event data missing | Omit event strip (absence ≠ "no events"). |
| Volatile route | Show volatility honestly; avoid a false-precision verdict. |

## 9. Dependencies & Cross-Module Links

- **Depends on:** T04 full price graph (history). Observed half needs collected data; predicted half needs the threshold.
- **Consumed by:** T03 (embeds route trend/verdict); D-001 urgency copy is licensed *by* T06 output.
- **Boundary:** T06 shows trends/prediction; it never compares providers (T05) or lists live deals (T04/`deals.html`).

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0:** 11 sections; FRs testable; canonical paragraph; observed-vs-predicted-never-blended rule explicit; no-fabrication rule explicit; open questions mirrored.
- **L1:** observed dashboard renders from T04 data; predicted panel gated on history threshold; confidence shown; verdict withheld at low confidence; no manufactured urgency; mono numerics; design + a11y + reduced-motion gates.

## 11. Open Questions & Decisions Log

| ID | Question | Status |
|---|---|---|
| OQ-T06-1 | **Minimum-history threshold** before predictions activate. | Open — set with T04 graph. |
| OQ-T06-2 | Prediction **model approach** (baseline heuristic vs learned) for v1. | Open — propose transparent baseline first. |
| OQ-T06-3 | **Confidence** computation + how it maps to band width / verdict gating. | Open. |
| OQ-T06-4 | Event-collision **data source**. | Open. |
| OQ-T06-5 | What ships in the MVP slice (observed-only?) vs full (prediction). | Open — propose observed-first, prediction when history exists. |

> Locked inheritance: **D-001** — urgency/scarcity copy permitted only when grounded in real T06 model output. T06 is the *only* source that licenses it.

---

### Self-review
```bash
FILE="docs/prd/T06-Insights-Prediction-PRD-v1.0.md"
grep -qi "plan, price, predict, and book" "$FILE" && echo "ok: canonical para"
grep -qi "never be blended\|never blended\|MUST NOT be blended" "$FILE" && echo "ok: no-blend rule"
grep -qi "collecting data\|minimum-history\|min-history\|threshold" "$FILE" && echo "ok: history gate"
grep -cE "FR-T06-[0-9]{2}" "$FILE"  # expect 12
```
