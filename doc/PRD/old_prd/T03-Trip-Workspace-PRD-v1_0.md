# T03 · Trip Workspace — PRD v1.0

| Field | Value |
|---|---|
| Module ID | T03 |
| Companion spec | `T03-Trip-Workspace-Tech-Spec-v1.0.md` |
| Route | `workspace.html` (`IA map §2`) |
| Pillar / Phase / Status | P1 (total-cost) / Phase 1 / 🟢 MVP — **full** |
| Date | 2026-06-16 |
| Locked sources | `CLAUDE §5/§7` · `API-SPEC §2.3` (refine) / `§4` (Leaflet+OSM) / `§7` (trips) · `TRAVELLYAI_DESIGN.md §4.3/§10` · `DEFINITION-OF-DONE.md` · `Master Module List §4` (T03.1–T03.9) · `T02 PRD/Tech-Spec` (handoff + shared render) · `T08 Tech-Spec §7` (HCS) · `index.html` (`.ws-*` markup) · `DECISIONS.md` (D-008, D-010) · IA-Map · App-Shell-Spec |

> **What/why** here; **how** in the companion Tech Spec. T03 is the Notion-grade operating surface where a generated plan (from T02) is read, edited, mapped, budgeted, saved, and shared. It is the second pillar of the v1.0 core, paired with the planner.

**Provenance tags:** **[mockup]** = shipped in `index.html` (reuse classes, never rename); **[live]** = mockup ships a static demo, the build replaces it as noted; **[resolve]** = flagged in §11.

---

## 1. Overview & Purpose

The **Trip Workspace** is the 3-pane surface — **chat │ day-tab timeline │ map + budget** — where a trip lives after the planner creates it. It receives the T02 handoff (an itinerary JSON), renders it as an editable timeline, lets the traveler **refine it conversationally** (the same JSON-patch loop as T02, now persistent), shows the **day route on a map** and the **budget burn**, and **saves, loads, lists, and shares** trips.

It is **🟢 MVP — full**: all nine submodules ship in v1.0. T03 reuses T02's render pipeline and refinement mechanism (single implementation, DoD reuse rule) and shares its map with T25/T16.

**Submodules** (`Master Module List §4`): T03.1 3-pane responsive shell · T03.2 Persistent AI chat panel · T03.3 Day-tab timeline (color-coded) · T03.4 Stop cards · T03.5 Chat-edit loop (patches) · T03.6 Budget tracker · T03.7 Leaflet/OSM map · T03.8 Save/load/list (Supabase, RLS) · T03.9 Share/export.

---

## 2. Goals & Success Metrics

| # | Goal | Metric | Target |
|---|---|---|---|
| G1 | Trips persist losslessly | save → reopen with no data loss | 100% |
| G2 | Surgical edits | chat-edits returning a **patch** (not regen), touched-only re-render | ≥ 95% |
| G3 | Honest map | day route + pins correct, **OSM attribution always visible** | 100% |
| G4 | Accurate budget | bar/total/status match the itinerary; update on edit via delta | 100% |
| G5 | Works everywhere | 3-pane on desktop, **collapses to tabs** on mobile | both pass |
| G6 | HCS honesty | stop HCS **sourced from T08**, never fabricated | 100% |

---

## 3. User Stories & Personas

Personas carry over (Aisha, Marcus, the Khan family, Riya the refiner).

- *As Riya,* I type "make day 3 cheaper and add a sunset spot" in the workspace chat; just day 3 changes, the map and budget update, and I see the cost delta — the rest of my plan is untouched.
- *As Aisha,* I open a saved trip and see prayer-conflict warnings flagged right on the timeline so I can adjust.
- *As Marcus,* I open my trip on my phone and swipe between Chat / Itinerary / Map tabs — the 3-pane folds cleanly.
- *As the Khan-family planner,* I share a read-only link so everyone sees the plan without an account.
- *As any traveler,* my edits auto-save; I can close the tab and reopen the trip exactly as I left it, and find it again in my trip list.

---

## 4. Functional Requirements

Testable, numbered `FR-T03-NN`.

| FR | Requirement (observable outcome) | Sub |
|---|---|---|
| FR-T03-01 | `workspace.html` renders a **3-pane** layout — chat │ day-tab timeline │ map+budget — on desktop (`.ws-body` grid `0.85fr 1fr 0.78fr`) **[mockup]**. | T03.1 |
| FR-T03-02 | Below the 900px breakpoint the panes **collapse to tabs** (Chat / Itinerary / Map), one visible at a time **[live]**. | T03.1 |
| FR-T03-03 | Loads a trip from Supabase `trips` by `?trip=id` (signed in) or the guest local draft, and **renders from the itinerary JSON** (`API-SPEC §2.2`). | T03.8 |
| FR-T03-04 | Day-tab timeline renders stops as cards (mono time, tag, serif name, rating, mono cost), **color-coded by type** (food = terracotta, hotel = gold) `.ws-stop.food/.hotel` **[mockup]**. | T03.3/T03.4 |
| FR-T03-05 | Every `time`, `cost`, `duration_min`, distance, and `confidence` renders in **JetBrains Mono**. | T03.4 |
| FR-T03-06 | The **persistent chat panel** accepts edit commands; each returns a **JSON patch + cost delta** (`API-SPEC §2.3`, reusing T02), applied **surgically** — only the touched day/stop re-renders, the rest persists. | T03.2/T03.5 |
| FR-T03-07 | A chat-edit renders the AI edit message with a **gold left border** (`.ws-m.ai.edit`) and the mono **cost delta** (`.delta`) **[mockup]**. | T03.5 |
| FR-T03-08 | The **budget tracker** shows a segmented bar (flights/hotels/food/activities `.ws-bar .f/.h/.d/.a`), total vs budget, and an **on-track/over** status; updates on edit via the delta **[mockup]**. | T03.6 |
| FR-T03-09 | A **Leaflet/OSM map** shows the active day's stops as **teardrop pins** (recolored by type, `.ws-pin .drop.food/.hotel`) connected by the day route, with **"© OpenStreetMap contributors"** always visible **[live]** (mockup ships a static SVG; build uses Leaflet, `API-SPEC §4`). | T03.7 |
| FR-T03-10 | Switching day tabs (`.ws-day`) updates **both** the timeline body and the map to that day. | T03.3/T03.7 |
| FR-T03-11 | Stop **HCS badge is sourced from T08** (`hcs.js`); the workspace never fabricates a score; unverified venues show no number. | T03.4 / T08 |
| FR-T03-12 | Edits **auto-save** to Supabase `trips` (signed in) / local (guest); save → reopen restores the trip with no loss. | T03.8 |
| FR-T03-13 | User can **list their saved trips** and open any (Supabase, RLS `own_rows`). | T03.8 |
| FR-T03-14 | **Share** produces a **read-only link**; PDF export is v1.x. | T03.9 |
| FR-T03-15 | **Prayer-conflict warnings** (from T09.5) render on the timeline when `prayer_scheduling` is on. | T03.3 / T09 |
| FR-T03-16 | The **Claude key is never client-side** — edits route through the proxy (as T02). | T03.5 |

---

## 5. UX & UI Specification

Binds to `TRAVELLYAI_DESIGN.md §4.3/§10`; renders inside the App Shell (active nav = **My Trips**, `App-Shell §9.3`). All `.ws-*` classes are **[mockup]** — reuse, never rename (`CLAUDE §4/§5`).

### 5.1 Frame & three panes
- **Frame:** `.ws-frame` (`--r-xl`, `--shadow-lg`, hairline) with `.ws-topbar` (serif trip name, mono meta, action buttons incl. share/save `.ws-icon-btn.primary`).
- **Body:** `.ws-body` 3-col `0.85fr 1fr 0.78fr`, `560px` on desktop **[mockup]**; **[live]** collapses to tabbed panes < 900px (FR-T03-02).
- **Pane 1 — Chat** `.ws-chat`: head with tri-stop orb + online dot; messages `.ws-m.user` (teal-700 solid, right) / `.ws-m.ai` (surface, hairline, left); edit messages `.ws-m.ai.edit` (gold left border) with `.delta` mono cost change; quick-edit chips `.ws-chip`; input `.ws-chat-input`.
- **Pane 2 — Itinerary** `.ws-itin`: day tabs `.ws-days/.ws-day` (active = teal gradient); `.ws-dayhead` (serif day title + gold day cost); timeline `.ws-tl` (teal-500→gold-500 spine) with `.ws-stop` nodes recolored by type; `.ws-stopcard` (mono `.ws-time`, `.ws-tag`, serif `.ws-stopname`, `.ws-stopmeta` with star + AI/HCS badge, mono `.ws-cost`).
- **Pane 3 — Map + Budget** `.ws-side`: `.ws-map` with `.ws-pin` teardrops (teal / terracotta food / gold hotel), `.ws-map-pill` (day), `.ws-map-controls`, `.ws-map-attr` (OSM attribution); below it `.ws-budget` (serif total + `.ws-budget-status`, `.ws-bar` segments, `.ws-legend` mono values).

### 5.2 Trust & AI surfaces (hard requirements)
- AI edit badge + cost delta on every chat-edit (`§9`, `DoD §4`).
- **HCS badge sourced from T08** (FR-T03-11); unverified = neutral chip, never a number.
- Costs are estimates in v1.0 (no live pricing until T04); shown plainly (`DoD §4`).
- Map: OSM attribution permanent (`API-SPEC §4`); pins/controls match the mockup visual language even though the engine is Leaflet **[live]**.

### 5.3 States
- Loading a trip: skeleton timeline + map placeholder (no dead spinner).
- Empty/new trip: friendly "start by planning" → planner.
- Map tiles fail: timeline + budget still usable; map shows a graceful fallback.
- Both themes (incl. `--map-bg/-water/-park` tokens), `0.5px` hairlines, no shimmer, `prefers-reduced-motion` (`DoD §3`).

---

## 6. Data Model & API Integration

### 6.1 Persistence (`API-SPEC §7`)
- **`trips`** ( `itinerary jsonb` = the `§2.2` object, `budget jsonb`, `title`, `destination`, `start/end_date`, `currency`, `status`, `updated_at` ), RLS `own_rows`. Loaded by `id`; auto-saved on edit (Tech Spec §7).
- **Guest:** the local draft (`tai:draft-trip` from T02) renders read-write locally; non-blocking prompt to sign in to persist; merges into `trips` on sign-in (mirrors T01).

### 6.2 Map (`API-SPEC §4`)
- **Leaflet + OSM tiles** (`https://{s}.tile.openstreetmap.org/...`), **attribution required**. Shared **`map.js`** component (reused by T25 Near Me, T16) — teardrop pins recolor by type; day-route polyline. No Overpass here (that's T25).

### 6.3 Edits & HCS
- **Chat-edit** = T02's refinement (`API-SPEC §2.3`): proxy → Claude (`claude-sonnet-4-6`, D-008, cached system prefix) → `{ ops, budget_delta, explanation }` → `applyPatch` (shared with T02) → re-enrich HCS → re-render touched day + update budget.
- **HCS** attached client-side from `hcs.js` (T08 §7) — **never fabricated** (FR-T03-11).

---

## 7. AI Behavior & Prompts

T03 introduces **no new prompt** — the chat-edit loop reuses T02's **refinement** system prompt (`API-SPEC §2.3/§2.4`): emit only patch ops + budget delta + a one-line explanation, never a full regen. The persistent context is the saved itinerary; prompt caching (D-008) applies to the shared system prefix. AI edit messages carry the badge + delta (`DoD §4`). Fiqh/ritual notes, if surfaced, are opinion-tagged, **no fatwa**.

---

## 8. Edge Cases & Error States

| Case | Behavior |
|---|---|
| Trip id not found / not owner | Friendly "trip not found / no access"; RLS blocks others' rows. |
| Guest, no local draft | Empty workspace → prompt to plan a trip. |
| Map tiles unavailable | Timeline + budget remain usable; map shows a graceful fallback + retry. |
| Invalid patch from model | One repair retry (as T02 §2.5); then keep the last good itinerary + error toast. |
| Offline | View the cached/loaded trip; queue edits; auto-save on reconnect. |
| Concurrent edits (2 devices) | Last-write-wins (single-user MVP, OQ-T03-4). |
| Share link to deleted/private trip | Read view shows "no longer available." |
| Very long trip | Day tabs scroll horizontally `.ws-days` (overflow-x). |
| Venue not in halal dataset | No numeric HCS — neutral chip (FR-T03-11). |

---

## 9. Dependencies & Cross-Module Links

**Upstream (T03 consumes):** **T02** (the handoff itinerary + shared `itinerary.js` render + `applyPatch` + the refinement loop); T01 (constraint vector for edit context); **T08** (HCS via `hcs.js`); **T09** (prayer-conflict warnings, T09.5); the proxy + Claude (D-008); Supabase `trips`; design `.ws-*` + App Shell.

**Downstream / shared:** the **map** is `map.js`, shared with **T25** (Near Me) and **T16** (circuits) — single implementation; T13 Budget Ledger (v1.x) will deepen the budget pane; T05 Compare may link from a workspace hotel (v1.x).

**Route & nav:** `workspace.html`; active nav **My Trips** (desktop) / **Trips** (mobile); reached via the T02 "Save as trip" handoff (`workspace.html?trip=id`) and the trip list (`IA map §4/§7`, `App-Shell §9.3`).

---

## 10. Definition of Done & Acceptance Criteria

Inherits `DEFINITION-OF-DONE.md`. T03 is **L2-done** (`DoD §10`) when all FRs pass and:

- [ ] **L1 universal** (`DoD §2`): renders on `localhost:3000` zero console errors; both themes (incl. map tokens); responsive ≤480/768/≥1024 with the **mobile tab collapse**; `str_replace` edits; no forbidden patterns; links resolve; no lorem/dead buttons.
- [ ] **AI/Claude** (`DoD §5`): edits are JSON patches with cost delta (not regen); constraint context passed; loading/retry/error on every call; **key server-side only**.
- [ ] **House rules** (`DoD §4`): AI edit badge + delta; **HCS sourced from T08, never fabricated**; no invented venue facts; costs shown as estimates.
- [ ] **Data** (`DoD §6`): Supabase anon key only; **RLS `own_rows` on `trips` verified**; no secrets; **OSM attribution always visible**; guest→account merge works.
- [ ] **Design** (`DoD §3`): `.ws-*` shipped classes reused (not renamed); 3 fonts; mono numerics; teal/gold; `0.5px` hairlines; teal-ink shadows; map pins teal/terracotta/gold; **no shimmer**.
- [ ] **Accessibility** (`DoD §8`): keyboard across panes/tabs; map controls usable; labelled inputs; AA contrast; `prefers-reduced-motion`; touch targets ≥ 40px.
- [ ] **Performance** (`DoD §9`): **Lighthouse ≥ 90** on `workspace.html`.
- [ ] Cross-module: T02 save → opens here intact (G1); edit → map + budget update; HCS verified against dataset; prayer warnings appear when enabled.

---

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

- **OQ-T03-1 — Share mechanism [resolve, schema].** T03.9 read-only links need a `share_token` on `trips` + a public-read RLS policy where `share_token = token`. This is **additive to `API-SPEC §7` (LOCKED)** — confirm and amend API-SPEC + log a DECISIONS entry, **or** defer public share to v1.x and ship "copy summary" for MVP. → *needs Milan's call.*
- **OQ-T03-2 — Map tiles at scale.** OSM free-tier for MVP; if volume grows, move to MapTiler/Stadia (`API-SPEC §4` already notes this). → set revisit trigger.
- **OQ-T03-3 — Auto-save cadence.** Recommend **debounced auto-save** (~1.5s after an edit) + a visible "saved" indicator; confirm.
- **OQ-T03-4 — Concurrent editing.** Last-write-wins acceptable for single-user MVP; confirm (no realtime/CRDT in v1.0).
- **OQ-T03-5 — Static SVG → Leaflet [live].** The mockup ships a static SVG map demo; the live workspace uses Leaflet while **preserving** the `.ws-pin`/`.ws-map-*` visual language. Confirm no new map classes are introduced beyond Leaflet's own container.

---

### Self-review
```bash
FILE="docs/prd/T03-Trip-Workspace-PRD-v1.0.md"
echo "== 11 PRD sections =="
for s in "Overview" "Goals" "User Stories" "Functional Requirements" "UX" \
         "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do
  grep -qi "$s" "$FILE" && echo "ok: $s" || echo "MISSING: $s"; done
echo "== FR count =="; grep -c "FR-T03-" "$FILE"
echo "== forbidden (should be empty) =="; grep -niE "shimmer|fatwa|TODO|lorem|api[_-]?key" "$FILE"
echo "== honesty + attribution + reuse =="
grep -qi "never fabricate" "$FILE" && echo "ok: HCS no-synthesis"
grep -qi "OpenStreetMap" "$FILE" && echo "ok: OSM attribution"
grep -qi "itinerary.js\|applyPatch\|map.js" "$FILE" && echo "ok: shared modules"
```
