# T09 · Prayer & Fasting Scheduler — Functional Specification v1.0

| Field | Value |
|---|---|
| Module ID | T09 |
| Surfaces into | `workspace.html`, planner (T02), settings, near-me/umrah widgets — no own page |
| Companion PRD | `T09-Prayer-Fasting-Scheduler-PRD-v1.0.md` |
| Companion Tech Spec | `T09-Prayer-Fasting-Scheduler-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 |
| Date | 2026-06-18 |
| Doc type | **Functional** — behaviour layer (component, not a page) |

> Behaviour of the optional prayer/fasting timing layer, gated on Halal Mode, plus acceptance criteria.

---

## 1. Scope & surfaces

T09 has no page; it renders the **prayer strip + nudge** into the workspace day, applies **timing constraints** in the planner, surfaces a **fasting band** during Ramadan, and owns the **timing settings** (method + neutral Asr option).

## 2. Component behaviour

- **Prayer strip** (workspace day) — five windows with mono times + "next: Maghrib 18:41" cue.
- **Nudge** — calm, overridable ("Maghrib in 40m — leave this slot free?").
- **Planner constraint** — when generating, soft-flags slots overlapping prayer/Jumu'ah; during Ramadan, soft-flags food stops within the fast. All explained and overridable.
- **Fasting band** — quiet Imsak→Maghrib band on the timeline during Ramadan.
- **Settings** — calculation method select + neutral Asr toggle ("standard / later"), plain-language, **no madhab names**.
- All of the above appear **only when Halal Mode is on**.

## 3. Behaviour rules

- Off by default; entirely inert with Halal Mode off.
- Never a guessed time — if Halal Core timings are unavailable, show "prayer times unavailable" and skip constraints.
- Soft, overridable — informs, never locks.
- Data source (aladhan via Halal Core) evident; not presented as the app's own claim.
- No fatwa/madhab framing.

## 4. End-to-end flows

**Flow A — Prayer-aware day (Halal Mode on)**
Open workspace → prayer strip shows the day's windows → a tour overlaps Maghrib → soft flag "Prayer window — leave free?" → user keeps or overrides.

**Flow B — Ramadan**
Halal Mode on during Ramadan → fasting band shown → planner avoids food stops within the fast (overridable) → iftar timing surfaced at Maghrib.

**Flow C — Friday**
Friday midday → Jumu'ah window protected; planner keeps it free where feasible.

**Flow D — Settings**
User sets calculation method + Asr "later" → Halal Core uses it → times update. No madhab labels shown.

**Flow E — Off**
Halal Mode off → no strip, no constraints, no fasting band, no settings.

## 5. State & transition model

| State | Trigger | Next |
|---|---|---|
| `inert` | Halal Mode off | nothing |
| `active` | Halal Mode on | fetch windows (Halal Core) |
| `active` | timings available | render strip/band; apply soft constraints |
| `active` | timings unavailable | "prayer times unavailable"; skip constraints |
| nudge | within lead time | show overridable reminder |
| settings | change method/Asr | Halal Core recomputes |

## 6. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | Inert with Halal Mode off; active only when on. | FR-T09-01 |
| AC-2 | All windows come from Halal Core; T09 computes no time. | FR-T09-02 |
| AC-3 | Planner soft-avoids prayer/Jumu'ah overlaps (explained). | FR-T09-03 |
| AC-4 | Workspace shows prayer strip + upcoming-prayer nudge. | FR-T09-04 |
| AC-5 | Ramadan fasting window surfaced; food stops soft-avoided. | FR-T09-05 |
| AC-6 | Jumu'ah midday handled as protected when active. | FR-T09-06 |
| AC-7 | Settings expose method + neutral Asr ("standard/later"), no madhab labels. | FR-T09-07 |
| AC-8 | Times render in mono; source evident. | FR-T09-08 |
| AC-9 | Unavailable timings → "unavailable," constraints skipped, never guessed. | FR-T09-09 |
| AC-10 | Constraints are soft and overridable. | FR-T09-10 |
| AC-11 | Reuses the shared prayer widget (also T25/T15). | FR-T09-11 |
| AC-12 | No fatwa/madhab framing anywhere. | FR-T09-12 |

## 7. Empty / error / loading catalogue

| Context | Loading | Error | Empty |
|---|---|---|---|
| Prayer strip | times spinner | "prayer times unavailable" | hidden (Halal Mode off) |
| Constraint | — | skip silently if no data | no flags |
| Settings | — | retry | region default (flagged) |

## 8. Out of scope / handoffs

- **Prayer/fasting/Qibla computation →** Halal Core.
- **Itinerary structure →** T02. **Timeline surface →** T03.
- **Haramain context →** T15. **Near-me prayer nudge →** T25 (reuses this widget).

## 9. Self-review
```bash
FILE="docs/functional/T09-Prayer-Fasting-Scheduler-Functional-v1.0.md"
grep -cE "AC-[0-9]+ " "$FILE"   # expect 12
grep -cE "FR-T09-[0-9]{2}" "$FILE"
grep -qi "only when Halal Mode\|inert" "$FILE" && echo "ok: gated"
grep -qi "no madhab\|standard / later\|standard/later" "$FILE" && echo "ok: neutral Asr"
```
