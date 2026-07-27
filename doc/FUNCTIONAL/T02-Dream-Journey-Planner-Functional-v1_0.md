# T02 · Dream Journey Planner — Functional Specification v1.0

| Field | Value |
|---|---|
| Module ID | T02 |
| Page | `planner.html` |
| Companion PRD | `T02-Dream-Journey-Planner-PRD-v1.0.md` |
| Companion Tech Spec | `T02-Dream-Journey-Planner-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Doc type | **Functional** — behaviour layer |

> Screen behaviour for describing a trip and generating a structured skeleton, plus acceptance criteria.

---

## 1. Scope & surfaces

`planner.html` — the describe-and-generate surface. Output hands off to `workspace.html` (T03). No pricing happens here (T04 prices later).

## 2. Screen behaviour

- **Describe input** — glass bar with AI orb and a serif-italic placeholder that cycles natural-language examples; quick-prompt chips below.
- **Generate** — calm "Building your itinerary…" state (no fake urgency), then renders the skeleton.
- **Skeleton** — legs with nights, each leg holding candidate cards (typed: activity/food/hotel/transfer). Any cost shown is an **estimate** ("≈", mono) — never a confirmed price.
- **Assumptions** — shown as editable chips ("Assumed mid-budget," "Assumed March") the user can change to regenerate.
- **Constraints reflected** — accessibility/dietary/pace already applied; if Halal Mode is on, halal-friendly/prayer-aware candidates are favoured.
- **Handoff** — "Open in workspace" sends the skeleton to T03.

## 3. Behaviour rules

- Structure only — the planner never asserts a price, a rating-as-fact, or a halal status (those come from T04/T08).
- Vague brief → generate with **explicit, editable assumptions**, at most one clarifying question — never silent guessing.
- Over-constrained → explain the conflict + propose the nearest relaxation; never return empty silently.
- Halal Mode off → no halal filtering; general candidates.

## 4. End-to-end flows

**Flow A — Describe → plan**
Type "10 days Japan, mid-budget, food + culture, step-free" → Generate → skeleton with Tokyo/Kyoto legs, typed candidates, step-free respected, assumptions chips → Open in workspace.

**Flow B — Halal Mode on**
Same brief with Halal Mode on → candidates favour halal-friendly food + prayer-aware timing hints → Open in workspace.

**Flow C — Vague brief**
"Somewhere warm next month, cheap" → generate with assumptions (region, dates, budget) as editable chips + one clarifying question → user adjusts → regenerate.

**Flow D — AI failure**
Proxy error → "Couldn't build that — try again," brief preserved, no half-built skeleton shown.

## 5. State & transition model

| State | Trigger | Next |
|---|---|---|
| `empty` | type brief | `ready` |
| `ready` | Generate | `generating` |
| `generating` | success | `skeleton` |
| `generating` | failure | `error` (brief preserved) |
| `skeleton` | edit assumption / refine | `generating` (regenerate) |
| `skeleton` | Open in workspace | handoff → T03 |

## 6. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | A brief + T01 vector yields a structured skeleton. | FR-T02-01 |
| AC-2 | Output contains structure/candidates only — no price fields. | FR-T02-02 |
| AC-3 | Budget/pace/dietary/accessibility constraints are applied at generation. | FR-T02-03 |
| AC-4 | Any cost shown is a T04 estimate, marked as such — never a confirmed price. | FR-T02-04 |
| AC-5 | Production AI runs Anthropic-direct via proxy with caching; no client key. | FR-T02-05 |
| AC-6 | Skeleton + candidates hand off to T03/T04/T05 in shared shapes. | FR-T02-06 |
| AC-7 | A full plan is produced with Halal Mode off. | FR-T02-07 |
| AC-8 | Vague briefs yield explicit editable assumptions, not silent guesses. | FR-T02-08 |
| AC-9 | Accessibility/safety signals filter candidates where available. | FR-T02-09 |
| AC-10 | User can refine/regenerate/edit without losing prior work. | FR-T02-10 |
| AC-11 | Output shape is parseable/deterministic. | FR-T02-11 |
| AC-12 | AI/proxy failure degrades cleanly with the brief preserved. | FR-T02-12 |

## 7. Empty / error / loading catalogue

| Context | Loading | Error | Empty |
|---|---|---|---|
| Generate | "Building your itinerary…" | "Couldn't build that — try again," brief kept | quick-prompt suggestions |
| Over-constrained | — | conflict explained + relaxation offered | never silent empty |
| Candidate cost | — | estimate marked | "price TBD" until T04 |

## 8. Out of scope / handoffs

- **Pricing the candidates →** T04.
- **Comparing options →** T05.
- **Prediction →** T06.
- **Halal scoring →** T08.
- **Rendering/managing the trip →** T03.

## 9. Self-review
```bash
FILE="docs/functional/T02-Dream-Journey-Planner-Functional-v1.0.md"
grep -cE "AC-[0-9]+ " "$FILE"   # expect 12
grep -cE "FR-T02-[0-9]{2}" "$FILE"
grep -qi "no price\|estimate" "$FILE" && echo "ok: no-price"
grep -qi "assumptions" "$FILE" && echo "ok: explicit assumptions"
```
