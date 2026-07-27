# T01 · Begin Your Journey — PRD v1.0

| Field | Value |
|---|---|
| Module ID | T01 |
| Companion spec | `T01-Begin-Your-Journey-Tech-Spec-v1.0.md` |
| Route | `onboarding.html` (`IA map §2`) |
| Pillar / Phase / Status | Foundational (feeds all) / Phase 1 / 🟢 MVP — full |
| Date | 2026-06-16 |
| Locked sources | `CLAUDE-TravellyAI-v1.0.md` · `TRAVELLYAI_DESIGN.md` · `API-SPEC.md` (§7 Supabase, §2 planner) · `DEFINITION-OF-DONE.md` · `TravellyAI-Master-Module-List-v1.0.md` (T01.1–T01.8) · `TravellyAI-IA-Navigation-Map-v1.0.md` · `TravellyAI-App-Shell-Spec-v1.0.md` · `DECISIONS.md` |

> **Worked example.** T01 is the first full module doc stack and the template every later PRD follows: the 11 sections below (per `CLAUDE §9` / `DoD §1`), then the companion Tech Spec for the *how*. The **what/why** lives here; the **how** lives in the Tech Spec.

---

## 1. Overview & Purpose

**Begin Your Journey** is TravellyAI's onboarding and traveler-profile flow. It does one job that everything else depends on: it assembles the **constraint vector** — the traveler's identity, style, values, dietary needs, accessibility needs, and preferences — and persists it so every downstream module can personalize without re-asking.

The constraint vector is consumed by **T02** (planner — injected into every Claude call, `API-SPEC §2.1`), **T08** (HCS halal scoring), **T09** (prayer-aware scheduling), **T11** (safety lens), **T21** (packing), and **T23** (visa), per `Master Module List §6`. T01 is therefore the literal "first page" of the product and the root of the dependency graph.

It is **🟢 MVP — full**: all eight submodules ship in v1.0. The flow is **conversational, progressive, and skippable** (`Master Module List §1`) — a traveler can plan a trip without finishing it, but a richer profile yields a better plan.

**Submodules** (`Master Module List §4`): T01.1 Welcome · T01.2 Auth · T01.3 Traveler profile · T01.4 Travel style · T01.5 Values & constraints ⭐ · T01.6 Dietary & allergy · T01.7 Accessibility · T01.8 Theme/units/currency/language.

---

## 2. Goals & Success Metrics

| # | Goal | Metric | Target |
|---|---|---|---|
| G1 | Get travelers to a plan fast | Time from landing → first planner brief | < 90s (skippable path) |
| G2 | Capture a usable constraint vector | % of completed plans with ≥ values+style set | ≥ 70% |
| G3 | Make values feel inclusive, not gating | Drop-off on the Values step | < 15% |
| G4 | Persist reliably | Profile round-trips (save → reopen) without loss | 100% |
| G5 | Convert guests to accounts | Guest → signed-in within first session | ≥ 30% |
| G6 | Honesty & privacy | Sensitive fields collected only when offered, never required to proceed | 100% (audited) |

Metrics are product targets; analytics are privacy-respecting and opt-in (`DoD §4`). No metric is gathered that requires storing data beyond the profile itself.

---

## 3. User Stories & Personas

**Personas.**
- **Aisha — the values-driven traveler.** Wants halal food she can trust, prayer time respected, and family-friendly options. Needs the values step to feel like a feature, not an interrogation.
- **Marcus — the mainstream traveler.** Has no faith constraints; wants a fast, beautiful planner. Must never feel like an outsider (`TRAVELLYAI_DESIGN §11.1`); values step defaults to off and is one tap to skip.
- **The Khan family — group travel.** Party size > 1, mixed pace and accessibility needs (an elder who needs a relaxed pace and step-free routes).

**Stories.**
- *As Aisha,* I set halal strictness, turn on prayer scheduling, and note a nut allergy once — so every plan respects them without my asking again.
- *As Marcus,* I skip the values step in one tap and still get a great plan; nothing nags me about faith settings.
- *As a Khan-family planner,* I set party size and an elder-pace + step-free flag so itineraries are feasible for everyone.
- *As any traveler,* I can start as a guest, get a plan, and only sign in when I want to save it.
- *As a returning user,* I see my profile prefilled and can edit any field later from Settings (T20.2).

---

## 4. Functional Requirements

Testable, numbered `FR-T01-NN`. Each maps to a submodule.

| FR | Requirement (observable outcome) | Sub |
|---|---|---|
| FR-T01-01 | Landing → onboarding shows a **welcome step** with the value prop and two actions: **Start** and **Skip for now** (→ planner as guest). | T01.1 |
| FR-T01-02 | Onboarding is a **stepped flow** with a visible progress indicator; each step is independently skippable and the user can go **Back**. | T01.1 |
| FR-T01-03 | User can **sign in / sign up** with email+password or Google OAuth; on success the session is established and any guest profile is merged into their account. | T01.2 |
| FR-T01-04 | User can **continue as guest**; the flow works fully, profile persists locally, and a non-blocking prompt offers sign-in to save. | T01.2 |
| FR-T01-05 | **Traveler profile** captures home airport, nationality/-ies (multi), languages (multi), and party size; all optional. | T01.3 |
| FR-T01-06 | **Travel style** captures budget tier (budget/mid/premium/luxury), pace (relaxed/balanced/packed), and vibe tags (multi-select chips). | T01.4 |
| FR-T01-07 | **Values & constraints** captures halal strictness (`none`/`flexible`/`strict`/`certified_only`), a prayer-scheduling toggle (default **off**), and modesty/gender-facility preference — all defaulting to the least-restrictive value and **never required**. | T01.5 ⭐ |
| FR-T01-08 | **Dietary & allergy** captures halal, gluten-free, vegetarian/vegan, and named allergens as multi-select. | T01.6 |
| FR-T01-09 | **Accessibility** captures mobility/step-free, elder/relaxed pace, and wheelchair-routing flags. | T01.7 |
| FR-T01-10 | **Preferences** captures theme (writes the shell theme key), units, currency, and language; theme change is reflected live. | T01.8 |
| FR-T01-11 | On finish (or skip), T01 **serializes the constraint vector** to the exact JSON shape in §6.2 and hands off to `planner.html`. | all |
| FR-T01-12 | The constraint vector is **persisted**: to Supabase `profiles` if signed in (RLS-scoped), else to local storage as a guest, and is **re-loaded and prefilled** on return. | T01.2/T01.8 |
| FR-T01-13 | Every field is **editable later** from Settings (T20.2), which writes back to the same vector. | T01.8 |
| FR-T01-14 | No step blocks progress; **all fields are optional** and the user can reach the planner from any step. | T01.1 |
| FR-T01-15 | Sensitive fields (nationality, halal strictness, dietary, accessibility) show a brief **why-we-ask + privacy** note and are stored under data-minimization rules. | T01.5–T01.7 |

---

## 5. UX & UI Specification

Binds to `TRAVELLYAI_DESIGN.md`; renders inside the App Shell (`App Shell Spec` — onboarding uses the shell with no active nav link; the header CTA "Start free" is the entry).

### 5.1 Page & flow layout
- A centered **step card** on `--bg`, max-width ~560px, `--r-xl`, `--shadow-lg`. One step at a time (`Mobile grid` collapses naturally; single-column on all widths).
- **Progress indicator:** a slim segmented bar (teal-700→gold-500 spine echo of the timeline, `§10`) showing step n of 8. Skippable: each step has a tertiary **"Skip"** (`btn-ghost`) beside the primary **"Continue"** (`btn-primary` with trailing arrow).
- **Step title:** serif 32px with one gold-italic emphasis word (`§3.3`), e.g. "Tell us your *style*." Body: Inter, short, warm (`§12`).

### 5.2 Per-step components (all from the locked system)
| Step | Components |
|---|---|
| Welcome (T01.1) | Hero copy + AI orb (tri-stop, `§9`); `btn-primary` "Start", `btn-ghost` "Skip for now". |
| Auth (T01.2) | Email/password inputs (`--r-md`, hairline), Google button (`btn-outline`), `btn-ghost` "Continue as guest". |
| Profile (T01.3) | Text inputs (home airport autocomplete), **multi chips** for nationalities/languages, stepper for party size (mono number). |
| Style (T01.4) | **Segmented control** for budget tier & pace; **vibe chips** (pill, emoji + label, hover → `teal-50`, like the landing quick-prompts). |
| Values (T01.5) ⭐ | Segmented halal strictness; **toggle** for prayer scheduling (default off); modesty chips. A calm one-line "These personalize your plan — skip anytime." (`§11.4` voice). |
| Dietary (T01.6) | Multi chips (halal/GF/veg/vegan) + allergen chips; food chips may use terracotta accent (`§2.2`, food category). |
| Accessibility (T01.7) | Toggle/chip set (step-free, elder pace, wheelchair routing). |
| Preferences (T01.8) | Theme toggle (mirrors shell), unit/currency/language selects. |
| Done | Summary card of the vector + `btn-primary` "Plan my trip →" → planner. |

### 5.3 Tone & inclusivity (hard requirement)
- Values/faith settings **default to least-restrictive** and are visibly optional; the Values step must read as personalization, not a gate (`§11.1` ✗ "treating non-Muslim users as outsiders"; G3). No guilt/urgency framing here (`§12.4`).
- Numerics (party size, currency amounts in the summary) in **JetBrains Mono** (`§3.1`).

### 5.4 States
- Empty/initial: sensible defaults, nothing pre-checked under faith settings.
- Loading (auth): inline spinner on the button, never a dead spinner (`DoD §5`).
- Reduced motion, both themes, `0.5px` hairlines, no shimmer (`DoD §3`).

---

## 6. Data Model & API Integration

### 6.1 Persistence (`API-SPEC §7`)
The constraint vector is the **`profiles`** row (1:1 with `auth.users`):
```sql
profiles ( id uuid pk references auth.users, display_name text, home_airport text,
           nationalities text[], languages text[], party_size int,
           halal_strictness text, prayer_scheduling bool, dietary text[],
           accessibility text[], budget_tier text, theme text, currency text, created_at )
```
- **Auth:** Supabase email/password + Google OAuth (`API-SPEC §7`); anon key client-side, RLS `own_rows` on `profiles`.
- **Guest:** vector held in local storage until sign-in, then merged into the row (Tech Spec §3).
- Privacy/data-minimization: only fields the user offered are stored; sensitive arrays may be empty (`DoD §4/§6`).

### 6.2 Constraint-vector JSON (the contract T02/T08/T09 consume)
Serialized on handoff (FR-T01-11) and injected into the planner user content (`API-SPEC §2.1`):
```jsonc
{
  "profile":   { "display_name":"Aisha", "home_airport":"LHR",
                 "nationalities":["GB","PK"], "languages":["en","ur"], "party_size":2 },
  "style":     { "budget_tier":"mid", "pace":"balanced", "vibes":["foodie","culture","family"] },
  "constraints":{ "halal_strictness":"strict", "prayer_scheduling":true,
                  "modesty":["gender_facilities"], "dietary":["halal","nut_allergy"],
                  "accessibility":["step_free","elder_pace"] },
  "prefs":     { "theme":"light", "currency":"GBP", "units":"metric", "language":"en" }
}
```
Enum values are fixed in the Tech Spec §4; the planner treats enabled `constraints` as **hard constraints** (`DoD §5`).

### 6.3 No external calls beyond Supabase
T01 touches only Supabase (`API-SPEC §10`: "T01 Onboarding → Supabase auth, profiles"). No Claude call here — the vector is *input* to T02, not generated.

---

## 7. AI Behavior & Prompts

T01 **does not call Claude**; it produces the structured input the AI consumes. Two AI-adjacent rules apply:

- **The vector is the AI's ground truth.** Whatever is set here is passed verbatim on every T02 planning call (`API-SPEC §2.1`); the planner must respect enabled constraints and **must not** invent or override them.
- **No AI-badged content on this page** — there is no model-generated output to badge. (If a future T01.1 conversational onboarding uses Claude to phrase questions, that copy would carry the AI badge per `DoD §4`; out of scope for v1.0, see §11.)

---

## 8. Edge Cases & Error States

| Case | Behavior |
|---|---|
| Skip everything | Vector defaults (no constraints, no style); planner still works with a generic brief. (FR-T01-14) |
| Guest → later sign-in | Local vector merges into the new `profiles` row; conflicts resolve to the most recent edit. |
| Auth failure / OAuth cancel | Inline error on the button; user can retry or continue as guest. No dead spinner. |
| Storage blocked (private mode) | Guest vector held in memory for the session; non-blocking notice that it won't persist. |
| Partial profile | Any subset is valid; missing fields are simply absent from the vector JSON. |
| Sensitive field declined | Stored as empty; never required; no nagging (FR-T01-15, G6). |
| Returning user | Profile loaded and prefilled; edits write back (FR-T01-12/13). |
| Offline | Onboarding works locally; sync deferred until connectivity (write-back queued). |

---

## 9. Dependencies & Cross-Module Links

**Downstream (T01 feeds):** T02 planner (vector on every call), T08 HCS (halal strictness/dietary), T09 scheduler (prayer toggle), T11 safety (accessibility/women-traveler lens), T21 packing, T23 visa (nationalities). (`Master Module List §6`: "T01 → everything.")

**Upstream / shared:** Supabase auth + `profiles` (`API-SPEC §7`); the App Shell (theme key, header CTA) (`App Shell Spec`); Settings T20.2 edits the same vector; T20.1 shares theme/units/currency/language.

**Route & nav:** `onboarding.html`; reached via the shell's "Start free" CTA and the landing hero; not a top-nav slot (`IA map §4`, `App Shell §9.3`).

---

## 10. Definition of Done & Acceptance Criteria

Inherits `DEFINITION-OF-DONE.md`. T01 is **L2-done** (`DoD §10`) when all FRs pass and:

- [ ] **L1 universal gates** (`DoD §2`): renders on `localhost:3000` zero console errors; both themes; responsive ≤480/768/≥1024; `str_replace` edits; no forbidden patterns; links resolve; no lorem/dead buttons.
- [ ] **Design compliance** (`DoD §3`): 3 fonts; teal/gold intact; `0.5px` hairlines; teal-ink shadows; correct glass tier; **no shimmer**; AI orb tri-stop.
- [ ] **House rules** (`DoD §4`): no guilt/urgency on values; privacy/data-minimization honored; faith settings optional & inclusive (G3, G6).
- [ ] **Data done** (`DoD §6`): Supabase anon key only client-side; RLS on `profiles`; no secrets; guest→auth merge verified.
- [ ] **Accessibility** (`DoD §8`): keyboard flow through all steps; labelled inputs; AA contrast; `prefers-reduced-motion`; touch targets ≥ 40px.
- [ ] **Vector contract**: serializes exactly to §6.2; round-trips save→reopen with no loss (G4); accepted unmodified by a T02 planning call.
- [ ] Cross-module handoff: planner receives and respects the vector (spot-check halal/prayer/accessibility).

---

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

- **OQ-T01-1 — Theme key.** Inherits the App Shell conflict: vector `prefs.theme` must write the **same** key the shell reads. Resolve with App Shell §11 item 1 (`islamicinfo-theme` vs mockup's `travellyai-theme`). → *Blocker for T01.8; log to DECISIONS.*
- **OQ-T01-2 — Conversational onboarding (T01.1).** v1.0 ships a stepped form. Should the welcome use a Claude-driven conversational intake (would add an AI-badged copy surface + a Claude call)? → *Defer to v1.x.*
- **OQ-T01-3 — Enum lock.** Confirm final enum sets for halal_strictness, budget_tier, pace, modesty, accessibility, vibes (Tech Spec §4) before build, so T02/T08/T09 parse a stable contract. → *Lock in DECISIONS.*
- **OQ-T01-4 — Guest persistence scope.** Local-storage guest vector: cap fields / TTL? Confirm it never holds anything beyond the profile. → *Open.*
- **OQ-T01-5 — Nationality input.** ISO country codes vs free text for `nationalities` (affects T23 visa lookups). → *Recommend ISO 3166-1 alpha-2; confirm.*

---

### Self-review
```bash
FILE="docs/prd/T01-Begin-Your-Journey-PRD-v1.0.md"
echo "== 11 PRD sections =="
for s in "Overview" "Goals" "User Stories" "Functional Requirements" "UX" \
         "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do
  grep -qi "$s" "$FILE" && echo "ok: $s" || echo "MISSING: $s"
done
echo "== FR numbering =="; grep -c "FR-T01-" "$FILE"
echo "== forbidden (should be empty) =="; grep -niE "shimmer|fatwa|TODO|lorem|api[_-]?key" "$FILE"
echo "== vector contract present =="; grep -qi "constraint" "$FILE" && echo "ok: constraint vector"
```
