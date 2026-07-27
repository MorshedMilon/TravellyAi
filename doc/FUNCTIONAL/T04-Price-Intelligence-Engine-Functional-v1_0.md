# T04 · Price Intelligence Engine (v0) — Functional Contract v1.0 (light)

| Field | Value |
|---|---|
| Module ID | T04 |
| Companion PRD | `T04-Price-Intelligence-Engine-PRD-v1.0.md` |
| Companion Tech Spec | `T04-Price-Intelligence-Engine-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 |
| Date | 2026-06-18 |
| Doc type | **Functional (light)** — engine/backend, no screens of its own; behavioural contract + rendering rules consumers must honor |

> T04 is headless. This light Functional Doc states the **behaviour consumers rely on** (normalize, total, link), the **rendering contract** for the surfaces that show its output, and acceptance criteria mapped to the FRs.

---

## 1. Behavioural guarantees (what a consumer can rely on)

| Capability | Input | Guaranteed output | Guarantee |
|---|---|---|---|
| Normalize | any price input | `{ amount, currency, category, source, provenance, asOf }` | rejects untagged prices |
| Currency convert | amount, from, display ccy | amount in display currency | daily-cached rate; `asOf` surfaced |
| True total | line items | `{ total, byCategory[], partial }` | all categories; partial flagged when a price is missing |
| Provenance | per line item | `estimate` / `user` / `affiliate` / `api` | estimate **never** shown as confirmed |
| Affiliate link | brand URL + program | `tp.media/r?...` labeled link | full brand link; token API stays proxy-side |

## 2. Provenance behaviour (the honesty rule)

| Provenance | Means | How consumers must render |
|---|---|---|
| `estimate` | planner's realistic guess (T02) | mark distinctly ("≈" / "est." chip); never identical to a confirmed price |
| `user` | user-entered | shown as user's own figure |
| `affiliate` | from a structured affiliate source | labeled; booking via labeled `tp.media` link |
| `api` (v1.x) | live fare feed | confirmed price; out of v0 scope |

## 3. Affiliate-compliance behaviour (governance, non-negotiable)

| Rule | Behaviour |
|---|---|
| Labeling | every affiliate CTA carries a visible affiliate label |
| Show-all | the page keeps a permanent "show all options incl. non-affiliate" toggle |
| Sort | priced options default-sort by **true total cost**, never by commission |
| Urgency | **no** urgency/scarcity copy in v0 (permitted only with real T06 output, D-001) |

## 4. Degradation behaviour

| Failure | T04 returns | Consumer expectation |
|---|---|---|
| Missing price | item excluded, `partial:true` | total shown with "partial — some prices unavailable" note |
| exchangerate down | last-cached rate + `asOf` | "rates as of {date}" |
| Affiliate build fails | plain brand link (still labeled) | never a dead CTA |
| Stale estimate | `asOf` set, threshold-flagged | "estimate may be outdated" |
| Price-suppressed by provider | item with no number | "see price on {brand}" via labeled link |

## 5. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | Any input normalizes to the full schema; untagged prices are rejected. | FR-T04-01, 05 |
| AC-2 | All v0 categories are representable in a total. | FR-T04-02 |
| AC-3 | Mixed-currency items total correctly in the display currency. | FR-T04-03 |
| AC-4 | Itinerary total = sum of category line items, with a per-category breakdown. | FR-T04-04 |
| AC-5 | Estimates are tagged and never rendered as confirmed prices. | FR-T04-05 |
| AC-6 | Affiliate links match the `tp.media/r` pattern with marker/program/encoded URL/sub_id. | FR-T04-06 |
| AC-7 | Every affiliate CTA is labeled and the show-all toggle is present. | FR-T04-07 |
| AC-8 | Default sort is true total cost, not commission. | FR-T04-08 |
| AC-9 | Consumers read totals/links from the one shared module; none recompute. | FR-T04-09 |
| AC-10 | No urgency/scarcity copy appears anywhere in v0. | FR-T04-10 |
| AC-11 | Missing price → partial total + note; currency-down → cached rate + as-of. | FR-T04-11 |
| AC-12 | Token/inventory APIs are proxy-only; client bundle has no secret. | FR-T04-12 |

## 6. Out of scope / handoffs

- **Side-by-side comparison UI →** T05 (reads the normalized model).
- **Trend/prediction dashboards →** T06 (needs the v1.x history graph).
- **Budget bar / X-ray rendering →** T03 (renders the model T04 returns).
- **Live fare ingestion (Amadeus/Duffel/Kiwi) →** v1.x, proxy, feeds T05.
- **Marker/program IDs →** OQ-T04-2 / OQ-T05-2 (Travelpayouts dashboard).

## 7. Self-review
```bash
FILE="docs/functional/T04-Price-Intelligence-Engine-Functional-v1.0.md"
grep -qi "Acceptance criteria" "$FILE" && echo "ok: AC section"
grep -cE "AC-[0-9]+ " "$FILE"                 # expect 12
grep -cE "FR-T04-[0-9]{2}" "$FILE"            # every AC traces to an FR
grep -qi "show all options" "$FILE" && echo "ok: show-all rule"
grep -niE "shimmer|lorem" "$FILE"             # clean
```
