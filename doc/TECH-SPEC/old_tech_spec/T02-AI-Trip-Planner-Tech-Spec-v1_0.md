# T02 · AI Trip Planner — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T02 |
| Companion PRD | `T02-AI-Trip-Planner-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP — core |
| Date | 2026-06-16 |
| Stack | Vanilla JS (single-file `planner.html`), serverless proxy → Claude (`claude-sonnet-4-6`, Anthropic-direct), Supabase (`trips`), shared `hcs.js` (T08) + `itinerary.js` render |
| Locked sources | CLAUDE §7 · API-SPEC §2/§7/§9 · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE §5 · T01 Tech-Spec §4 (enums, D-010) · T08 Tech-Spec §7 (HCS) · DECISIONS (D-008, D-010) |

> Covers **how** the planner assembles, calls, parses, enriches, renders, refines, and saves. **What/why** in the PRD. References the locked docs; does not restate them.

---

## 1. Architecture overview
A **client-orchestrated AI pipeline**: the page builds a brief, calls the proxy (which holds the key and calls Claude), parses JSON defensively, **enriches HCS client-side from sourced data**, renders from JSON, and refines via patches.

```
prompt + T01 vector ─► assembleBrief() ─► POST /proxy/plan (Anthropic-direct, cached system prefix)
                                                │  claude-sonnet-4-6 → JSON only (§2.2)
                          parseItinerary() ◄────┘  (strip fences, JSON.parse, 1 repair retry)
                                  │
              enrichHCS(trip) ────┤  getVenueHCS() from /assets/js/hcs.js  (NEVER synthesize — T08 §7)
                                  ▼
              renderItinerary(trip)  via /assets/js/itinerary.js  (shared; T03 reuses)
                                  │
        refine: POST /proxy/refine ─► { ops, budget_delta, explanation } ─► applyPatch(trip, ops)
                                  │
        "Save as trip" ─► trips.upsert(itinerary jsonb) | guest localStorage ─► open workspace.html (T03)
```
- **Single implementations (DoD reuse rule):** `itinerary.js` (render) and `hcs.js` (scoring) are imported by both T02 and T03 — no duplicate logic.
- The page **never** holds the Claude key; the proxy does (FR-T02-13, `CLAUDE §7`).

## 2. Brief assembly (T02.2)
```js
function assembleBrief(prompt, vector) {
  return JSON.stringify({ request: prompt, traveler: serializeForPlanner(vector) });
  // serializeForPlanner() from T01 profile.js → PRD §6.2 shape; enabled constraints are hard rules
}
```
Sent as `messages[0].content` (user). The constraint vector goes **every** call (`CLAUDE §7`). Enums are the D-010 set — validated before send.

## 3. Prompt caching (D-008)
The proxy sends an Anthropic `messages` call where the **static planner system prompt is the cached prefix** and only the brief varies:
```jsonc
{ "model":"claude-sonnet-4-6", "max_tokens":4096,
  "system":[ { "type":"text", "text":"<planner system prompt>", "cache_control":{"type":"ephemeral"} } ],
  "messages":[ { "role":"user", "content":"<assembleBrief output>" } ] }
```
Caching the repeated system prompt is the explicit reason D-008 chose Anthropic-direct — meaningful cost + latency saving on every plan. Provider abstraction (`PROVIDER=anthropic|openrouter`) stays in the proxy; ships `anthropic`.

## 4. Parsing & repair (§2.5)
```js
function parseItinerary(text) {
  const clean = text.replace(/```json|```/g, '').trim();   // strip stray fences
  try { return JSON.parse(clean).trip; }
  catch { return null; }                                    // → trigger one repair retry
}
```
On `null`: re-call once with a "return valid JSON only" nudge appended; on second failure → graceful error card (no dead spinner, FR-T02-11). Never attempt to render partial/streamed JSON — render only on a complete, valid `trip`.

## 5. HCS enrichment — the honesty gate (FR-T02-07, T08 §7)
```js
import { getVenueHCS } from '/assets/js/hcs.js';
function enrichHCS(trip, cityData) {
  for (const day of trip.days) for (const s of day.stops) {
    const hcs = s.lat && s.lng ? getVenueHCS(cityData, { lat:s.lat, lng:s.lng }) : null;
    s.hcs = hcs ?? { band:'unverified', score:null };   // sourced or unverified — NEVER fabricate
  }
  return trip;
}
```
The model **proposes** stops; this function attaches the **sourced** HCS (or `unverified`). Any `hcs` the model emitted is discarded in favor of the dataset value. Proximity match radius per OQ-T02-2 (set with T08).

## 6. Render pipeline (T02.4, shared)
`/assets/js/itinerary.js` exports `renderItinerary(trip, mount)`, `renderStopCard(stop)`, `renderBudget(budget)`. Binds to design tokens: timeline spine, stop cards (mono time/cost), AI badge on `ai` blocks, HCS badge on `hcs`, segmented budget bar. T03 imports the same module for the Workspace timeline (no fork).

## 7. Refinement (T02.5, §2.3)
```js
function applyPatch(trip, ops) {
  for (const op of ops) {
    if (op.op === 'replace') setStop(trip, op.target, op.value);
    if (op.op === 'remove')  removeStop(trip, op.target);
    if (op.op === 'add')     addStop(trip, op.target, op.value);
  }
  return enrichHCS(trip, cityData);   // re-enrich changed stops; never synthesize
}
```
Budget totals update via the returned `budget_delta` (not recomputed from scratch unless absent). Re-render only the touched day/stop where possible.

## 8. Save handoff (T02.9 → T03)
```js
// signed in:
await sb.from('trips').upsert({ id, user_id:userId, title:trip.title, destination:trip.destination,
  start_date, end_date, currency:trip.currency, itinerary:trip, budget:trip.budget, status:'draft' });
// guest: localStorage('tai:draft-trip', JSON.stringify(trip));
location.href = `workspace.html?trip=${id}`;   // id only — no PII/coords in URL (CLAUDE §8, D-006 doctrine)
```
RLS `own_rows` on `trips` (`API-SPEC §7`). Guest drafts merge into `trips` on sign-in (mirrors T01 guest→account).

## 9. Streaming, errors, limits (§2.5, §9)
- Optional `stream:true` (SSE) → show a progress/typing indicator only; render on the complete object (OQ-T02-4).
- `429/529` → max 2 retries, exponential backoff, "planner is busy" notice; then friendly fallback.
- `max_tokens:4096` bounds output → cap trip length (≤ ~14 days MVP, OQ-T02-5); over-cap → ask to split.
- Caching: cache identical `(brief+vector)` plans **briefly**; do **not** cache personalized output long (`API-SPEC §9`).

## 10. Performance & resilience
- One network round-trip to first plan; streaming improves perceived speed (G1).
- Proxy timeout 8–10s, backoff, fallback; aggregate failure degrades to the error card, never a frozen UI.
- Render is O(stops); HCS lookup is O(1) per stop against the in-memory city index (hcs.js §6).

## 11. Security & privacy
- **No Claude key in the client** — proxy only (FR-T02-13, `CLAUDE §7`). Supabase anon key only; RLS on `trips`.
- No PII/coords in URLs (trip `id` only, §8); brief sent to the proxy for the immediate call (`API-SPEC §0`).
- No scraping; costs are model estimates, not scraped fares (`CLAUDE §8`, `DoD §4`).

---

## 12. Open technical questions
- HCS proximity match radius (OQ-T02-2) — set with T08 in DECISIONS.
- Streaming default + render-on-complete (OQ-T02-4) — confirm.
- Trip-length cap vs `max_tokens` (OQ-T02-5) — set the day cap + over-cap message.
- Prayer constraint depth in the brief (OQ-T02-1) — soft v1.0, hard v1.x with T09.6.

---

### Self-review
```bash
FILE="docs/tech-specs/T02-AI-Trip-Planner-Tech-Spec-v1.0.md"
grep -niE "shimmer|fatwa|TODO|lorem|api[_-]?key|service[_-]?role" "$FILE"   # should be clean
grep -qi "never synthesize\|never fabricate" "$FILE" && echo "ok: HCS honesty gate"
grep -qi "cache_control" "$FILE" && echo "ok: prompt caching (D-008)"
grep -qi "own_rows" "$FILE" && echo "ok: RLS"
grep -qi "itinerary.js" "$FILE" && echo "ok: shared render"
```
