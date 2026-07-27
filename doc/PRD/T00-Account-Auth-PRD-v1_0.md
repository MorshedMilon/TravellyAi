# T00 · Account & Auth — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | T00 |
| Companion Tech Spec | `T00-Account-Auth-Tech-Spec-v1.0.md` |
| Companion Functional | `T00-Account-Auth-Functional-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP ⭐ |
| Date | 2026-06-18 |
| Layer | Layer 0 · Platform Foundation |
| Locked sources | CLAUDE.md · API-SPEC.md §7 · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md · DECISIONS.md (D-002, D-009) · App Shell Spec |

> Auth is the literal first build. Every other module assumes a `user_id`; nothing personalizes, plans, or prices before a session exists. This PRD owns **identity only** — account-level settings/plans live in T20 Trust Center.

---

## 1. Overview & Purpose

T00 owns **identity** for TravellyAI. It issues the authenticated `user_id` that every downstream module reads, manages the session lifecycle, and gates all personalized surfaces behind a real login. It is implemented on **Supabase Auth** (email/password + Google OAuth), consistent with the IslamicInfo family's shared session convention (D-002).

T00 deliberately does **not** own: the values vector (T01), plan/subscription management or privacy controls (T20), or any profile content beyond the row that anchors a user. It creates the empty `profiles` row on signup and hands off.

## 2. Goals & Success Metrics

| Goal | Metric | Target (v1.0) |
|---|---|---|
| Frictionless signup | Time from landing → authenticated session | < 30 s (email) |
| Reliable session | Session restored on revisit without re-login | ≥ 99% of returning sessions |
| Account safety | Password reset completes without support contact | ≥ 95% self-serve |
| Verified identity | Email-verified accounts before first saved trip | 100% (verification gate) |
| Zero key leakage | Service-role key never reaches the client | 0 occurrences (CI guard) |

## 3. User Stories & Personas

- **New traveler (Amina):** "I want to sign up with my email or Google and start planning in under a minute, without a long form."
- **Returning user (Yusuf):** "When I come back, I want to already be logged in and land on my trips, not a login wall."
- **Forgetful user (Sara):** "I forgot my password — I want to reset it myself by email and get back in."
- **Privacy-minded user (Omar):** "I want to know exactly what an account stores before I create one, and to sign out cleanly on a shared device."
- **System (every other module):** "I need a guaranteed `user_id` and an authenticated context before I do anything."

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-T00-01 | The system MUST support email/password sign-up, creating a Supabase `auth.users` record and a 1:1 empty `profiles` row in the same flow. |
| FR-T00-02 | The system MUST support Google OAuth sign-in/sign-up, creating the `profiles` row on first login if absent. |
| FR-T00-03 | The system MUST send an email-verification link on email sign-up and gate the first **saved trip** (T03 write) on a verified email. |
| FR-T00-04 | The system MUST support self-serve password reset via emailed link, with the new password set on a dedicated reset screen. |
| FR-T00-05 | The system MUST persist and silently restore an existing session on revisit; no re-login while the session is valid. |
| FR-T00-06 | The system MUST expose an authenticated context (`user_id`, `email`, `email_verified`, session) consumable by every module via one shared auth module. |
| FR-T00-07 | The system MUST gate all personalized routes (onboarding, workspace, trips, near-me, settings) behind an active session, redirecting unauthenticated users to sign-in with a return-to path. |
| FR-T00-08 | The system MUST provide an explicit, single-action sign-out that clears the session locally and server-side. |
| FR-T00-09 | The system MUST surface clear, non-leaking error states for: wrong password, unknown email, unverified email, expired/invalid reset link, OAuth cancel/failure, and network failure. |
| FR-T00-10 | The system MUST use only the Supabase **anon** key in-browser; the service-role key MUST NOT appear in any client bundle (CI-guarded). |
| FR-T00-11 | The system MUST share the family session/theme convention per D-002 (`islamicinfo-theme` key; shared session), never a per-site key (D-009). |
| FR-T00-12 | The auth screens MUST conform to TRAVELLYAI_DESIGN.md (three fonts, teal/gold tokens, glass tiers, no shimmer) and the App Shell Spec chrome rules. |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN.md)

**Surfaces (4):** `sign-in`, `sign-up`, `forgot-password`, `reset-password`. All centered single-column auth cards on `--bg`, `glass-deep` card, `--r-xl`, teal-ink shadow.

- **Wordmark** `Travelly<em>Ai</em>` (Ai gold italic, serif) at card top.
- **Headline** serif, one gold-italic emphasis word ("Start *free*", "Welcome *back*").
- **Inputs:** Inter, hairline `0.5px` border, focus = teal-700 ring; password field has show/hide toggle.
- **Primary CTA:** `btn-primary` teal gradient, verb-first ("Create account", "Sign in"), trailing 13px arrow.
- **Google button:** `btn-outline`, official Google mark, never restyled into teal.
- **Helper links:** ghost links — "Forgot password?", switch sign-in↔sign-up.
- **Numerics:** none on these screens; n/a for mono rule.
- **No devotional copy** on auth screens (SKILL §5.6) — auth is general, not a Hajj surface.
- **Verification banner:** post-signup, a `glass-light` strip: "Check your inbox to verify — required before saving trips." Non-blocking for browsing.
- **Loading/disabled states** on every submit; honor `prefers-reduced-motion`.

See the Functional Doc for the full state-by-state walkthrough.

## 6. Data Model & API Integration (ref API-SPEC.md §7)

- **Auth provider:** Supabase Auth — email/password + Google OAuth (API-SPEC §7).
- **Tables touched by T00:**
  - `auth.users` — managed by Supabase (T00 does not write directly).
  - `profiles` (id uuid pk → auth.users, display_name, home_airport, …) — T00 creates the **row only** (empty); T01 fills it.
- **Keys:** anon key client-side (RLS-protected); service-role only in the serverless proxy, never client.
- **RLS:** every user table enforces `auth.uid() = user_id` (API-SPEC §7). T00 verifies the `profiles` self-select policy exists before declaring done.
- **Session convention:** shared family session per D-002; theme key `islamicinfo-theme` per D-009.

## 7. AI Behavior & Prompts

**None.** T00 has no AI surface. No Claude calls, no generated content, no badges. (Listed explicitly so the DoD AI-integration gate is consciously marked N/A, not skipped.)

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| Email already registered | "An account already exists for this email — sign in instead" + link; never confirm/deny existence beyond this on reset flow. |
| Unverified email tries to save a trip | Allow browsing/planning; block the save with a verify-first prompt + resend link. |
| Expired/invalid reset link | Friendly error + "request a new link"; do not reveal whether the email exists. |
| OAuth cancelled / popup blocked | Return to sign-in, neutral message, no error spew. |
| Session expired mid-use | On next protected action, redirect to sign-in with return-to; preserve unsaved in-memory state where feasible. |
| Network failure | Inline retry; never lose entered email; submit button returns to enabled state. |
| Shared/public device | Sign-out clears local + server session; no "remember me" by default. |

## 9. Dependencies & Cross-Module Links

- **Depends on:** nothing (root module).
- **Consumed by:** **every module** — T01, T02, T03, T04, T05, T08, T09, T15, T20, T25, and all future modules read the `user_id`/session from T00's shared auth module.
- **Hands off to:** T01 (fills the `profiles` row + values vector), T20 (account settings, plans, privacy, sign-out entry point in UI).
- **Shared module:** one `/assets/js/auth.js` exporting the session API; no module reimplements auth (DoD reuse rule).

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0 (this doc):** 11 sections present; FRs testable + numbered; forbidden-pattern grep clean; open questions mirrored to §11 / DECISIONS.md.
- **L1 (built):** all 4 surfaces pass universal page gates (responsive, both themes, no console errors, AA contrast, ≥40px targets); design-system compliant; **service-role key absent from client bundle** (hard gate); RLS self-select policy verified; sign-up → verify → sign-in → session-restore → reset → sign-out loop passes manual QA.
- **AI gate:** N/A (declared, §7).
- **Data gate:** `profiles` row created on signup; RLS enforced.

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

| ID | Question | Proposed | Status |
|---|---|---|---|
| OQ-T00-1 | Add Apple OAuth at v1.0 or defer to v1.x? | Defer — email + Google covers MVP. | Open → log as D-012 |
| OQ-T00-2 | "Remember me" / session length default? | 7-day rolling, no persistent "remember me" on shared-device grounds. | Open → D-013 |
| OQ-T00-3 | Magic-link (passwordless) as an option alongside password? | Defer to v1.x; keep MVP to password + Google. | Open |
| OQ-T00-4 | Where does the **sign-out** control live in the shell — profile menu (App Shell) only, or also T20? | Profile menu primary; T20 secondary. Confirm against App Shell Spec. | Open |

> Locked inheritances: **D-002** (shared family session/theme), **D-009** (`islamicinfo-theme` key, never per-site). These are not re-opened here.

---

### Self-review
```bash
FILE="docs/prd/T00-Account-Auth-PRD-v1.0.md"
for h in "Overview & Purpose" "Goals & Success Metrics" "User Stories" "Functional Requirements" \
         "UX & UI" "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do
  grep -qi "$h" "$FILE" && echo "ok: $h" || echo "MISSING: $h"
done
grep -niE "shimmer|fatwa|lorem|TODO|service[_-]?role.*client|api[_-]?key" "$FILE"   # should be clean
grep -cE "FR-T00-[0-9]{2}" "$FILE"                                                   # expect 12
```
