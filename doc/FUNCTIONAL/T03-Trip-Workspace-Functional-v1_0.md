# T03 · Trip Workspace — Functional Specification v1.0

| Field | Value |
|---|---|
| Module ID | T03 |
| Page | `workspace.html` |
| Companion PRD | `T03-Trip-Workspace-PRD-v1.0.md` |
| Companion Tech Spec | `T03-Trip-Workspace-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Doc type | **Functional** — behaviour layer |

> Behaviour of the 3-pane operating surface, the live-sync edit loop, and acceptance criteria.

---

## 1. Scope & surfaces

`workspace.html` — three panes (Chat │ Timeline │ Map + Budget), a trip switcher, and overlays from other modules. This is where a planned trip is viewed and edited.

## 2. Pane behaviour

- **Chat (left)** — natural-language edits ("move the temple earlier," "swap lunch for halal & cheaper"). User bubbles right (teal), AI left (white/glass). Applies structural changes; prices/halal come from T04/T08.
- **Timeline (center)** — day-by-day stops with mono time, serif name, type-colored node (food terracotta, hotel gold, else teal), mono cost (T04 estimate marked). Add/remove/swap/reorder inline.
- **Map + Budget (right)** — itinerary pins (teardrop, type-colored) with **OSM attribution always visible**; live running **total** (mono) + segmented budget bar + 2-col legend.

## 3. Live-sync behaviour (the core)

- Editing one stop updates **only that card** and the **total** — no full reload, no lost scroll.
- The total always reflects the current itinerary (T04). A missing price shows "price unavailable" and marks the total partial.
- Overlays (prayer strip across the day, Halal Score chips on stops) appear **only when Halal Mode is on**.

## 4. Multi-trip & persistence behaviour

- Trip switcher lists the user's trips; switching loads that trip in isolation.
- Edits autosave; if a save fails, the edit is retried and local state is preserved (never silently dropped).
- First persisted trip prompts email verification (T00) if needed; planning continues unsaved meanwhile.
- A trip can be shared via a read-only link (token) that never exposes the owner's account.

## 5. End-to-end flows

**Flow A — Edit a stop**
Open trip → chat "swap day 2 lunch for halal & cheaper" → that lunch card updates, total drops, map pin updates → autosaved.

**Flow B — Multi-trip**
Switch from Tokyo to Lisbon trip → Lisbon loads isolated → edits don't affect Tokyo.

**Flow C — Halal Mode on**
Toggle Halal Mode → prayer strip appears across the day, Halal Score chips appear on stops → toggle off → overlays vanish, plan intact.

**Flow D — Save while unverified**
First save → verify-email prompt → meanwhile plan stays editable in-session.

## 6. State & transition model

| State | Trigger | Next |
|---|---|---|
| `loading` | open trip | `ready` |
| `ready` | edit (chat/inline) | `patching` → re-render affected card + total |
| `patching` | save ok | `ready` (autosaved) |
| `patching` | save fail | `ready` + retry banner (local kept) |
| `ready` | switch trip | `loading` (other trip) |
| `ready` | Halal Mode toggle | show/hide overlays |

## 7. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | 3 panes render and stay in sync on edit (no reload). | FR-T03-01 |
| AC-2 | Live total reflects the itinerary via T04. | FR-T03-02 |
| AC-3 | Editing a stop updates only that card + total. | FR-T03-03 |
| AC-4 | Multiple trips are managed and isolated. | FR-T03-04 |
| AC-5 | Trips persist to `trips` under RLS; autosave works. | FR-T03-05 |
| AC-6 | First persisted trip honors the verification gate. | FR-T03-06 |
| AC-7 | Compare/trend/Halal-score/prayer/budget render from their modules, not reimplemented. | FR-T03-07 |
| AC-8 | Budget bar segments by category in mono. | FR-T03-08 |
| AC-9 | Map shows typed pins with OSM attribution always visible. | FR-T03-09 |
| AC-10 | Chat edits go via proxy; no price synthesis. | FR-T03-10 |
| AC-11 | Halal overlays appear only with Halal Mode on; workspace usable with it off. | FR-T03-11 |
| AC-12 | A read-only share link works without exposing the account. | FR-T03-12 |

## 8. Empty / error / loading catalogue

| Context | Loading | Error | Empty |
|---|---|---|---|
| Trip load | pane skeletons | "couldn't load trip" + retry | "Describe a trip" → planner |
| Edit | affected card spinner | retry banner, local kept | — |
| Map | tile load | list fallback | — |
| Budget | placeholder total | partial total + note | "$0 — add stops" |

## 9. Out of scope / handoffs

- **Generate structure →** T02. **Price →** T04. **Compare →** T05. **Predict →** T06. **Halal score →** T08. **Prayer windows →** Halal Core.
- **Account/plans →** T20.

## 10. Self-review
```bash
FILE="docs/functional/T03-Trip-Workspace-Functional-v1.0.md"
grep -cE "AC-[0-9]+ " "$FILE"   # expect 12
grep -cE "FR-T03-[0-9]{2}" "$FILE"
grep -qi "OSM attribution" "$FILE" && echo "ok: OSM"
grep -qi "only that card\|affected card" "$FILE" && echo "ok: live-sync"
```
