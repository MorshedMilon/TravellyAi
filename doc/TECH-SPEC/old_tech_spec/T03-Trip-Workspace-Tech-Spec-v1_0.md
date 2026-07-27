# T03 · Trip Workspace — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T03 |
| Companion PRD | `T03-Trip-Workspace-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP — full |
| Date | 2026-06-16 |
| Stack | Vanilla JS (single-file `workspace.html`), serverless proxy → Claude (`claude-sonnet-4-6`, Anthropic-direct), Supabase (`trips`, RLS), Leaflet + OSM tiles, shared `itinerary.js` (render) + `hcs.js` (T08) + `map.js` |
| Locked sources | `CLAUDE §4/§5/§7/§8` · `API-SPEC §2.3` (refine) / `§4` (Leaflet+OSM) / `§7` (trips) / `§9` (limits) · `TRAVELLYAI_DESIGN.md §4.3/§10` · `DEFINITION-OF-DONE §3/§5/§6` · `T02 Tech-Spec §6/§7/§8` (shared render + patch + handoff) · `T08 Tech-Spec §7` (HCS) · `T09` (T09.5 warnings) · `DECISIONS (D-006, D-008, D-010)` · `index.html` (`.ws-*` markup) |

> Covers **how** the workspace loads, renders, edits, maps, budgets, saves, lists, and shares a trip. **What/why** in the PRD. References the locked docs; does not restate them. T03 is the receiving end of the T02 handoff and **reuses** T02's render + patch machinery — no forks.

**Provenance tags:** **[mockup]** = shipped `.ws-*` in `index.html` (reuse, never rename); **[live]** = mockup ships a static demo, the build replaces it as noted; **[resolve]** = open question in §14.

---

## 1. Architecture overview

The workspace is a **client-orchestrated editor over a single itinerary JSON**. It resolves a trip (Supabase row or guest draft), renders it through the **shared** pipeline, edits it through the **shared** patch loop (proxy → Claude → ops), keeps a Leaflet map and budget bar in sync with the active day, and auto-saves back to the row.

```
load: ?trip=id ──► resolveTrip() ──► Supabase trips (signed in) | tai:draft-trip (guest)
                          │ itinerary jsonb (API-SPEC §2.2)
        enrichHCS(trip) ──┤  getVenueHCS() from /assets/js/hcs.js  (NEVER synthesize — T08 §7)
                          ▼
        renderWorkspace(trip):
            renderItinerary(trip)  ◄── /assets/js/itinerary.js   (shared with T02 — no fork)
            renderBudget(trip.budget)
            mountMap(trip, activeDay) ◄── /assets/js/map.js (Leaflet+OSM)  [live]
                          │
   chat-edit ─► POST /proxy/refine ─► { ops, budget_delta, explanation }
                          │  (claude-sonnet-4-6, D-008 cached system prefix — reuses T02 §2.3)
        applyPatch(trip, ops) ──► enrichHCS(touched) ──► re-render touched day + budget + map
                          │
        autoSave(trip)  ─► trips.upsert(itinerary jsonb)  (debounced) | guest localStorage
```

- **Single implementations (DoD reuse rule):** `itinerary.js` (`renderItinerary`, `renderStopCard`, `renderBudget`) and `hcs.js` (`getVenueHCS`, `enrichHCS`) are **imported**, not reimplemented. `map.js` is new here and is itself shared downstream with **T25** (Near Me) and **T16**.
- The page **never** holds the Claude key — the proxy does (`CLAUDE §7`, FR-T03-16). Supabase **anon** key only; the service role is server-side.

---

## 2. Workspace load & trip resolution (T03.8)

```js
async function resolveTrip() {
  const id = new URLSearchParams(location.search).get('trip');   // id only — no PII/coords in URL (CLAUDE §8, D-006 doctrine)
  if (user && id) {
    const { data, error } = await sb.from('trips').select('*').eq('id', id).single();  // RLS own_rows
    if (error || !data) return showNotFound();                   // friendly "trip not found / no access"
    return data;
  }
  const draft = localStorage.getItem('tai:draft-trip');          // guest path (from T02 §8)
  return draft ? JSON.parse(draft) : showEmptyState();           // → "start by planning" → planner.html
}
```

- Loaded itinerary is the `API-SPEC §2.2` object; the page **renders from JSON** (FR-T03-03), never from server-rendered HTML.
- **Guest → account merge:** on sign-in, an existing `tai:draft-trip` is upserted into `trips` and the URL is rewritten to `?trip=id` (mirrors the T01 guest→account flow).
- Load shows a **skeleton** timeline + map placeholder — never a dead spinner (PRD §5.3, `DoD §5`).

---

## 3. The 3-pane shell & responsive collapse (T03.1)

Markup is the shipped `.ws-*` set — reused verbatim (`CLAUDE §4/§5`, FR-T03-01).

- **Desktop (≥ 900px):** `.ws-body` CSS grid `0.85fr 1fr 0.78fr`, fixed body height `560px` **[mockup]** — Chat │ Itinerary │ Map+Budget.
- **Mobile (< 900px) [live]:** the same three panes become a **single-visible tab set** (Chat / Itinerary / Map). No new component — a `data-pane` attribute on `.ws-body` plus a `.ws-tabs` switcher toggles `hidden` on `.ws-chat`/`.ws-itin`/`.ws-side`. Tab state is local UI only (not persisted to the trip). This is the one piece the mockup does not ship (FR-T03-02, OQ-T03-5).

```js
function setPane(name) {                       // 'chat' | 'itin' | 'map'
  body.dataset.pane = name;
  ['chat','itin','map'].forEach(p =>
    body.querySelector(`.ws-${p === 'itin' ? 'itin' : p === 'map' ? 'side' : 'chat'}`)
        .toggleAttribute('hidden', p !== name));
}
// the breakpoint decides whether the tab bar is shown; ≥900px ignores setPane (all three visible)
```

---

## 4. Render pipeline (T03.3/T03.4 — shared)

`renderItinerary(trip, mount)` from `itinerary.js` is the **same** function T02 uses; T03 mounts it into `.ws-itin`. It produces:

- **Day tabs** `.ws-days/.ws-day` (active = teal gradient), horizontally scrollable on overflow (`overflow-x` — long-trip edge case).
- **Day head** `.ws-dayhead` (serif day title + gold day cost).
- **Timeline** `.ws-tl` (teal-500→gold-500 spine) with `.ws-stop` nodes **recolored by type** (`.food` terracotta, `.hotel` gold).
- **Stop cards** `.ws-stopcard`: mono `.ws-time`, `.ws-tag`, serif `.ws-stopname`, `.ws-stopmeta` (rating star + AI badge + HCS badge), mono `.ws-cost`.
- **Numerics in JetBrains Mono** everywhere (`time`, `cost`, `duration_min`, distance, `confidence` — FR-T03-05).

**HCS rule (FR-T03-11):** the badge value comes from `getVenueHCS(stop)` against the in-memory city index (`hcs.js`, T08 §7). Any `hcs` the model emitted on an edit is **discarded** in favor of the dataset value; venues not in the dataset render a **neutral chip, never a number**.

Switching `.ws-day` calls `setActiveDay(n)` which re-renders the timeline body **and** repaints the map to that day (FR-T03-10).

---

## 5. Chat-edit loop & patch application (T03.2/T03.5)

The persistent chat panel reuses T02's **refinement** contract (`API-SPEC §2.3`) — no new prompt, no full regen.

```js
async function onEdit(text) {
  appendUserMsg(text);
  const res = await fetch('/proxy/refine', { method:'POST', body: JSON.stringify({
    itinerary: trip, vector: constraintVector, instruction: text })});   // proxy holds the key
  const { ops, budget_delta, explanation } = await parsePatch(res);      // 1 repair retry, as T02 §2.5
  trip = applyPatch(trip, ops);                                          // shared with T02 §7
  applyBudgetDelta(trip.budget, budget_delta);                           // not recomputed unless absent
  rerenderTouched(ops);                                                  // only changed day/stop (G2)
  repaintMap(trip, activeDay);
  appendEditMsg(explanation, budget_delta);                             // .ws-m.ai.edit (gold border) + .delta (mono)
  scheduleAutoSave();
}
```

- `applyPatch(trip, ops)` is the **same** function as T02 §7 (`replace` / `remove` / `add` on a stop target), and it calls `enrichHCS(trip, cityData)` so changed stops are re-scored from sourced data, never synthesized.
- **Surgical re-render (G2, FR-T03-06):** only the touched day/stop re-renders; the rest of the DOM persists.
- The edit message renders with the **gold left border** (`.ws-m.ai.edit`) and the mono **cost delta** (`.delta`) — the AI badge + delta are mandatory on every edit (`DoD §4`, FR-T03-07).
- Prompt caching (D-008): the static refinement system prefix is the cached portion; the variable itinerary + instruction is the only per-call payload.

---

## 6. Budget tracker (T03.6)

`renderBudget(trip.budget)` (from `itinerary.js`, shared) draws the segmented `.ws-bar` with category fills `.f`/`.h`/`.d`/`.a` (flights/hotels/food/activities), the serif total, and the `.ws-budget-status` chip (**on-track** vs **over**). Updated on every edit from the returned `budget_delta` (FR-T03-08) — recomputed from scratch only if the model omits a delta. `.ws-legend` shows the mono per-category values. Costs are **v1.0 estimates** (no live pricing until T04) and labelled as such (`DoD §4`).

---

## 7. Map module — `map.js` (T03.7) **[live]**

The mockup ships a **static SVG** map demo; the live build mounts **Leaflet + OSM** while preserving the `.ws-pin`/`.ws-map-*` visual language (OQ-T03-5 — no new map classes beyond Leaflet's own container).

```js
// /assets/js/map.js — shared with T25 (Near Me) and T16
export function mountMap(el, { center, theme }) { /* Leaflet init, OSM tile layer, attribution */ }
export function paintDay(map, stops) {            /* teardrop pins recolor by type + day-route polyline */ }
```

- **Tiles:** `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png`; **`© OpenStreetMap contributors` attribution is permanent and always visible** (`API-SPEC §4`, FR-T03-09, `DoD §6`).
- **Pins:** `.ws-pin .drop` recolored by type — teal (default) / terracotta (food) / gold (hotel) — matching the timeline color language.
- **Day sync:** `paintDay()` runs on load and on every day-tab switch / edit; the `.ws-map-pill` shows the active day; `.ws-map-controls` are keyboard-usable.
- **Theme tokens:** the tile/overlay styling respects `--map-bg/-water/-park` so the map passes in both themes (`DoD §3`).
- **No Overpass here** — nearby POI search belongs to T25, not the workspace.

---

## 8. Persistence: save / load / list / auto-save (T03.8)

```js
// auto-save (signed in): debounced ~1.5s after the last edit (OQ-T03-3)
const scheduleAutoSave = debounce(async () => {
  setSaveState('saving');
  await sb.from('trips').upsert({ id, user_id: user.id, title: trip.title,
    destination: trip.destination, start_date, end_date, currency: trip.currency,
    itinerary: trip, budget: trip.budget, status: trip.status, updated_at: new Date() });
  setSaveState('saved');                       // visible "saved" indicator
}, 1500);
// guest: localStorage.setItem('tai:draft-trip', JSON.stringify(trip));
```

- **`trips` schema** (`API-SPEC §7`): `itinerary jsonb` (the §2.2 object) · `budget jsonb` · `title` · `destination` · `start_date`/`end_date` · `currency` · `status` · `updated_at`. **RLS `own_rows`** — a user reads/writes only their rows; load-by-id of another user's row returns nothing (PRD §8).
- **Trip list (FR-T03-13):** `sb.from('trips').select('id,title,destination,updated_at').order('updated_at',{ascending:false})` — RLS scopes it to the owner.
- **Lossless round-trip (G1, FR-T03-12):** the rendered state derives entirely from `itinerary` + `budget`; save → reopen restores with no loss.
- **Concurrency:** last-write-wins, single-user MVP — no realtime/CRDT in v1.0 (OQ-T03-4).

---

## 9. Share / export (T03.9) **[resolve — OQ-T03-1]**

Read-only sharing needs a decision (it is **additive to the LOCKED `API-SPEC §7`**):

- **Option A (recommended if approved):** add a `share_token` column to `trips` + a public-read RLS policy `using (share_token = current_setting('request.share_token', true))`; the share link is `workspace.html?trip=id&share=token` and loads a **read-only** render (chat input + edit controls disabled). Requires amending API-SPEC + a DECISIONS entry.
- **Option B (zero-schema MVP fallback):** "**Copy summary**" — serialize the itinerary to a shareable text/markdown block, no public row exposure. Public link deferred to v1.x.

Until OQ-T03-1 is resolved, the build ships **Option B** so nothing blocks. **PDF export is v1.x** either way (FR-T03-14). A share link to a deleted/private trip shows "no longer available."

---

## 10. Prayer-conflict warnings (T09.5 integration)

When the loaded trip's constraint vector has `prayer_scheduling` on, the timeline renders **conflict warnings** inline on affected stops (a stop overlapping a prayer window). The warning data comes from **T09.5** (`scheduler.js`); the workspace only **renders** it — it does not compute prayer times itself (those are the aladhan.com integration in T09). Guidance copy is **opinion-tagged, never fatwa** (`CLAUDE §6.1`, FR-T03-15).

---

## 11. Errors, edge cases & offline

| Case | Handling |
|---|---|
| Trip id not found / not owner | `showNotFound()`; RLS already blocks foreign rows. |
| Guest, no local draft | Empty state → "start by planning" → `planner.html`. |
| Map tiles unavailable | Timeline + budget stay usable; map shows a graceful fallback + retry (no frozen UI). |
| Invalid patch from model | One repair retry (T02 §2.5); else keep last-good itinerary + error toast. |
| Offline | Render cached/loaded trip; **queue edits**; flush auto-save on reconnect. |
| `429/529` from proxy | ≤ 2 retries, exponential backoff, "planner is busy" notice, then friendly fallback. |
| Very long trip | `.ws-days` scrolls horizontally; trip length still bounded by the T02 `max_tokens` cap on edits. |
| Venue not in halal dataset | Neutral HCS chip, no number (FR-T03-11). |

---

## 12. Performance & resilience

- Render is **O(stops)**; HCS lookup is **O(1)** per stop against the in-memory city index (`hcs.js §6`).
- Edits re-render **only the touched day** (G2) — the rest of the DOM is untouched, keeping interaction cheap.
- Proxy timeout 8–10s with backoff; aggregate failure degrades to the error card, never a dead spinner.
- Map mounts once; day switches call `paintDay()` (clear + redraw markers/polyline), not a full re-init.
- **Lighthouse ≥ 90** on `workspace.html` (`DoD §9`) — defer Leaflet init until the map pane is first shown on mobile.

---

## 13. Security & privacy

- **No Claude key in the client** — proxy only (`CLAUDE §7`, FR-T03-16). Supabase **anon** key only; **RLS `own_rows` on `trips`** verified.
- **No PII/coords in URLs** — trip `id` (and, if Option A, an opaque `share` token) only; never lat/lng or personal data (`CLAUDE §8`, D-006 doctrine).
- Brief/instruction sent to the proxy for the **immediate** call only; not logged with identifiers (`API-SPEC §0`).
- No scraping; costs are model **estimates**, not scraped fares (`CLAUDE §8`, `DoD §4`).
- Affiliate links (if surfaced from a stop) are labelled and carry the "all options" toggle doctrine (`CLAUDE §6.1`) — though Compare proper is T05.

---

## 14. Open technical questions (mirror to DECISIONS.md)

- **OQ-T03-1 — Share mechanism [resolve, schema].** Option A (`share_token` + public-read RLS, additive to LOCKED `API-SPEC §7`) vs Option B (copy-summary, zero-schema). Ship B until Milan confirms. → *needs Milan's call.*
- **OQ-T03-2 — Map tiles at scale.** OSM free-tier for MVP; revisit MapTiler/Stadia if volume grows (`API-SPEC §4`). → set revisit trigger.
- **OQ-T03-3 — Auto-save cadence.** Debounced ~1.5s + visible "saved" indicator — confirm the interval.
- **OQ-T03-4 — Concurrent editing.** Last-write-wins for single-user MVP — confirm (no realtime/CRDT in v1.0).
- **OQ-T03-5 — Static SVG → Leaflet [live].** Confirm no new map classes beyond Leaflet's own container; `.ws-pin`/`.ws-map-*` visual language preserved.

---

### Self-review
```bash
FILE="docs/tech-specs/T03-Trip-Workspace-Tech-Spec-v1.0.md"
echo "== key mechanisms =="
for k in "resolveTrip" "setPane" "renderItinerary" "applyPatch" "enrichHCS" \
         "renderBudget" "mountMap" "paintDay" "scheduleAutoSave" "own_rows" "share_token"; do
  grep -qi "$k" "$FILE" && echo "ok: $k" || echo "MISSING: $k"; done
echo "== reuse (must import, not fork) =="
grep -qi "itinerary.js" "$FILE" && echo "ok: shared render"
grep -qi "hcs.js"       "$FILE" && echo "ok: shared HCS"
grep -qi "map.js"       "$FILE" && echo "ok: shared map"
echo "== honesty + attribution + key-safety =="
grep -qiE "never synthesize|discarded in favor|never a number" "$FILE" && echo "ok: HCS no-synthesis"
grep -qi "OpenStreetMap" "$FILE" && echo "ok: OSM attribution"
grep -qiE "no Claude key|proxy only|key in the client" "$FILE" && echo "ok: key server-side"
echo "== forbidden (should be empty) =="; grep -niE "shimmer|fatwa| TODO|lorem" "$FILE"
echo "== contract refs =="; grep -oh "claude-sonnet-4-6\|D-008\|API-SPEC §2.3\|API-SPEC §4\|API-SPEC §7" "$FILE" | sort -u
```
