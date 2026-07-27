# T03 · Trip Workspace — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T03 |
| Companion PRD | `T03-Trip-Workspace-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Stack | Vanilla JS, Supabase (trips, RLS), OSM/Leaflet, Anthropic proxy (chat edits) |
| Locked sources | CLAUDE.md · DECISIONS D-008 · API-SPEC §7 · T02/T04/T05/T06/T08/HalalCore · TRAVELLYAI_DESIGN §4.3/§10 · DEFINITION-OF-DONE.md |

> **How** the 3-pane surface orchestrates and renders other modules. T03 owns the trip state + layout; not the pricing/scoring/generation logic. The **what/why** is in the PRD.

---

## 1. Architecture overview

```
trips (Supabase, RLS)
        │ load/autosave
        ▼
/assets/js/workspace.js   (T03 — orchestration + render)
  ├─ state: { tripId, legs[], stops[], displayCcy }
  ├─ chat pane    ──► editTrip(nl) → Anthropic proxy (D-008) → structural patch
  ├─ timeline     ──► render stops (mono time, serif name, typed node, mono cost)
  ├─ map+budget   ──► Leaflet pins (OSM attribution) + T04 totalCost() bar
  └─ overlays     ──► T08 chips · Halal Core prayer strip (gated halalMode())
        │  reads: T02 skeleton · T04 prices · T05 compare · T06 trend · T08 score
        └─ renders other modules; never reimplements them (DoD reuse rule)
```

## 2. Trip state & schema

```sql
-- trips: RLS auth.uid() = user_id
trips ( id uuid pk, user_id uuid, title text, legs jsonb, updated_at timestamptz )
-- legs jsonb mirrors the T02 skeleton, enriched with chosen options + T04 line items
```
```js
state = { tripId, legs:[{ city, nights, stops:[{ id,type,name,time,meta, cost? }] }], displayCcy };
// cost on a stop is a T04 line item { amount,currency,provenance,asOf } — never invented here
```

## 3. Reactive edit loop (only affected card updates)

```js
async function applyPatch(patch){            // from chat or direct edit
  mutateState(patch);                         // change one stop/leg
  rerenderStop(patch.stopId);                 // affected card only
  const total = await totalCost(flatten(state), state.displayCcy);  // T04
  renderBudget(total);                        // total + segmented bar
  scheduleAutosave();                         // debounced → trips
}
```

## 4. Chat-driven edits (proxy, D-008)

```js
async function editTrip(nl){
  const resp = await fetch('/proxy/anthropic', { method:'POST',
    body: JSON.stringify({ system: EDIT_SCAFFOLD /*cached*/, user:{ nl, state }, cache:true }) });
  const patch = parsePatch(await resp.json());   // structural patch only
  await applyPatch(patch);                         // prices via T04, halal via T08 — not invented
}
```
- Key server-side only (proxy). The edit scaffold forbids price/halal fabrication.

## 5. Rendering other modules (render, don't reimplement)

```js
import { totalCost } from '/assets/js/pricing.js';     // T04 budget
import { getVenueHCS } from '/assets/js/hcs.js';        // T08 chips (gated)
import * as Halal from '/assets/js/halal-core.js';      // prayer strip (gated)
// compare results (T05) + trend/verdict (T06) embed their own components
```

## 6. Map & budget (TRAVELLYAI_DESIGN §10)

- Leaflet over OSM tiles; teardrop pins recolored by type (teal / terracotta food / gold hotel); **OSM attribution control always visible** (PRD FR-09).
- Budget bar segments flights(teal-700)/hotels(teal-500)/food(terracotta)/activities(gold-500) with a 2-col mono legend; values from T04.

## 7. Multi-trip & persistence

- Trip switcher loads a `trips` row; autosave debounced on edit (OQ-T03-2, last-write-wins).
- First persisted trip honors the T00 verification gate.
- Share = read-only token (OQ-T03-1) resolving to a sanitized trip view, no account exposure.

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md §4.3)

3-col `0.8fr 1fr 0.7fr`; chat bubbles per §9; timeline spine teal→gold; only the changed card animates (subtle lift, no shimmer); overlays gated on Halal Mode; reduced-motion honored; ≥40px; AA.

## 9. Performance & resilience

- Granular re-render (one card) + debounced autosave keeps edits cheap.
- T04 prices cached; partial totals when a price is missing (never fabricated).
- Map load failure → list fallback; save failure → retry, local state preserved.

## 10. Security & integrity

- Supabase anon + RLS (`auth.uid() = user_id`) verified before done; no service-role in client.
- Chat proxy key server-side only (D-008); edit scaffold forbids price/halal fabrication.
- Share token is read-only + scoped; never leaks owner identity.

## 11. Open technical questions

- Share-token schema (OQ-T03-1); autosave cadence/conflict (OQ-T03-2); mobile 3-pane pattern (OQ-T03-3); patch format from chat edits.

---

### Self-review
```bash
FILE="docs/tech-specs/T03-Trip-Workspace-Tech-Spec-v1.0.md"
grep -qi "0.8fr 1fr 0.7fr\|3-col\|Chat" "$FILE" && echo "ok: 3-pane"
grep -qi "totalCost" "$FILE" && echo "ok: T04 budget"
grep -qi "OSM attribution" "$FILE" && echo "ok: OSM attribution"
grep -qi "RLS" "$FILE" && echo "ok: RLS"
grep -qi "halalMode" "$FILE" && echo "ok: halal gate"
```
