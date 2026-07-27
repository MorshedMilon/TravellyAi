# T02 · Dream Journey Planner — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T02 |
| Companion PRD | `T02-Dream-Journey-Planner-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Stack | Vanilla JS, serverless Anthropic proxy (prompt caching), T01/Halal Core inputs |
| Locked sources | CLAUDE.md · DECISIONS D-008/D-010 · API-SPEC §2 · T01 · T04 · HalalCore · DEFINITION-OF-DONE.md |

> **How** the planner turns a brief + vector into a parseable skeleton. The **what/why** is in the PRD.

---

## 1. Architecture overview

```
brief (NL) + T01 vector
        │
        ▼
/assets/js/planner.js
  ├─ buildPrompt(brief, vector, halalCtx?) ──► cached scaffold + constraints
  ├─ generate() ──► Anthropic-direct via /proxy (D-008, prompt caching)
  ├─ parseSkeleton(resp) ──► { legs:[{city,nights,candidates[]}], assumptions[] }
  └─ handoff() ──► T03 (render) · T04 (price candidates) · T05 (compare)
        │   (NO prices generated here)
        └─ Halal Core consulted only when halalMode() === true
```
- Production AI is **Anthropic-direct through the serverless proxy** — the API key never reaches the client (D-008). OpenRouter is dev-time only.

## 2. Prompt construction (structure-only)

```js
function buildPrompt(brief, vector, halalCtx){
  return {
    system: STABLE_SCAFFOLD,                 // cached (D-008): rules — structure only, NO prices, assumptions explicit
    user: {
      brief,
      constraints: vector,                    // D-010 enums injected as hard filters
      halal: halalCtx || null                 // present only when Halal Mode on
    }
  };
}
// STABLE_SCAFFOLD forbids: inventing prices, asserting halal status, fabricating ratings as fact.
```

## 3. Generation call (proxy, cached)

```js
export async function generate(brief, vector){
  const halalCtx = halalMode() ? await Halal.planningContext(vector) : null;
  const body = buildPrompt(brief, vector, halalCtx);
  const resp = await fetch('/proxy/anthropic', {            // serverless; key server-side only
    method:'POST', headers:{'Content-Type':'application/json'},
    body: JSON.stringify({ ...body, cache:true })            // native prompt caching (D-008)
  });
  return parseSkeleton(await resp.json());
}
```

## 4. Skeleton schema (parseable, deterministic shape)

```js
// content is generative; SHAPE is fixed so T03/T04 can parse confidently
{
  legs: [ { city:'Tokyo', nights:4, candidates:[ {type:'activity',name:'Senso-ji',meta:{...}} ] } ],
  assumptions: [ 'Assumed mid-budget', 'Assumed Mar travel' ]   // editable, never silent
}
```
- `type ∈ {activity, food, hotel, transfer}`; **no price fields** here — T04 attaches `{amount,currency,provenance:'estimate',...}` later.

## 5. Constraint filtering

- Budget/pace/dietary/accessibility from the T01 vector are passed as hard constraints in the prompt and re-checked on parse (drop candidates that violate hard filters).
- Halal/prayer constraints applied **only when `halalMode()`** — via `Halal.planningContext()` (prayer windows, halal-friendly hints). Off by default.

## 6. Data store & schema

- No own store; the skeleton is handed to T03 which persists the trip (Supabase, RLS). T02 is stateless per generation (idempotent on brief+vector).

## 7. Consumption contract

```js
import { generate } from '/assets/js/planner.js';
const skeleton = await generate(brief, await getVector());
// T03 renders legs+candidates; T04 prices candidates; T05 compares priced options.
```

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md)

Describe input = glass bar + AI orb + serif-italic placeholder; generating state calm (no fake urgency); candidate cards typed by color (food=terracotta, hotel=gold, activity=teal); any cost marked estimate ("≈", mono). Assumptions shown as editable chips. No shimmer; reduced-motion honored.

## 9. Performance & resilience

- Prompt caching (D-008) reuses the stable scaffold → lower latency/cost.
- Proxy/AI failure → retry, brief preserved, no corrupt partial skeleton.
- Parse guards reject malformed output (regenerate) rather than rendering garbage.

## 10. Security & integrity

- **API key server-side only** (proxy); never client (D-008, API-SPEC §0).
- No price synthesis; no asserted halal status; assumptions explicit (honesty).
- Constraint re-check on parse prevents the model silently violating hard filters.

## 11. Open technical questions

- Final skeleton schema (OQ-T02-1); clarifying-question policy (OQ-T02-2); candidates-per-leg (OQ-T02-3); safety filter depth (OQ-T02-4); exact cached-scaffold boundaries.

---

### Self-review
```bash
FILE="docs/tech-specs/T02-Dream-Journey-Planner-Tech-Spec-v1.0.md"
grep -qi "NO prices\|no price\|structure only" "$FILE" && echo "ok: structure-only"
grep -qi "proxy" "$FILE" && grep -qi "key.*server\|server-side only" "$FILE" && echo "ok: key server-side"
grep -qi "cache" "$FILE" && echo "ok: prompt caching"
grep -qi "halalMode" "$FILE" && echo "ok: halal gate"
```
