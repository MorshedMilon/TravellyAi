# T01 · Values Engine — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T01 |
| Companion PRD | `T01-Values-Engine-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Stack | Vanilla JS module, Supabase (anon, RLS) |
| Locked sources | CLAUDE.md · DECISIONS D-009/D-010 · API-SPEC §2.1/§7 · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md |

> **How** the values vector is captured, validated, stored, and exposed. The **what/why** is in the PRD; behaviour in the Functional Doc.

---

## 1. Architecture overview

One module, `/assets/js/values.js`, owns the vector. It is the only place the schema is defined and the only writer of preference data to `profiles`.

```
onboarding.html  ──┐
settings.html    ──┤ (edit later)
                   ▼
/assets/js/values.js
  ├─ SCHEMA            // the D-010 enum contract (single source)
  ├─ getVector()       // read from profiles (cached)
  ├─ setVector(patch)  // validate → persist (Supabase, RLS)
  ├─ validate(v)       // against SCHEMA; reject invalid (no coercion)
  └─ halalMode()       // returns vector.halal_mode (default false)
        │
        └─ consumed by: T02 T03 T05 T06 T08 T09 T11 T15 T25 (import; never redefine)
```

## 2. Schema — the D-010 enum contract (verbatim)

```js
export const SCHEMA = {
  // single-select
  budget_tier:      ['budget','mid','premium','luxury'],
  pace:             ['relaxed','balanced','packed'],
  halal_strictness: ['none','flexible','strict','certified_only'],
  // multi-select
  modesty:          ['family_area','gender_facilities'],
  dietary:          ['halal','gluten_free','vegetarian','vegan','nut_allergy','shellfish_allergy','dairy_free'],
  accessibility:    ['step_free','elder_pace','wheelchair_routing'],
  vibes:            ['beach','adventure','foodie','family','wellness','culture','nightlife','nature'],
  nationalities:    'ISO-3166-1-alpha-2',  // e.g. GB, PK
  languages:        'ISO-639-1',           // e.g. en, ur
};
export const DEFAULTS = {
  budget_tier:'mid', pace:'balanced',
  halal_mode:false, halal_strictness:'none', prayer_scheduling:false,
  modesty:[], dietary:[], accessibility:[], vibes:[], nationalities:[], languages:[],
  home_airport:null, prefs:{ theme:null }
};
```

- **Change rule (D-010):** appending to a multi-select list is non-breaking; renaming/removing or changing a single-select set requires a superseding decision.

## 3. Public API (stable contract)

```js
export async function getVector()              // → full vector (DEFAULTS-merged), cached
export async function setVector(patch)         // validate(patch) → upsert profiles → update cache
export function   validate(vector)             // → { ok:true } | { ok:false, errors:[{field,value}] }
export function   halalMode()                  // → boolean (vector.halal_mode ?? false)
export function   getRankingWeights()          // → derived weights object for T02/T05/T08 ranking
```

## 4. Validation (no silent coercion)

```js
export function validate(v){
  const errors=[];
  for (const [k,allowed] of Object.entries(SCHEMA)){
    if (v[k]==null) continue;
    if (Array.isArray(allowed)){
      const vals=[].concat(v[k]);
      vals.forEach(x=>{ if(!allowed.includes(x)) errors.push({field:k,value:x}); });
    } // ISO fields validated against code lists
  }
  return errors.length ? {ok:false,errors} : {ok:true};
}
```
- `validate-vector.mjs` runs the same checks in CI; a build with an out-of-contract value fails (DoD gate).

## 5. Persistence

```js
// profiles is created empty by T00; T01 fills it. RLS: auth.uid() = id
export async function setVector(patch){
  const v = validate(patch); if(!v.ok) return v;
  const { error } = await sb.from('profiles').update(patch).eq('id', (await getSession()).userId);
  if(error) return {ok:false,error};
  cache=null; return {ok:true};
}
```
- Theme written as `prefs.theme` and mirrored to `localStorage['islamicinfo-theme']` (D-009) so the shared shell reads it without a round-trip.

## 6. Halal Mode gating

```js
export function halalMode(){ return !!(cache && cache.halal_mode); }
// faith fields (halal_strictness, modesty, prayer_scheduling) are inert when halal_mode === false.
// Consumers (Halal Core, T08, T09) check halalMode() before activating faith behaviour.
```
Default `halal_mode:false` (D-010 / POSITIONING rule 1). Faith settings persist but do nothing while off.

## 7. Consumption contract

```js
import { getVector, halalMode, getRankingWeights } from '/assets/js/values.js';
const v = await getVector();
// T02 planner brief uses v.budget_tier, v.pace, v.vibes, v.dietary, v.accessibility
// T08/T09/Halal Core gate on halalMode() then read v.halal_strictness / v.modesty
```
No consumer re-declares the schema or reads `profiles` preference columns directly (DoD reuse rule).

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md)

Selection pills `teal-50`/`teal-700`; serif step titles with gold-italic emphasis; Halal Mode card = gold accent + "Optional · off by default" pill, reveals faith fields on enable. No devotional copy on general steps. No shimmer; reduced-motion honored; targets ≥40px.

## 9. Performance & resilience

- Vector cached after first read; invalidated on `setVector`.
- Supabase write failure → inline error, no partial save, entered values preserved.
- Onboarding is resumable; defaults let the user proceed to the planner immediately.

## 10. Security & integrity

- Supabase **anon** key only; RLS `auth.uid() = id` enforced (verified before done). No service-role in client.
- Faith settings never auto-enabled; Halal Mode only by explicit user action (honesty: no inferred religion).
- Validation rejects out-of-contract values (no silent coercion) — protects the T02/T08/T09 parser contract.

## 11. Open technical questions

- Free-text parsing into chips (PRD OQ-T01-6) → v1.x; MVP explicit chips only.
- `getRankingWeights()` exact weight mapping → finalize with T02/T05 ranking build.
- ISO code list source (bundled vs CDN) for `nationalities`/`languages` validation → bundle a minimal list.

---

### Self-review
```bash
FILE="docs/tech-specs/T01-Values-Engine-Tech-Spec-v1.0.md"
grep -qi "SCHEMA" "$FILE" && echo "ok: schema present"
grep -qi "halalMode\|halal_mode" "$FILE" && echo "ok: halal-mode gate"
grep -qi "validate-vector" "$FILE" && echo "ok: CI gate"
grep -qi "islamicinfo-theme" "$FILE" && echo "ok: theme key"
grep -niE "shimmer|service[_-]?role.*client" "$FILE" || echo "clean"
```
