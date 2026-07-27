# T00 · Account & Auth — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T00 |
| Companion PRD | `T00-Account-Auth-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Stack | Vanilla JS, Supabase Auth (`@supabase/supabase-js` from CDN), serverless proxy for privileged jobs |
| Locked sources | CLAUDE.md · API-SPEC.md §7 · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md · DECISIONS.md (D-002, D-009) |

> Covers **how** identity, session, and gating work. The **what/why** lives in the PRD; behaviour lives in the Functional Doc. References locked docs; does not restate them.

---

## 1. Architecture overview

T00 is a **thin client wrapper over Supabase Auth** plus a route guard. No custom backend auth; Supabase issues and validates the JWT. One shared module is the single source of session truth.

```
Supabase Auth (auth.users, JWT)
        │  anon key (RLS-safe, in-browser)
        ▼
/assets/js/auth.js  ──exports──►  initAuth() · getSession() · onAuthChange()
        │                          signUp() · signIn() · signInGoogle()
        │                          requestReset() · setNewPassword() · signOut()
        ▼
route guard (requireAuth)  ──►  protected pages redirect if no session
        │
        ├─ on first session: ensureProfileRow(user_id)   // creates empty profiles row
        └─ read by: every module (imports auth.js — no reimplementation)
```

- **One module** (`/assets/js/auth.js`) is the only place Supabase Auth is called. T01/T03/T20/etc. import it (DoD reuse rule).
- The **service-role key never ships to the client** — privileged jobs (none required for MVP auth) would run in the serverless proxy only.

## 2. Session model

`getSession()` returns a normalized object consumed everywhere:

```js
// shape returned by auth.js — stable contract for all modules
{
  userId:        "uuid" | null,
  email:         "string" | null,
  emailVerified: boolean,
  session:       SupabaseSession | null,   // raw, for token refresh
  isAuthed:      boolean
}
```

- Session persisted by Supabase in storage; `initAuth()` rehydrates on page load **before** any protected render (prevents login-flash).
- `onAuthChange(cb)` fans out `SIGNED_IN` / `SIGNED_OUT` / `TOKEN_REFRESHED` to update shell chrome (profile menu) and re-guard routes.

## 3. Auth flows (reference shape)

```js
// /assets/js/auth.js  (shape, not full impl)
import { createClient } from 'https://esm.sh/@supabase/supabase-js';
const sb = createClient(SUPABASE_URL, SUPABASE_ANON_KEY);   // anon only — never service-role

export async function signUp(email, password) {
  const { data, error } = await sb.auth.signUp({ email, password });
  if (error) return fail(error);
  await ensureProfileRow(data.user?.id);     // empty profiles row; T01 fills it
  return ok(data);                            // verification email auto-sent by Supabase
}

export async function signInGoogle() {
  return sb.auth.signInWithOAuth({ provider: 'google',
    options: { redirectTo: returnToUrl() } });
}

export async function requestReset(email) {
  return sb.auth.resetPasswordForEmail(email, { redirectTo: RESET_URL });
}

export async function setNewPassword(newPassword) {
  return sb.auth.updateUser({ password: newPassword });   // valid only inside reset session
}

export async function signOut() { return sb.auth.signOut(); }   // clears local + server
```

- `ensureProfileRow()` is idempotent (upsert on `id`) so Google first-login and email signup both converge to exactly one empty `profiles` row.

## 4. Route guard

```js
// requireAuth() runs at the top of every protected page before render
export async function requireAuth() {
  const s = await getSession();
  if (!s.isAuthed) { location.replace(`/sign-in.html?return=${encodeURIComponent(location.pathname)}`); return null; }
  return s;
}
```

- Protected: `onboarding`, `workspace`, `trips`, `near-me`, `settings`. Public: landing, the 4 auth screens, static trust pages.
- **Verification gate** is *action-level*, not page-level: browsing/planning is allowed unverified; the **save-trip** write (T03) checks `emailVerified` and prompts to verify.

## 5. Profile row creation

```sql
-- profiles: 1:1 with auth.users (schema owned by API-SPEC §7; T00 only creates the row)
insert into profiles (id) values (auth.uid())
on conflict (id) do nothing;
```
T00 writes nothing else into `profiles`; T01 populates `display_name`, `home_airport`, values vector, etc.

## 6. Data store & schema

- **`auth.users`** — Supabase-managed; T00 never writes directly.
- **`profiles`** — row anchor only (API-SPEC §7).
- **No T00-owned tables.** Account settings/plans are T20's tables, not T00's.
- **RLS:** self-select/self-write policy on `profiles` (`auth.uid() = id`) must exist before done. A `scripts/check-rls.mjs` asserts the policy is present (CI honesty gate, mirrors T08's validator pattern).

## 7. Consumption contract (every module)

```js
import { getSession, requireAuth, onAuthChange } from '/assets/js/auth.js';
const { userId, email, emailVerified, isAuthed } = await getSession();
// modules NEVER call supabase.auth directly — always through auth.js
```
- T01: reads `userId` to load/save the values vector.
- T03/T05/T08/T25: read `userId` for scoping; gate writes on `emailVerified` where they persist.
- T20: renders account/plan/sign-out using the same session; no second client.

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md)

- 4 auth screens: `glass-deep` card on `--bg`, `--r-xl`, teal-ink shadow, wordmark + serif headline (one gold-italic word).
- `btn-primary` submit (teal gradient + trailing arrow); Google = `btn-outline` with official mark.
- Inputs: `0.5px` hairline, teal-700 focus ring, password show/hide.
- Verification strip: `glass-light`. **No shimmer; no devotional copy; `prefers-reduced-motion` honored.**

## 9. Performance & resilience

- `auth.js` loaded once per page; session rehydrated from storage (no network round-trip on warm load).
- `initAuth()` resolves **before** protected render to avoid auth-flash.
- Network/Supabase failure → inline retry, button re-enabled, entered email preserved; never a blank screen.
- OAuth popup blocked → fall back to same-tab redirect.

## 10. Security & integrity

- **Anon key only in client** (RLS-protected). **Service-role key never bundled** — CI grep guard fails the build if found (mirrors API-SPEC §0 client-safe rule).
- RLS required and verified on `profiles` before done.
- Passwords handled entirely by Supabase Auth; the app never stores or logs raw passwords.
- Reset/verification links are single-use, time-limited (Supabase default); expired link → neutral error, no account-existence disclosure.
- Sign-out clears local + server session (shared-device safety).

## 11. Open technical questions

- Apple OAuth at v1.0 vs v1.x (PRD OQ-T00-1) → decide; log D-012.
- Session length / rolling-refresh default (PRD OQ-T00-2) → set in Supabase Auth config; log D-013.
- Magic-link option (OQ-T00-3) → defer to v1.x.
- Exact `returnTo` allow-list to prevent open-redirect on OAuth callback → restrict to same-origin paths.

---

### Self-review
```bash
FILE="docs/tech-specs/T00-Account-Auth-Tech-Spec-v1.0.md"
grep -niE "shimmer|fatwa|TODO|lorem|service[_-]?role.*client" "$FILE"   # should be clean
grep -qi "anon" "$FILE"        && echo "ok: anon-key rule present"
grep -qi "requireAuth" "$FILE" && echo "ok: route guard present"
grep -qi "ensureProfileRow" "$FILE" && echo "ok: profile-row creation present"
grep -qi "RLS" "$FILE"         && echo "ok: RLS gate present"
```
