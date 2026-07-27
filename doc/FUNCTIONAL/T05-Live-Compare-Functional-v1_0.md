# T05 · Live Compare — Functional Specification v1.0

| Field | Value |
|---|---|
| Module ID | T05 |
| Page | `compare.html` (component also embeds in `workspace.html`) |
| Companion PRD | `T05-Live-Compare-PRD-v1.0.md` |
| Companion Tech Spec | `T05-Live-Compare-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 |
| Date | 2026-06-18 |
| Doc type | **Functional** — behaviour layer |

> Screen behaviour for the side-by-side comparison, plus acceptance criteria proving the FRs.

---

## 1. Scope & surfaces

`compare.html` — the full comparison view. The same comparison component embeds in the workspace right pane (T03). Safety/halal signals ride along on rows when relevant.

## 2. Screen behaviour

- **Comparison list** — one row/card per option: provider tile + name + **affiliate label** (if affiliate), route/duration meta, **true total (mono)**, expandable breakdown (fare/bags/taxes/fees), Halal Score chip (only when Halal Mode on), action button.
- **Lowest total** row carries a teal "Lowest total" flag.
- **Footer bar** — the permanent **show-all toggle** ("Showing all options, including non-affiliate") + "Ranked by true total cost · never by commission."
- **Estimate marking** — any estimate line shows "≈/est." and never looks like a confirmed price.
- **Sort control** — default true total cost; user may re-sort (e.g. duration), but commission is never an option.
- **No urgency copy** anywhere (v0).

## 3. End-to-end flows

**Flow A — Compare & book**
Open compare → options ranked by true total → expand the lowest to see breakdown → tap View → routes via labeled affiliate link.

**Flow B — Show only affiliate**
Toggle show-all off → list narrows to affiliate options; toggle clearly reflects state; ranking still by total cost.

**Flow C — Halal Mode on**
Each row also shows a Halal Score chip → user weighs price + halal confidence together.

**Flow D — Missing price**
One provider has no price → shown as a "price unavailable" row, excluded from ranking, with a note; total comparison stays honest.

## 4. State & transition model

| State | Trigger | Next |
|---|---|---|
| `loading` | open page | fetch totals (T04) → `ranked` |
| `ranked` | toggle show-all | re-filter affiliate-only ↔ all |
| `ranked` | re-sort | re-order (never by commission) |
| `ranked` | Halal Mode on/off | show/hide score chips |
| row | View/Book | route via affiliate link (or labeled fallback) |

## 5. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | Each option's total comes from T04's normalized model. | FR-T05-01 |
| AC-2 | Default sort is true total cost ascending. | FR-T05-02 |
| AC-3 | Affiliate rows are labeled; show-all toggle is present and works. | FR-T05-03 |
| AC-4 | Each row shows a breakdown with estimates marked. | FR-T05-04 |
| AC-5 | Amounts are in the display currency, in mono. | FR-T05-05 |
| AC-6 | Halal Score chips appear only when Halal Mode is on. | FR-T05-06 |
| AC-7 | T01 weights only tie-break near-equal totals; total stays primary. | FR-T05-07 |
| AC-8 | No urgency/scarcity copy appears. | FR-T05-08 |
| AC-9 | Book routes via affiliate link; build failure → labeled plain link, never dead. | FR-T05-09 |
| AC-10 | Missing price → excluded "unavailable" row + note. | FR-T05-10 |
| AC-11 | Page is fully usable with Halal Mode off. | FR-T05-11 |
| AC-12 | Totals/scores are read from shared modules; none recomputed. | FR-T05-12 |

## 6. Empty / error / loading catalogue

| Context | Loading | Error | Empty |
|---|---|---|---|
| List | row skeletons | "couldn't load options" + retry | "no options found for this route" |
| Row total | placeholder | "price unavailable" row | excluded from ranking |
| Book CTA | — | labeled plain-link fallback | never dead |

## 7. Out of scope / handoffs

- **Normalization / affiliate link build →** T04.
- **Prediction / when-to-buy →** T06 (`insights.html`).
- **Live deals page →** `deals.html` (T04 surface).
- **Halal Score computation →** T08.

## 8. Self-review
```bash
FILE="docs/functional/T05-Live-Compare-Functional-v1.0.md"
grep -cE "AC-[0-9]+ " "$FILE"        # expect 12
grep -cE "FR-T05-[0-9]{2}" "$FILE"
grep -qi "show-all\|show all" "$FILE" && echo "ok: show-all"
grep -qi "never by commission" "$FILE" && echo "ok: sort rule"
```
