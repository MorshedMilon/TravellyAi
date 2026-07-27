# T01 · Begin Your Journey — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T01 |
| Companion PRD | `T01-Begin-Your-Journey-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP — full |
| Date | 2026-06-16 |
| Stack | Vanilla JS (single-file `onboarding.html`), Supabase (`@supabase/supabase-js` CDN, anon key + RLS), local storage for guest |
| Locked sources | CLAUDE-TravellyAI-v1.0.md · API-SPEC.md (§7, §2) · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md · App-Shell-Spec · DECISIONS.md |

> Covers **how** the onboarding flow runs, stores, and serializes the constraint vector. The **what/why** lives in the PRD. References the locked docs; does not restate them.

---

## 1. Architecture overview
A **client-side stepped state machine** that builds one object — the constraint vector — and persists it. No server compute; Supabase is the only backend (auth + a single `profiles` row).

```
welcome → [auth | guest] → profile → style → values → dietary → a11y → prefs → done
   │                                                                          │
   └──────────────── single in-memory vector object (§2) ────────────────────┘
                                   │ persist (§4)
              signed in ──► Supabase profiles (RLS own_rows)
              guest     ──► localStorage 'tai:onboarding'
                                   │ serialize (§5)
                          handoff → planner.html  (T02 reads it on every Claude call)
```
- **One module** (`/assets/js/profile.js`) exports `loadVector()`, `saveVector()`, `serializeForPlanner()`, `mergeGuestIntoAccount()`. T20 (Settings) imports the same module to edit the vector — single implementation (DoD reuse rule).
- The page is a single `onboarding.html` with the shell pasted in (`App Shell §9`).

## 2. State model
One object, mutated step-by-step, mirrors the PRD §6.2 shape and the `profiles` columns 1:1.
```js
const vector = {
  profile:     { display_name:null, home_airport:null, nationalities:[], languages:[], party_size:1 },
  style:       { budget_tier:null, pace:null, vibes:[] },
  constraints: { halal_strictness:'none', prayer_scheduling:false, modesty:[], dietary:[], accessibility:[] },
  prefs:       { theme:null, currency:null, units:'metric', language:'en' }
};
let step = 0;            // 0..8; each step is independently skippable (FR-T01-02/14)
```
Defaults are **least-restrictive** (`halal_strictness:'none'`, `prayer_scheduling:false`) so the Values step is opt-in, never a gate (PRD G3/G6).

## 3. Guest ↔ account lifecycle
```
guest edits ─► localStorage('tai:onboarding', JSON)         // survives reload, this device
sign-in     ─► mergeGuestIntoAccount(guestVector, userId)
                 read existing profiles row (may be empty)
                 field-merge: last-edit wins per field; arrays union then de-dupe
                 upsert profiles; clear local guest copy
```
- Merge is **field-level**, not row-replace, so a returning user with a partial server profile keeps server values where the guest didn't set them.
- Private-mode storage failure → keep `vector` in memory for the session; show the non-blocking "won't persist" notice (PRD §8).

## 4. Enum sets (the contract — lock in DECISIONS, OQ-T01-3)
Fixed strings T02/T08/T09 parse. Proposed defaults:
```js
const ENUM = {
  budget_tier:      ['budget','mid','premium','luxury'],
  pace:             ['relaxed','balanced','packed'],
  halal_strictness: ['none','flexible','strict','certified_only'],   // feeds T08 weighting
  modesty:          ['family_area','gender_facilities'],             // multi
  dietary:          ['halal','gluten_free','vegetarian','vegan','nut_allergy','shellfish_allergy','dairy_free'],
  accessibility:    ['step_free','elder_pace','wheelchair_routing'],
  vibes:            ['beach','adventure','foodie','family','wellness','culture','nightlife','nature']
};
```
`nationalities` = ISO 3166-1 alpha-2 (OQ-T01-5, feeds T23). `languages` = ISO 639-1. Unknown/empty arrays are valid and simply omitted downstream.

## 5. Serialization for the planner
```js
// /assets/js/profile.js
export function serializeForPlanner(v) {
  // strip empties so the planner brief stays clean; enabled constraints become hard rules (DoD §5)
  return prune({
    profile: v.profile, style: v.style,
    constraints: v.constraints, prefs: v.prefs
  }); // → exact PRD §6.2 object, dropped keys for null/[]
}
```
T02 injects the returned object as JSON inside the user content of the planning call (`API-SPEC §2.1`). T01 never calls Claude itself (PRD §7).

## 6. Auth (Supabase, `API-SPEC §7`)
```js
import { createClient } from 'https://esm.sh/@supabase/supabase-js';
const sb = createClient(SUPABASE_URL, SUPABASE_ANON_KEY);   // anon key is client-safe under RLS
// email/password
await sb.auth.signInWithPassword({ email, password });
// or Google OAuth
await sb.auth.signInWithOAuth({ provider:'google', options:{ redirectTo: location.origin + '/onboarding.html' } });
```
- Session is shared across the IslamicInfo family per the session/theme convention (`API-SPEC §7`); the theme key resolution from **App Shell §11 item 1** governs `prefs.theme` (OQ-T01-1, blocker).
- On `onAuthStateChange(SIGNED_IN)` → run `mergeGuestIntoAccount` (§3).

## 7. Persistence & RLS (`API-SPEC §7`)
```sql
alter table profiles enable row level security;
create policy "own_rows" on profiles
  for all using ( auth.uid() = id ) with check ( auth.uid() = id );
```
```js
await sb.from('profiles').upsert({ id:userId, ...flatten(vector) });   // flatten → column shape (§6.1 PRD)
const { data } = await sb.from('profiles').select('*').eq('id',userId).single();  // load → prefill
```
No service-role key client-side; anon only. Sensitive arrays may be empty — never required (DoD §4/§6).

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md)
- `renderStep(n)` swaps the active step card; progress bar = teal-700→gold-500 segmented (`§10`).
- Inputs/chips/segmented controls/toggles all from the locked system (PRD §5.2): pill chips (`teal-50` hover), `btn-primary` Continue, `btn-ghost` Skip, `--r-xl` card, `--shadow-lg`. Food chips may carry terracotta accent.
- Theme toggle in the Prefs step mirrors the shell toggle and writes live (`App Shell §6`). No shimmer; `prefers-reduced-motion` respected; both themes.

## 9. Validation & integrity
- Client validates enums (§4) before save; unknown values rejected (keeps the T02/T08/T09 contract stable).
- `home_airport` validated against an IATA list (static `/data/airports.json`) with free-text fallback.
- A `scripts/validate-vector.mjs` asserts a serialized vector matches the PRD §6.2 schema (CI gate before the planner consumes it).

## 10. Performance & resilience
- Zero network on the happy path until auth/save; the flow is instant.
- Supabase calls: timeout 8–10s, max 2 retries w/ backoff, friendly fallback to guest mode (`API-SPEC §9`, no dead spinner).
- Offline: edits queue in local storage; upsert on reconnect (PRD §8).

## 11. Security & privacy
- Anon key only; RLS `own_rows` enforced (§7); no secrets in repo/client (`DoD §6`, `CLAUDE §8`).
- **Data minimization:** only offered fields stored; sensitive arrays default empty; nothing beyond the profile persisted (PRD G6, OQ-T01-4).
- No personal data in URLs (OAuth `redirectTo` carries no PII); guest copy is local-only and cleared on account merge.

---

## 12. Open technical questions
- Theme key (`prefs.theme`) — resolve with App Shell §11 item 1 before T01.8 build (OQ-T01-1, blocker). → DECISIONS.
- Final enum lock (§4) before T02/T08/T09 parse it (OQ-T01-3). → DECISIONS.
- Guest local-storage TTL / field cap (OQ-T01-4). → set.
- Conversational onboarding (T01.1) as a v1.x Claude surface (OQ-T01-2). → defer.

---

### Self-review
```bash
FILE="docs/tech-specs/T01-Begin-Your-Journey-Tech-Spec-v1.0.md"
grep -niE "shimmer|fatwa|TODO|lorem|api[_-]?key|service[_-]?role" "$FILE"   # should be clean
grep -qi "constraint vector" "$FILE" && echo "ok: vector"
grep -qi "own_rows" "$FILE" && echo "ok: RLS"
grep -qi "mergeGuestIntoAccount" "$FILE" && echo "ok: guest merge"
```
