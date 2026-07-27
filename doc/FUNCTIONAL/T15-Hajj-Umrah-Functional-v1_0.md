# T15 · Hajj & Umrah Suite — Functional Specification v1.0

| Field | Value |
|---|---|
| Module ID | T15 |
| Page | `umrah.html` |
| Companion PRD | `T15-Hajj-Umrah-PRD-v1.0.md` |
| Companion Tech Spec | `T15-Hajj-Umrah-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 |
| Date | 2026-06-18 |
| Doc type | **Functional** — behaviour layer |

> Behaviour of the opt-in Hajj & Umrah suite, the authenticity rules, and acceptance criteria.

---

## 1. Scope & surfaces

`umrah.html` — hero + 14-step journey + Haramain prayer/Qibla widget + "things to know" + package pricing. Reached via Halal Mode, Discover, and the footer Hub.

## 2. Screen behaviour

- **Hero** — night-sky, countdown to Hajj/Umrah (mono), plan/nights pills.
- **Journey timeline** — 14 steps; each node shows `complete` / `current` (gentle gold pulse) / `pending`.
- **Step card** — serif title + Arabic, checklist, and **guidance** always shown as a *scholarly position* with a "consult your scholar" note and source links — never a ruling.
- **Haramain widget** — next prayer countdown (mono) + Qibla degrees (from Halal Core).
- **Package** — honest price (T04, mono) or "price unavailable."
- **Progress** — checking off steps saves (signed-in → synced; guest → local).

## 3. Behaviour rules

- **Authenticity:** all ritual content is curated/sourced; nothing is AI-generated or rephrased at runtime.
- **Tone:** calm, guiding, contextual Arabic/devotional language allowed here (and only here) — never preachy, never fatwa or madhab framing.
- **Opt-in:** welcomes general users who arrive; never forced; clearly an optional suite.
- **Honesty:** missing content/timings/price → honest states, never invented.

## 4. End-to-end flows

**Flow A — Plan an Umrah**
Enter via Discover/Halal Mode → see the 14-step journey → read step guidance with sources + "confirm with your scholar" → view Haramain prayer times → see package price (T04) → save progress.

**Flow B — Track on the ground**
Signed-in pilgrim marks Ihram complete → Tawaf becomes `current` (pulse) → Haramain next-prayer countdown shows.

**Flow C — Guest**
Not signed in → progress saved locally → prompted to sign in to sync.

## 5. State & transition model

| State | Trigger | Next |
|---|---|---|
| `view` | open | render journey + hero |
| step | mark complete | next step → `current`; save progress |
| widget | timings available | show countdown; else hide (never guess) |
| package | price available | show (T04); else "unavailable" |
| guest | sign in | sync local → Supabase |

## 6. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | 14-step journey renders from curated `steps.json`. | FR-T15-01 |
| AC-2 | No ritual content is AI-generated or runtime-edited. | FR-T15-02 |
| AC-3 | Every guidance block has tag:opinion + consult_note + source; du'a have sources. | FR-T15-03 |
| AC-4 | Progress tracked (Supabase signed-in / localStorage guest) with step states. | FR-T15-04 |
| AC-5 | Haramain prayer + Qibla via Halal Core; never a guessed time. | FR-T15-05 |
| AC-6 | Package priced via T04; never fabricated. | FR-T15-06 |
| AC-7 | No fatwa or madhab framing anywhere. | FR-T15-07 |
| AC-8 | Reached via opt-in entry points; no desktop top-nav slot. | FR-T15-08 |
| AC-9 | Contextual Arabic/devotional styling present and appropriate. | FR-T15-09 |
| AC-10 | Prayer/Qibla/pricing read from shared modules; none reimplemented. | FR-T15-10 |
| AC-11 | v0 scope shipped; group/Nusuk/HSR/accessibility clearly deferred. | FR-T15-11 |
| AC-12 | Missing content/timings/price → honest states, never invented. | FR-T15-12 |

## 7. Empty / error / loading catalogue

| Context | Loading | Error | Empty |
|---|---|---|---|
| Journey | step skeletons | "couldn't load" + retry | "more guidance coming" |
| Haramain widget | countdown spinner | hide | hide (never guessed) |
| Package | placeholder | "price unavailable" (T04) | — |
| Progress | — | retry; local kept | fresh journey |

## 8. Out of scope / handoffs

- **Prayer/Qibla math →** Halal Core. **Package pricing →** T04. **Surrounding trip →** T02.
- **Group / Nusuk / HSR / accessibility routing →** v1.x.

## 9. Self-review
```bash
FILE="docs/functional/T15-Hajj-Umrah-Functional-v1.0.md"
grep -cE "AC-[0-9]+ " "$FILE"   # expect 12
grep -cE "FR-T15-[0-9]{2}" "$FILE"
grep -qi "consult your scholar\|tag:opinion\|scholarly position" "$FILE" && echo "ok: authenticity"
grep -niE "fatwa|madhab" "$FILE"   # only forbidding rule
```
