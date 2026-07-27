# T00 · Account & Auth — Functional Specification v1.0

| Field | Value |
|---|---|
| Module ID | T00 |
| Companion PRD | `T00-Account-Auth-PRD-v1.0.md` |
| Companion Tech Spec | `T00-Account-Auth-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Doc type | **Functional** (`/docs/functional/`) — behaviour layer |

> **What a Functional Doc is** (template, reused for every module): it describes *observable behaviour* — every screen, every state, every interaction, and the acceptance criteria that prove the FRs. The PRD says **what & why**; the Tech Spec says **how**; this doc says **what the user sees and does, step by step**, and is the QA reference. Sections 1–9 below are the standard shape.

---

## 1. Scope & surfaces

Four surfaces, all unauthenticated entry points:

| Surface | Route | Purpose |
|---|---|---|
| Sign-up | `/sign-up.html` | create account (email or Google) |
| Sign-in | `/sign-in.html` | return to an existing account |
| Forgot password | `/forgot-password.html` | request a reset link |
| Reset password | `/reset-password.html` | set a new password (reached via emailed link) |

Plus one cross-cutting behaviour: the **route guard** and **verification gate** that affect every protected page (not a screen of its own).

## 2. Actors & entry points

| Actor | Enters from |
|---|---|
| New user | Landing "Start free" → sign-up |
| Returning user (no session) | Any protected route → redirected to sign-in with `?return=` |
| Returning user (valid session) | Any route → silently authenticated, never sees auth screens |
| Reset requester | Sign-in "Forgot password?" → forgot-password → email → reset-password |
| Authenticated user | Profile menu (App Shell) → sign-out |

## 3. Screen-by-screen behaviour

### 3.1 Sign-up
- **Fields:** email, password (show/hide), submit `Create account →`. Secondary: `Continue with Google` (outline), and `Already have an account? Sign in`.
- **Default state:** submit enabled; no errors.
- **Submitting:** button → spinner + disabled; inputs locked.
- **Success (email):** create `auth.users` + empty `profiles` row → route to onboarding (T01) **with** a `glass-light` verification strip: "Check your inbox to verify — needed before you save a trip." Browsing is not blocked.
- **Success (Google):** OAuth round-trip → on return, ensure `profiles` row → route to onboarding; Google accounts arrive verified.
- **Branches:** email already registered → inline message + sign-in link; weak/short password → inline rule hint; network fail → inline retry, email preserved.

### 3.2 Sign-in
- **Fields:** email, password (show/hide), `Sign in →`. Secondary: `Continue with Google`, `Forgot password?`, `New here? Create account`.
- **Success:** session established → redirect to `?return=` path if present, else `/trips`.
- **Branches:** wrong password / unknown email → single neutral message ("Email or password is incorrect"), never revealing which; unverified email → allowed in, but save-trip later prompts to verify; OAuth cancel → return quietly to sign-in.

### 3.3 Forgot password
- **Field:** email, `Send reset link →`.
- **Success:** always shows the same confirmation ("If an account exists for that email, a reset link is on its way") — **no account-existence disclosure**.
- **Branches:** network fail → inline retry.

### 3.4 Reset password
- **Reached via** emailed single-use link (creates a short-lived reset session).
- **Fields:** new password (show/hide), confirm, `Update password →`.
- **Success:** password updated → route to sign-in with a success strip.
- **Branches:** expired/invalid link → neutral error + "Request a new link"; mismatched confirm → inline.

### 3.5 Route guard & verification gate (cross-cutting)
- **Guard:** any protected route with no valid session → `location.replace('/sign-in.html?return=<path>')`. No flash of protected content (guard resolves before render).
- **Verification gate:** unverified user may browse and plan; the **save-trip** action (T03 write) is intercepted → modal "Verify your email to save trips" + `Resend link`. Browsing/planning never blocked by verification.
- **Sign-out:** from profile menu → clears local + server session → route to landing.

## 4. End-to-end flows

**Flow A — Email signup → first saved trip**
1. Landing → Start free → sign-up. 2. Enter email+password → Create account. 3. Land in onboarding + verification strip. 4. Complete onboarding (T01). 5. Plan a trip (T02/T03). 6. Tap Save → verification gate → "verify email". 7. Click email link → verified. 8. Save succeeds.

**Flow B — Returning user, expired session**
1. Open `/workspace` bookmark. 2. Guard finds no valid session → redirect to sign-in with `return=/workspace`. 3. Sign in. 4. Land back on `/workspace`.

**Flow C — Password reset**
1. Sign-in → Forgot password. 2. Enter email → Send reset link → neutral confirmation. 3. Open email → reset-password screen. 4. Set new password → Update → sign-in success strip. 5. Sign in.

**Flow D — Google sign-in (first time)**
1. Sign-in → Continue with Google. 2. OAuth consent. 3. Return → ensure `profiles` row (verified) → onboarding.

## 5. State & transition model

| State | Trigger | Next state |
|---|---|---|
| `anon` | open protected route | `redirect→sign-in` |
| `anon` | submit valid signup/signin | `authed-unverified` (email) / `authed-verified` (Google) |
| `authed-unverified` | click verify link | `authed-verified` |
| `authed-unverified` | attempt save-trip | `verify-prompt` (returns to prior state) |
| `authed-*` | sign-out | `anon` |
| `authed-*` | token refresh | `authed-*` (silent) |
| `authed-*` | session expiry | `anon` on next protected action |

## 6. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | Email signup creates `auth.users` + exactly one empty `profiles` row; verification email sent. | FR-T00-01, 03 |
| AC-2 | Google signup/login creates the `profiles` row on first login only; no duplicate on subsequent logins. | FR-T00-02 |
| AC-3 | Saving a trip while unverified is blocked with a verify prompt; browsing/planning is not. | FR-T00-03 |
| AC-4 | Reset link sets a new password; expired link shows neutral error with re-request. | FR-T00-04 |
| AC-5 | Revisiting with a valid session lands authenticated with no re-login and no content flash. | FR-T00-05 |
| AC-6 | Every module reads the same session via `auth.js`; no module calls `supabase.auth` directly. | FR-T00-06 |
| AC-7 | Each protected route redirects unauthenticated users to sign-in and returns them post-login. | FR-T00-07 |
| AC-8 | Sign-out clears local + server session; protected routes immediately re-gate. | FR-T00-08 |
| AC-9 | All listed error states render the specified non-leaking messages. | FR-T00-09 |
| AC-10 | Built client bundle contains the anon key and **no** service-role key (CI grep). | FR-T00-10 |
| AC-11 | Theme/session uses `islamicinfo-theme`; no per-site key present. | FR-T00-11 |
| AC-12 | All 4 screens pass design-system + a11y gates (3 fonts, tokens, no shimmer, AA, ≥40px). | FR-T00-12 |

## 7. Empty / error / loading catalogue

| Context | Loading | Error | Empty/neutral |
|---|---|---|---|
| Submit (any) | button spinner, inputs locked | inline under field, button re-enabled | — |
| OAuth | redirect/popup | "Couldn't sign in with Google — try again" | popup-blocked → same-tab fallback |
| Reset request | spinner | inline retry | neutral confirmation (always) |
| Reset apply | spinner | "Link expired — request a new one" | — |
| Session restore | brief guard resolve (no flash) | fall to sign-in | — |

## 8. Out of scope / handoffs

- **Values vector & profile content →** T01 (T00 creates the empty row only).
- **Plans, subscription, privacy controls, data export/delete →** T20.
- **Sign-out UI placement →** App Shell profile menu (OQ-T00-4).
- **Apple OAuth / magic-link →** deferred (OQ-T00-1/3).

## 9. Self-review
```bash
FILE="docs/functional/T00-Account-Auth-Functional-v1.0.md"
grep -qi "Acceptance criteria" "$FILE" && echo "ok: AC section present"
grep -cE "AC-[0-9]+" "$FILE"                       # expect 12
grep -cE "FR-T00-[0-9]{2}" "$FILE"                 # every AC traces to an FR
grep -niE "shimmer|fatwa|TODO|lorem" "$FILE"       # should be clean
```
