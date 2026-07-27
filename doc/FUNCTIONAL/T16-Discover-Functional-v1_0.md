# T16 · Discover — Functional Specification v1.0

| Field | Value |
|---|---|
| Module ID | T16 |
| Page | `discover.html` |
| Companion PRD | `T16-Discover-PRD-v1.0.md` |
| Companion Tech Spec | `T16-Discover-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP (D-012) |
| Date | 2026-06-18 |
| Doc type | **Functional** — behaviour layer |

> Behaviour for the universal destination hub, filters, and the "Plan this" handoff, plus acceptance criteria.

---

## 1. Scope & surfaces

`discover.html` — a filterable grid of destination/collection cards with themed rails and a one-tap "Plan this." Public to browse. Heritage circuits + personalized feed (T24) are **not** here (deferred, D-012).

## 2. Screen behaviour

- **Filter bar** — chips for vibes, budget, family, accessibility, and **halal-friendly** (from T01 vocab); combine freely.
- **Cards** — gradient + silhouette header, destination name, **fit-reasons** ("great street food, walkable, mid-budget"), estimated all-in price (mono, marked "≈"), and **"Plan this."**
- **Themed rails** — Budget trips, City guides, Beach, Family.
- **Plan this** — sends the destination as a brief to the planner (T02); saving the resulting trip uses the T00 session (sign-in prompt if needed).
- **Ordering** — better-fit-first using the T01 vector when available, without hiding other options.

## 3. Behaviour rules

- Universal-first: fully usable with Halal Mode off; halal-friendly is one filter. Halal Score chips appear only with Halal Mode on.
- Honesty: curated destinations + fit-reasons; prices are T04 estimates marked "≈"; no matches → fewer cards, never invented.
- Browse freely without sign-in; sign-in only when saving a planned trip.

## 4. End-to-end flows

**Flow A — Browse → plan**
Open discover → filter foodie + mid-budget → browse cards with fit-reasons + est. price → "Plan this" on Tokyo → planner opens with the brief.

**Flow B — Halal-friendly (Halal Mode off)**
Apply halal-friendly chip → list narrows to halal-friendly destinations → no Halal Score chips (Mode off) → still fully usable.

**Flow C — No matches**
Over-filter → "No matches — try widening filters." No invented cards.

**Flow D — Not signed in**
Browse + "Plan this" → planner works; saving the trip prompts sign-in (T00).

## 5. State & transition model

| State | Trigger | Next |
|---|---|---|
| `browse` | apply/remove filter | re-filter + re-order |
| `browse` | Halal Mode on/off | show/hide Halal Score chips (halal-friendly filter unaffected) |
| card | "Plan this" | → T02 brief (sign-in prompt on save) |
| `browse` | no matches | empty state (widen filters) |

## 6. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | Destination/collection cards browse publicly. | FR-T16-01 |
| AC-2 | Filters use the T01 vocabulary incl. halal-friendly. | FR-T16-02 |
| AC-3 | Each card states a concrete fit-reason. | FR-T16-03 |
| AC-4 | "Plan this" hands the item to the planner. | FR-T16-04 |
| AC-5 | Costs are T04 estimates, marked "≈"; none fabricated. | FR-T16-05 |
| AC-6 | Halal-friendly filter works with Halal Mode off; scores stay gated. | FR-T16-06 |
| AC-7 | Hub fully usable with Halal Mode off. | FR-T16-07 |
| AC-8 | Ordering favours fit via T01 without hiding options. | FR-T16-08 |
| AC-9 | No fabricated destinations/reasons/prices; empty → honest. | FR-T16-09 |
| AC-10 | Heritage circuits + personalized feed are not in MVP. | FR-T16-10 |
| AC-11 | Filters/estimates/halal read from shared modules; none reimplemented. | FR-T16-11 |
| AC-12 | Reachable from Discover nav; Hajj/Umrah reachable contextually from here. | FR-T16-12 |

## 7. Empty / error / loading catalogue

| Context | Loading | Error | Empty |
|---|---|---|---|
| Grid | card skeletons | "couldn't load" + retry | "no matches — widen filters" |
| Estimate | placeholder | "est. soon" (no price) | — |
| Plan this | — | retry | sign-in prompt on save |

## 8. Out of scope / handoffs

- **Planning →** T02. **Pricing →** T04. **Halal scoring →** T08. **Prayer →** Halal Core.
- **Islamic Heritage Circuits + personalized feed (T24) →** v1.x (D-012).

## 9. Self-review
```bash
FILE="docs/functional/T16-Discover-Functional-v1.0.md"
grep -cE "AC-[0-9]+ " "$FILE"   # expect 12
grep -cE "FR-T16-[0-9]{2}" "$FILE"
grep -qi "Plan this" "$FILE" && echo "ok: handoff"
grep -qi "deferred\|not in MVP\|v1.x" "$FILE" && echo "ok: D-012 deferral"
```
