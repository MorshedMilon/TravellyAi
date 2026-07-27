# T20 · Trust Center (Settings & Plans) — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | T20 |
| Pages | `settings.html`, `trust-center.html`, `trust/affiliates.html`, `trust/ai-policy.html`, `trust/privacy.html` |
| Companion Tech Spec | `T20-Trust-Center-Tech-Spec-v1.0.md` |
| Companion Functional | `T20-Trust-Center-Functional-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Layer | Layer 7 · Platform & Growth |
| Locked sources | CLAUDE.md · POSITIONING v1.0 · DECISIONS D-009 (theme) · T00/T01/T04/T08/HalalCore · API-SPEC §7 · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md |

> *Canonical positioning (quote verbatim, POSITIONING v1.0):*
> **TravellyAI is an AI travel-intelligence platform that helps anyone plan, price, predict, and book better trips from one intelligent workspace. Users set their preferences, describe a dream journey in plain language, and TravellyAI compares live travel data across providers in real time — surfacing true total cost, price trends, and when to book, all grounded in real market data. For travelers who want it, an optional Halal Mode adds halal-aware scoring, prayer-friendly scheduling, and a dedicated Hajj & Umrah suite — off by default, and never required to get full value from the platform.**

> T20 owns **account, subscription, and data/privacy controls** on top of T00, plus the public **Trust Center** that explains how ranking, affiliates, AI, and data actually work. Transparency is a product, not a footnote.

---

## 1. Overview & Purpose

T20 is two related things: the private **Settings** (account, preferences entry, plan/subscription, data & privacy controls) built on the T00 session and T01 vector; and the public **Trust Center** — a hub that plainly explains the things the product asks users to trust: how options are ranked and how affiliates work, how AI is used (confidence, provenance, what's never fabricated), and how data and privacy are handled.

T20 doesn't own auth (T00), preferences capture (T01), pricing (T04), or scoring (T08) — it **manages and explains** them in one place.

## 2. Goals & Success Metrics

| Goal | Metric | Target |
|---|---|---|
| Self-serve account | Account/preference/data actions doable without support | high |
| Plan clarity | Plan tiers + feature matrix understandable at a glance | yes (OQ-T20-2) |
| Transparency | Affiliate, AI, and data policies stated plainly | 3 trust pages live |
| Data control | Export + delete account self-serve | yes |
| Trust, not dark patterns | Hidden fees / forced upsell / fake urgency | 0 |

## 3. User Stories & Personas

- **Account holder (Maya):** "Change my email, manage my plan, control my data — in one place."
- **Privacy-minded (Omar):** "Show me exactly what's stored and let me export or delete it."
- **Skeptic (Tom):** "Tell me honestly how you rank options and make money."
- **Curious user:** "How does the AI decide things, and what does it never make up?"

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-T20-01 | `settings.html` MUST manage account basics on the T00 session: email, password change (via T00/Supabase), and **sign-out**; T20 MUST NOT handle raw passwords itself. |
| FR-T20-02 | T20 MUST provide entry points to edit the **T01 preferences/vector** (including the **Halal Mode** toggle) — delegating capture to T01, not re-implementing it. |
| FR-T20-03 | T20 MUST manage **plan/subscription**: show tiers + a clear **feature matrix** (OQ-T20-2); upgrades/downgrades handled via a payment provider server-side — **card/payment data never stored client-side**. |
| FR-T20-04 | T20 MUST provide **data controls**: export the user's data and **delete account** (self-serve), with clear confirmation. |
| FR-T20-05 | Theme preference MUST use the shared **`islamicinfo-theme`** key (D-009). |
| FR-T20-06 | `trust-center.html` MUST be a public hub linking the three trust pages with plain-language summaries. |
| FR-T20-07 | `trust/affiliates.html` MUST explain ranking + affiliates per the house rules: **sorted by true total cost, never commission**; affiliate links labeled; permanent show-all toggle (T04/CLAUDE §6.1). |
| FR-T20-08 | `trust/ai-policy.html` MUST explain AI use: confidence/provenance badging, and **what is never fabricated** (prices, Halal Scores, prayer times, ritual content) — citing T04/T06/T08/HalalCore honesty gates. |
| FR-T20-09 | `trust/privacy.html` MUST explain data handling on T00/Supabase (RLS, what's stored, retention, export/delete) in plain language. |
| FR-T20-10 | T20 MUST contain **no dark patterns**: no hidden fees, no forced upsell, no fake urgency (D-001), no guilt framing. |
| FR-T20-11 | T20 MUST be universal-first: account/plans/trust work fully with Halal Mode off; Halal Mode is just one toggle here. |
| FR-T20-12 | All account/data mutations MUST run under the authenticated T00 session with RLS; destructive actions (delete account) MUST require explicit confirmation. |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN.md)

- **settings.html** — sectioned: Account (email, password→T00, sign-out), Preferences (→T01 incl. Halal Mode toggle), Plan (tier cards + feature matrix + manage billing), Data & Privacy (export, delete account), Appearance (theme).
- **trust-center.html** — hub with three cards (Affiliates & ranking · AI & confidence · Privacy & data), each a plain summary → its page.
- **Trust pages** — calm, plain language; mono for any figures; trust badges (gold = featured/premium, teal = verified) per SKILL §11. Destructive actions use clear confirm dialogs. No shimmer; reduced-motion; AA contrast.

## 6. Data Model & API Integration (ref API-SPEC §7)

- **Account/session:** T00 (Supabase Auth) — T20 calls T00's API; never raw passwords.
- **Preferences:** T01 `values.js`.
- **Plans/billing:** plan tier on `profiles` (or `subscriptions` table, RLS); billing via a payment provider **server-side/proxy** — no card data client-side (prohibited).
- **Data export/delete:** server-side routine over the user's RLS-scoped rows; delete requires explicit confirm.
- **Theme:** `islamicinfo-theme` (D-009).

## 7. AI Behavior & Prompts

T20 has no generative AI surface; it **documents** the platform's AI honesty gates (no fabricated prices/scores/times/ritual content) on `trust/ai-policy.html`. The descriptions must match the actual gates in T04/T06/T08/Halal Core.

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| Delete account | Explicit confirm + what-will-be-removed; reversible window if feasible. |
| Downgrade with active feature | Explain what changes; no silent data loss. |
| Payment failure | Clear message; plan unchanged; retry path. |
| Unverified email | Some actions may require verification (T00). |
| Export large data | Async job + notify when ready. |

## 9. Dependencies & Cross-Module Links

- **Depends on:** T00 (account/session), T01 (preferences/Halal Mode). Documents T04/T06/T08/HalalCore policies.
- **Consumed by:** the user; nav/footer link here; T00 sign-out lives in the profile menu + here.
- **Boundary:** T20 manages + explains; it never owns auth, capture, pricing, or scoring logic.

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0:** 11 sections; FRs testable; canonical paragraph; no-dark-patterns rule; trust pages enumerated; open questions mirrored.
- **L1:** settings sections functional on T00/T01; plan tiers + feature matrix; export + delete (RLS, confirmed); 3 trust pages live + accurate to the real honesty gates; theme key D-009; no payment data client-side; design + a11y gates.

## 11. Open Questions & Decisions Log

| ID | Question | Status |
|---|---|---|
| OQ-T20-2 | **Plan pricing + feature matrix** (tiers, what's free vs paid). | Open — product call. |
| OQ-T20-3 | Payment provider + billing model (subscription vs usage). | Open. |
| OQ-T20-4 | Data-deletion policy (hard delete vs grace window). | Open — propose grace window. |
| OQ-T20-5 | Which actions require email verification. | Open — align with T00. |

> Locked inheritances: **D-009** (theme key), no dark patterns / no fake urgency (D-001), payment data never client-side, universal-first.

---

### Self-review
```bash
FILE="docs/prd/T20-Trust-Center-PRD-v1.0.md"
grep -qi "plan, price, predict, and book" "$FILE" && echo "ok: canonical para"
grep -qi "never by commission\|never commission\|true total cost" "$FILE" && echo "ok: affiliate transparency"
grep -qi "never fabricated\|never be fabricated\|what is never fabricated" "$FILE" && echo "ok: AI honesty page"
grep -qi "islamicinfo-theme" "$FILE" && echo "ok: theme key"
grep -cE "FR-T20-[0-9]{2}" "$FILE"  # expect 12
```
