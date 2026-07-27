# T08 · Halal Score (Halal Trust Score) — Functional Specification v1.0

| Field | Value |
|---|---|
| Module ID | T08 |
| Renders into | `compare.html`, `near-me.html`, `workspace.html`, planner filtering |
| Companion PRD | `T08-Halal-Score-PRD-v1.0.md` |
| Companion Tech Spec | `T08-Halal-Score-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 |
| Date | 2026-06-18 |
| Doc type | **Functional** — behaviour layer (component, not a page) |

> T08 has no page of its own; it renders the **Halal Trust Score chip + breakdown** into host pages. This doc defines that component's observable behaviour, states, and acceptance criteria.

---

## 1. Scope & surfaces

The Halal Score component appears as: a **chip** on compare rows, near-me cards, and workspace stop cards; and an expandable **"Why this Halal Score" breakdown**. It appears only when Halal Mode is on.

## 2. Component states

| State | When | Renders |
|---|---|---|
| `high` | score ≥ 80, coverage ≥ .60 | teal chip + score (mono) + "High" |
| `moderate` | 55–79 | chip + score + "Moderate" |
| `low` | < 55 | chip + score + "Low" |
| `unverified` | coverage < .60 | **neutral** chip "Not yet verified" (no number, not red) |
| `hidden` | Halal Mode off | nothing |

## 3. Behaviour

- **Chip tap/expand** → breakdown panel: per-signal rows (name · value · contribution points in mono · source link), titled "Why this Halal Score."
- **Sources visible** — every non-unknown signal links its source; this is the transparency contract.
- **Unverified** — explains *why* ("not enough sourced signals"), never implies the venue is bad.
- **Halal Mode off** — component renders nothing; a separate dietary:halal filter may still narrow results without showing a score.
- **No fatwa/madhab language** anywhere in labels or copy.

## 4. End-to-end flows

**Flow A — Compare with Halal Mode on**
User opens `compare.html` → each option row shows a Halal Score chip → taps one → breakdown shows food_cert certified (source), alcohol none (source), prayer nearby → score 86 "High."

**Flow B — Unverified venue**
Near-me card for a new venue → coverage 0.35 → neutral "Not yet verified" chip → tap → "We don't have enough sourced signals yet" → no number shown.

**Flow C — Halal Mode off**
Same compare page with Halal Mode off → no chips at all → universal experience unchanged.

## 5. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | Score is computed only from sourced signals; no synthesized value ever appears. | FR-T08-01 |
| AC-2 | Signals match Halal Core `SIGNAL_DEFS`; T08 doesn't redefine them. | FR-T08-02 |
| AC-3 | Coverage < .60 → unverified, score null. | FR-T08-03 |
| AC-4 | Bands map high≥80 / moderate 55–79 / low<55. | FR-T08-04 |
| AC-5 | Every non-unknown signal shows a source; CI fails a score without coverage. | FR-T08-05 |
| AC-6 | Chip/breakdown appear only with Halal Mode on. | FR-T08-06 |
| AC-7 | Score renders in mono with band word + breakdown + sources. | FR-T08-07 |
| AC-8 | Unverified chip is neutral, visually distinct from low. | FR-T08-08 |
| AC-9 | Hosts read one shared function; none recompute. | FR-T08-09 |
| AC-10 | No fatwa/madhab framing in any label. | FR-T08-10 |
| AC-11 | Halal Core data unavailable → unverified, never guessed. | FR-T08-11 |
| AC-12 | dietary:halal filter works with Halal Mode off; score stays Halal-Mode-only. | FR-T08-12 |

## 6. Empty / error / loading catalogue

| Context | Loading | Error | Empty |
|---|---|---|---|
| Chip | subtle placeholder | unverified chip | unverified |
| Breakdown | spinner | "couldn't load details" | "no sourced signals yet" |
| City data | from Halal Core cache | unverified fallback | unverified |

## 7. Out of scope / handoffs

- **Signal data + datasets →** Halal Core.
- **Price/venue context →** T04.
- **Prayer scheduling →** T09.
- **Weights/threshold final values →** decisions (OQ-T08-1/2).

## 8. Self-review
```bash
FILE="docs/functional/T08-Halal-Score-Functional-v1.0.md"
grep -cE "AC-[0-9]+ " "$FILE"        # expect 12
grep -cE "FR-T08-[0-9]{2}" "$FILE"
grep -qi "unverified" "$FILE" && echo "ok: unverified state"
grep -niE "fatwa|madhab" "$FILE"     # only the forbidding rule should match
```
