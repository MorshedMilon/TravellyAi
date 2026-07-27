# T20 · Settings & Trust Center — PRD v1.0

| Field | Value |
|---|---|
| Module ID | T20 |
| Companion spec | `T20-Settings-Trust-Center-Tech-Spec-v1.0.md` |
| Routes | `settings.html` (account/preferences/plans · auth) · `trust-center.html` + `/trust/` subpages (policy hub · public) (`IA-Map §2/§2.1`) |
| Pillar / Phase / Status | All pillars (trust spine) / Phase 1 / 🟢 MVP — **full** |
| Date | 2026-06-16 |
| Locked sources | `CLAUDE §6.1` (kept trust primitives) / `§8/§8.1` (privacy + geolocation) / `§12` (forbidden) · `TRAVELLYAI_DESIGN.md §13` (nav/theme) / `§10` (cards) · `DEFINITION-OF-DONE.md` · `Master Module List §T20` (T20.1–T20.8) · `IA-Map §2.1/§6/§7/§9/§11` · `T01 PRD/Tech-Spec` (constraint vector + `profile.js`, guest→account merge) · `T05` (affiliate links) · `T08/T09` (badging surfaces) · `DECISIONS (D-001, D-002, D-006)` · `index.html` (`.theme-toggle`, `.price-*`, `ft-` markup) |

> **What/why** here; **how** in the companion Tech Spec. T20 is the **trust spine** of the product — the place where the traveler controls their preferences, account, and money, and where every trust promise the brand makes (honest ranking, AI provenance, data minimization) is written down and enforced.

**Provenance tags:** **[mockup]** = shipped in `index.html` (reuse classes, never rename); **[live]** = mockup ships only the landing-page slice, the page is built from the established component families as noted; **[resolve]** = flagged in §11.

---

## 1. Overview & Purpose

T20 spans **two routes that share one module**:

- **`settings.html`** (auth, for persistence) — the private control surface: theme + units/currency/language, account & constraint editing, and the plans/subscription section.
- **`trust-center.html`** + **`/trust/`** subpages (public) — the policy hub: how ranking & affiliates work, the AI badging/confidence/provenance policy, and privacy & data-minimization controls.

This split is the resolution of `IA-Map §11.5`: **settings = private preferences/account/plans; trust-center = public-facing policy** (OQ-T20-1). T20 is **🟢 MVP — full** on its trust-defining submodules; the two submodules that depend on not-yet-built modules ship **reserved** (T20.7 agent perms → T07) or **basic** (T20.8 notifications).

**Submodules** (`Master Module List §T20`): T20.1 Theme + units/currency/language · T20.2 Account, profile & constraint editing (writes the T01 vector) · T20.3 Affiliate disclosure · T20.4 AI policy · T20.5 Privacy controls · T20.6 Plans & subscription · T20.7 Agent permissions & spend caps (**reserved** — controls T07, not in MVP) · T20.8 Notification preferences (incl. urgency/alert opt-outs).

---

## 2. Goals & Success Metrics

| # | Goal | Metric | Target |
|---|---|---|---|
| G1 | Theme persists everywhere | toggle → persists via `islamicinfo-theme`, applied on first paint, no flash, shared across the family | 100% |
| G2 | Preferences are honored | units/currency/language + constraint edits propagate to planning + display | 100% |
| G3 | Constraint editing is lossless | edits in T20.2 write the same T01 vector the planner consumes | 100% |
| G4 | Trust promises are legible | each `/trust/` page states the real doctrine (ranking, AI, privacy) in plain language | 3/3 live |
| G5 | Honest affiliates | affiliate page documents labeling + the permanent "show all options" toggle (D-002) | 100% |
| G6 | Real privacy control | user can toggle personalization/sharing, opt out of urgency alerts, and delete their account | all present |
| G7 | One upgrade path | every "upgrade" CTA app-wide resolves to `settings.html#plans` (no separate paywall route) | 100% |

---

## 3. User Stories & Personas

Personas carry over (Aisha, Marcus, the Khan family, Riya) plus **the values-driven traveler** (`CLAUDE §9.3`).

- *As the values-driven traveler,* I read the affiliate page and see exactly how ranking works and that I can always show non-affiliate options — so I trust the recommendations.
- *As Aisha,* I tighten my halal strictness and turn on prayer scheduling in settings, and my next plan respects it without re-onboarding.
- *As Marcus,* I switch to dark mode and metric units once, and it sticks across every page and the family apps.
- *As any traveler,* I open the privacy page, turn off personalization, and request account deletion — and it's a real control, not decoration.
- *As a budget-conscious traveler,* I compare Free / Premium / Family in one place and know what each tier gives me before paying.
- *As someone who dislikes pressure,* I opt out of urgency/price-rising alerts (T20.8) even though the product is allowed to use them (D-001).

---

## 4. Functional Requirements

Testable, numbered `FR-T20-NN`.

| FR | Requirement (observable outcome) | Sub |
|---|---|---|
| FR-T20-01 | `settings.html` renders auth sections at anchors `#account`, `#preferences`, `#plans` (`IA-Map §9`); public policy lives on `trust-center.html`, not here. | T20.1/.2/.6 |
| FR-T20-02 | The **theme toggle** (`.theme-toggle #themeToggle` **[mockup]**) switches dark/light, persists to the **`islamicinfo-theme`** localStorage key (never renamed), and is applied on **first paint** with no flash; shared across the family session. | T20.1 |
| FR-T20-03 | **Units** (metric/imperial), **currency**, and **language** pickers in `#preferences` save to the user profile; currency selection drives the display currency used across price surfaces. | T20.1 |
| FR-T20-04 | `#account` lets a signed-in user edit account details **and the T01 constraint vector** (halal strictness, prayer scheduling, dietary, accessibility, budget style) via shared `profile.js`; saved edits propagate to subsequent planning calls. | T20.2 |
| FR-T20-05 | A guest sees a non-blocking **sign-in prompt** for persistence; preferences set as a guest are stored locally and **merge into the account on sign-in** (mirrors T01). | T20.1/.2 |
| FR-T20-06 | `#plans` renders the freemium tiers **Free / Premium / Family** using `.price-grid` / `.price-card(.featured)` / `.price-name` / `.price-tag` / `.price-amt` / `.per` / `.price-feats` **[mockup]**. | T20.6 |
| FR-T20-07 | Every **"upgrade" CTA** across the app resolves to `settings.html#plans` — never a separate paywall route (`IA-Map §7`). | T20.6 |
| FR-T20-08 | `trust-center.html` is a **public** hub that links the three policy subpages. | T20.3/.4/.5 |
| FR-T20-09 | `trust/affiliates.html` explains **how ranking & affiliates work**, states that affiliate links are **labeled**, and documents the permanent **"show all options incl. non-affiliate" toggle** (D-002, `CLAUDE §6.1`). | T20.3 |
| FR-T20-10 | `trust/ai-policy.html` documents the **AI badging + confidence + provenance** doctrine and matches the badge component used across planner/workspace/compare. | T20.4 |
| FR-T20-11 | `trust/privacy.html` documents **data minimization**, **one-shot geolocation** (no `watchPosition`, D-006), **no location/PII in URLs**, and exposes **sharing/personalization toggles**. | T20.5 |
| FR-T20-12 | Privacy controls let the user **toggle personalization/data-sharing** and **request data export + account deletion**. | T20.5 |
| FR-T20-13 | **Notification preferences** include **urgency / price-alert opt-outs** — the honest-urgency counterbalance to D-001. | T20.8 |
| FR-T20-14 | **Agent permissions & spend caps (T20.7)** ship as a **reserved, visibly inert** section labeled "available with the travel agent" — no autonomous agent exists until T07. | T20.7 |
| FR-T20-15 | Policy pages are **public** (no auth); account/preferences/plans persistence is **auth-gated**. | all |
| FR-T20-16 | All T20 pages pass **both themes**, keep the `ft-` footer intact, use the **3 fonts** only, and contain **no shimmer**. | all |

---

## 5. UX & UI Specification

Binds to `TRAVELLYAI_DESIGN.md §10/§13`; renders inside the App Shell. Reuse shipped classes (`CLAUDE §4/§5`); build the unshipped pages from the **established component families** (sections, cards, toggles, badges, `ft-` footer), never new one-off styling.

### 5.1 `settings.html` (auth)
- **Page frame:** standard `.section` blocks with `.section-head`, `.section-label`, `.section-title`, `.section-sub` **[mockup]**; anchored regions `#account` / `#preferences` / `#plans`.
- **Theme + display** `#preferences`: the `.theme-toggle` control **[mockup]** plus units/currency/language selects (component-family form controls, `0.5px` hairlines, mono numerics where shown) **[live]**.
- **Account + constraints** `#account`: profile fields and the **constraint editor** — the same vector UI as T01 onboarding, reused (`profile.js`), grouped (halal strictness, prayer scheduling, dietary, accessibility, budget style) **[live]**.
- **Plans** `#plans`: `.price-grid` of `.price-card` (Premium = `.featured`), `.price-name` / `.price-amt` / `.per` / `.price-feats`, gold/primary CTA buttons **[mockup]**.
- **Notifications + agent** : notification opt-outs (incl. urgency alerts) **[live]**; the **reserved** agent-permissions panel rendered inert with a "coming with the travel agent" note **[live]**.

### 5.2 `trust-center.html` + `/trust/` (public)
- **Hub:** `trust-center.html` — short intro + cards linking `trust/affiliates.html`, `trust/ai-policy.html`, `trust/privacy.html` (T20.3/.4/.5).
- **Affiliates:** plain-language ranking explainer; states labeling + the "show all options" toggle (D-002) **[live]**.
- **AI policy:** the badge anatomy (confidence value + provenance string, e.g. "92% · 2 yrs ANA pricing history"), shown with the **real** badge component **[live]**.
- **Privacy:** data-minimization doctrine, one-shot geolocation (D-006), the sharing/personalization toggles, and export/delete controls **[live]**.

### 5.3 Trust & house-rules surfaces (hard requirements)
- The **AI policy page** must describe badging exactly as the product behaves (`CLAUDE §6.1`) — no aspirational claims.
- Fiqh/ritual references anywhere in T20 copy are **opinion-tagged, never fatwa** (`CLAUDE §12.8`).
- Urgency copy on plans/upsell is **allowed** (D-001) but must reflect real signals; the **opt-out** (FR-T20-13) is the trust counterbalance.

### 5.4 States
- Guest in `#account`/`#preferences`: friendly sign-in prompt; local prefs still apply.
- Save success/failure: inline "saved" / retry — no dead spinner (`DoD §5`).
- Both themes, `0.5px` hairlines, no shimmer, `prefers-reduced-motion`, touch targets ≥ 40px (`DoD §3/§8`).

---

## 6. Data Model & API Integration

### 6.1 Preferences & profile (`API-SPEC §7`, shared with T01)
- Theme is **client-only** in `islamicinfo-theme` localStorage (shared family key, never renamed — `CLAUDE §12.13`); applied pre-paint.
- Units/currency/language + the **constraint vector** persist to the user profile row (signed in) or local store (guest); the constraint vector is the **same object** T01 writes and T02/T03 consume — single source, edited here via `profile.js`.
- **Guest → account merge** on sign-in (mirrors T01).

### 6.2 Plans (T20.6)
- Tier display is static content in v1.0: **Free / Premium / Family**. Premium sits in the **~$6–10/mo** band (`Master Module List §T20.6`); **exact amounts and the per-tier feature matrix come from the mockup pricing section / Milan's pricing decision — not invented here** (OQ-T20-2). Checkout/billing integration is **v1.x** (no payment provider in MVP).

### 6.3 Privacy & policy (T20.3/.4/.5)
- Affiliate doctrine references `CLAUDE §6.1` + D-002 (labeling + "show all options" toggle) and the T05 link patterns.
- Privacy controls write personalization/sharing flags to the profile; **data export + account deletion** are real operations (Supabase). No precise location ever stored or routed (D-006, `CLAUDE §8.1`).

---

## 7. AI Behavior & Prompts

T20 introduces **no AI generation** — it is a control/policy surface, not a generative one. Its AI relevance is **documentary and governing**: the AI-policy page describes the badging/confidence/provenance contract that the generative modules (T02/T03/T05/T08) must honor, and the notification opt-outs govern AI-driven urgency (D-001). Any example badge shown is illustrative and labeled as such.

---

## 8. Edge Cases & Error States

| Case | Behavior |
|---|---|
| Guest edits account/constraints | Stored locally; non-blocking prompt to sign in; merges on sign-in. |
| Theme set before JS loads | Inline pre-paint script reads `islamicinfo-theme` and sets `[data-theme]` to avoid a flash. |
| Currency/units unset | Fall back to locale default; never block the page. |
| Language chosen but not localized | v1.0 **stores the preference**; UI copy localization is v1.x (OQ-T20-5) — no broken half-translated state. |
| Account-delete requested | Confirm intent; perform the deletion server-side; sign out; no orphaned trips. |
| Plan CTA clicked in v1.0 | Routes to `#plans`; "checkout coming soon" since billing is v1.x. |
| Agent-permissions panel | Inert/reserved; controls disabled with the "available with the travel agent" note (no T07 yet). |
| Trust subpage offline | Hub still loads; broken subpage shows a graceful retry, never a dead link. |

---

## 9. Dependencies & Cross-Module Links

**Upstream (T20 consumes):** **T01** (the constraint-vector UI + `profile.js`, guest→account merge); Supabase profile/auth; the design system (`.theme-toggle`, `.price-*`, `ft-`, badge component); `CLAUDE §6.1/§8` doctrine; D-001/D-002/D-006.

**Downstream (T20 governs / is linked from):** **T02/T03/T05/T08** read the constraint vector edited here and must match the **AI-policy** and **affiliate** doctrine T20 documents; **T05** affiliate links honor the "show all options" toggle defined here; **T07** (Guardian Agent, later) will activate the reserved T20.7 panel; **every page's** "upgrade" CTA resolves to `settings.html#plans` (`IA-Map §7`); the **footer Legal column** links Privacy → `trust/privacy.html`, Pricing transparency → `trust/affiliates.html`, Trust & safety → `trust-center.html` (`IA-Map §8`).

**Route & nav:** `settings.html` (active nav contextually; reached via account menu + upgrade CTAs); `trust-center.html` + `/trust/*` (public; reached from footer + inline trust microcopy).

---

## 10. Definition of Done & Acceptance Criteria

Inherits `DEFINITION-OF-DONE.md`. T20 is **L2-done** (`DoD §10`) when all FRs pass and:

- [ ] **L1 universal** (`DoD §2`): renders on `localhost:3000` zero console errors; both themes; responsive ≤480/768/≥1024; `str_replace` edits; no forbidden patterns; all links resolve; no lorem/dead buttons.
- [ ] **House rules** (`DoD §4`): affiliate labeling + "show all options" toggle documented; AI-policy page matches real badging; fiqh refs opinion-tagged (no fatwa); urgency opt-out present.
- [ ] **Data/privacy** (`DoD §6`): Supabase anon key only; profile RLS verified; **no location/PII in URLs**; data export + account deletion work; theme uses `islamicinfo-theme` (not renamed).
- [ ] **Design** (`DoD §3`): shipped `.theme-toggle` / `.price-*` / `ft-` reused (not renamed); 3 fonts; teal/gold; `0.5px` hairlines; teal-ink shadows; **no shimmer**.
- [ ] **Accessibility** (`DoD §8`): keyboard across toggles/selects/cards; labelled controls; AA contrast; `prefers-reduced-motion`; touch targets ≥ 40px.
- [ ] **Performance** (`DoD §9`): pages are light/static — Lighthouse comfortably ≥ 90.
- [ ] Cross-module: a constraint edit here changes the next plan (with T02); upgrade CTAs resolve to `#plans`; footer Legal links resolve to the right `/trust/` pages.

---

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

- **OQ-T20-1 — settings vs trust-center split [resolve].** Resolved in this PRD per `IA-Map §11.5`: settings = private account/preferences/plans; trust-center = public policy hub. Confirm and **log to DECISIONS.md** so it's locked.
- **OQ-T20-2 — Plan prices & feature matrix [resolve, no-invent].** Free / Premium / Family confirmed; **exact amounts + what each tier includes** must come from the mockup pricing section / Milan's pricing call — not fabricated (`CLAUDE §12.9`). → *needs Milan's call.*
- **OQ-T20-3 — Privacy depth in v1.0.** Recommend **account deletion + a basic data export** for MVP; full GDPR/portability tooling v1.x. Confirm.
- **OQ-T20-4 — T20.7 agent permissions.** Ship as a **reserved, inert** panel now (T07 not in MVP) vs hide entirely. Recommend reserved+inert so the trust story is visible. Confirm.
- **OQ-T20-5 — Language scope [resolve].** v1.0 **stores** the language preference only; **real UI localization (i18n) is v1.x** — it's a large lift and shouldn't be silently assumed in MVP. Confirm the store-only scope.
- **OQ-T20-6 — Billing provider.** No payment integration in MVP (plan CTAs route to `#plans` with "checkout coming soon"); pick a provider (e.g. Stripe) at v1.x. → set revisit trigger.

---

### Self-review
```bash
FILE="docs/prd/T20-Settings-Trust-Center-PRD-v1.0.md"
echo "== 11 PRD sections =="
for s in "Overview" "Goals" "User Stories" "Functional Requirements" "UX" \
         "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do
  grep -qi "$s" "$FILE" && echo "ok: $s" || echo "MISSING: $s"; done
echo "== FR count =="; grep -oE "FR-T20-[0-9]+" "$FILE" | sort -u | wc -l
echo "== trust doctrine present =="
grep -qi "islamicinfo-theme" "$FILE" && echo "ok: shared theme key"
grep -qi "show all options" "$FILE" && echo "ok: affiliate toggle (D-002)"
grep -qi "data minimization" "$FILE" && echo "ok: privacy doctrine"
grep -qiE "watchPosition|one-shot" "$FILE" && echo "ok: geolocation rule (D-006)"
grep -qi "profile.js" "$FILE" && echo "ok: shared constraint vector (T01)"
echo "== no-invent + reserved scoping =="
grep -qiE "not invented|not fabricated" "$FILE" && echo "ok: prices not invented"
grep -qi "reserved" "$FILE" && echo "ok: T20.7 reserved"
echo "== forbidden (should be empty) =="; grep -niE "shimmer|fatwa| TODO|lorem" "$FILE"
```
