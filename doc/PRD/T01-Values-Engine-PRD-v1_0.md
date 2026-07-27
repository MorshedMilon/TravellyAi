# T01 · Values Engine — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | T01 |
| Page | `onboarding.html` |
| Companion Tech Spec | `T01-Values-Engine-Tech-Spec-v1.0.md` |
| Companion Functional | `T01-Values-Engine-Functional-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP ⭐ |
| Date | 2026-06-18 |
| Layer | Layer 1 · Traveler Brain |
| Locked sources | CLAUDE.md · POSITIONING v1.0 · DECISIONS D-009 (theme key) · D-010 (enum contract) · API-SPEC §2.1/§7 · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md |

> *Canonical positioning (quote verbatim, POSITIONING v1.0):*
> **TravellyAI is an AI travel-intelligence platform that helps anyone plan, price, predict, and book better trips from one intelligent workspace. Users set their preferences, describe a dream journey in plain language, and TravellyAI compares live travel data across providers in real time — surfacing true total cost, price trends, and when to book, all grounded in real market data. For travelers who want it, an optional Halal Mode adds halal-aware scoring, prayer-friendly scheduling, and a dedicated Hajj & Umrah suite — off by default, and never required to get full value from the platform.**

---

## 1. Overview & Purpose

T01 is the **values brain**. During onboarding it captures two persistent objects per user and makes them readable by every downstream module:

- **Traveler profile** — home airport, nationalities (passports), languages, accessibility needs.
- **Values vector** — budget tier, pace, dietary needs, vibes, accessibility, plus the **optional** faith settings (halal strictness, modesty, prayer scheduling) gated by the **Halal Mode** master toggle.

This vector is injected into every personalization module as filters and ranking weights. **Halal Mode is off by default** (universal-first); nothing faith-specific activates until the user turns it on. T01 owns the *capture, storage, validation, and exposure* of preferences — not the planning, pricing, or scoring that consume them.

## 2. Goals & Success Metrics

| Goal | Metric | Target |
|---|---|---|
| Fast, low-friction onboarding | Time to a complete vector | < 90 s |
| Universal-first | Halal Mode default state | off (0% forced) |
| One contract everywhere | Distinct vector schemas in codebase | exactly 1 (D-010) |
| Valid data | Vectors passing `validate-vector.mjs` | 100% |
| Editable | Users can change any preference later | 100% from settings |

## 3. User Stories & Personas

- **General traveler (Maya):** "Tell it my budget, pace, and vibes once, and every suggestion fits — no faith settings I don't need."
- **Halal-conscious traveler (Bilal):** "Switch on Halal Mode and the whole app becomes halal-aware, tuned to how strict I am."
- **Accessibility-led traveler (Rosa):** "Set step-free and elder-pace once; routing and itineraries respect it everywhere."
- **Consuming module (T02/T08/T09/T25):** "Give me a stable, validated vector I can parse — I won't guess preferences."

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-T01-01 | Onboarding MUST capture a Traveler profile: `home_airport` (IATA), `nationalities` (ISO 3166-1 alpha-2, multi), `languages` (ISO 639-1, multi), accessibility needs. |
| FR-T01-02 | Onboarding MUST capture the Values vector using the **exact D-010 enum contract**: `budget_tier` (budget·mid·premium·luxury), `pace` (relaxed·balanced·packed), `dietary` (multi), `accessibility` (multi), `vibes` (multi). |
| FR-T01-03 | The system MUST provide a **Halal Mode** master toggle, **off by default**, which alone enables the faith settings: `halal_strictness` (none·flexible·strict·certified_only), `modesty` (multi), `prayer_scheduling` (bool). |
| FR-T01-04 | Defaults MUST be least-restrictive per D-010: `halal_strictness:'none'`, `prayer_scheduling:false`, all multi-arrays empty. |
| FR-T01-05 | The vector MUST persist to Supabase `profiles` (RLS-scoped to `auth.uid()`), written under the authenticated T00 session. |
| FR-T01-06 | The vector MUST be exposed via one shared module for consumers (T02, T03, T05, T06, T08, T09, T11, T15, T25); no consumer re-defines the schema. |
| FR-T01-07 | All values MUST validate against the D-010 enum contract before save (`validate-vector.mjs`); invalid values are rejected, not coerced silently. |
| FR-T01-08 | Theme preference MUST use the shared key **`islamicinfo-theme`** (D-009) as `prefs.theme`; never a per-site key. |
| FR-T01-09 | Users MUST be able to edit any preference after onboarding (from `settings.html`), re-validating on save. |
| FR-T01-10 | Onboarding MUST be skippable/deferrable to a minimal vector (defaults) so a user can reach the planner quickly and refine later. |
| FR-T01-11 | The vector MUST be additive-extensible: appending a value to a multi-select (per D-010 change rule) is non-breaking; renaming/removing requires a superseding decision. |
| FR-T01-12 | Onboarding copy and screen order MUST be universal-first (POSITIONING rule 1): general preferences lead; Halal Mode is introduced as optional, never the opener. |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN.md)

`onboarding.html` — a short, friendly multi-step flow (progress dots), each step one decision cluster:

1. **The basics** — home airport, languages, nationalities (typeahead chips).
2. **How you travel** — budget tier (4 pills), pace (3 pills), vibes (multi chips with emoji).
3. **Anything to account for** — dietary (multi), accessibility (multi).
4. **Optional: Halal Mode** — a clearly-labeled **off-by-default** toggle card; only when on does it reveal halal strictness + modesty + prayer scheduling.
5. **Done** — summary → "Start planning".

Design: serif step titles with one gold-italic emphasis; Inter body; selection pills = `teal-50` active / `teal-700` text; `btn-primary` advance with trailing arrow. Halal Mode card uses the gold accent + "Optional · off by default" pill. No devotional copy on general steps (SKILL §6/§8). No shimmer; `prefers-reduced-motion` honored.

## 6. Data Model & API Integration (ref API-SPEC.md)

- **Store:** Supabase `profiles` (1:1 with `auth.users`; row created by T00, filled by T01), RLS `auth.uid() = id`.
- **Constraint vector (API-SPEC §2.1):** the D-010 enum contract is the canonical schema. ISO codes for `nationalities`/`languages` make them machine-usable downstream (T23 visa).
- **Validation:** `validate-vector.mjs` CI gate asserts every value is in the D-010 set.
- **Theme:** `prefs.theme` under `islamicinfo-theme` (D-009), shared across the IslamicInfo family.

## 7. AI Behavior & Prompts

T01 captures **explicit user choices** — the vector is structured input, **not AI-generated**. Optional convenience: a free-text "describe yourself" box may be parsed into suggested chips, but the user confirms every value before save; the AI never silently sets a preference, and faith settings are never inferred or auto-enabled. (Halal Mode is only ever on by explicit user action.)

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| User skips onboarding | Save least-restrictive defaults; let them refine later from settings. |
| Invalid/unknown enum value | Reject with inline message; never coerce to a nearby value. |
| Halal Mode toggled off after being on | Faith settings retained but inert; re-enabling restores them. |
| No home airport | Allow continue; prompt later when planning needs it. |
| Unverified email (T00) | Onboarding allowed; the *save* path follows T00's verification gate for persisted trips. |

## 9. Dependencies & Cross-Module Links

- **Depends on:** T00 (`user_id`/session).
- **Consumed by:** T02, T03, T05, T06, T08, T09, T11, T15, T25 — all read the vector for filters + ranking weights.
- **Shared module:** one `/assets/js/values.js` (vector get/set/validate); no consumer redefines the schema (DoD reuse rule).
- **Boundary:** T01 captures preferences; Halal Core/T08/T09 *consume* the faith settings — T01 does not compute prayer times or halal scores.

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0 (this doc):** 11 sections; FRs testable + numbered; canonical paragraph verbatim; enum values match D-010 exactly; theme key = D-009; forbidden-pattern grep clean; open questions mirrored.
- **L1 (built):** single `values.js`; `validate-vector.mjs` passes; onboarding writes a valid vector to `profiles`; Halal Mode verified off-by-default; editable from settings; universal-first screen order; design-system + a11y gates pass.

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

| ID | Question | Status |
|---|---|---|
| OQ-T01-1 | Theme key | **Resolved — D-009** (`islamicinfo-theme`). |
| OQ-T01-3 | Constraint-vector enum values | **Resolved — D-010.** |
| OQ-T01-5 | `nationalities` representation | **Resolved — D-010** (ISO 3166-1 alpha-2). |
| OQ-T01-6 | Free-text "describe yourself" parsing in MVP or v1.x? | Open — propose v1.x; MVP uses explicit chips. |
| OQ-T01-7 | Onboarding length: 4 steps vs progressive (collect over first session)? | Open — propose 4 steps, skippable. |

> Locked inheritances: **D-009** (theme key), **D-010** (enum contract). Not re-opened.

---

### Self-review
```bash
FILE="docs/prd/T01-Values-Engine-PRD-v1.0.md"
for h in "Overview & Purpose" "Goals & Success Metrics" "User Stories" "Functional Requirements" "UX & UI" "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do grep -qi "$h" "$FILE" && echo "ok: $h" || echo "MISSING: $h"; done
grep -qi "plan, price, predict, and book" "$FILE" && echo "ok: canonical paragraph present"
grep -qi "off by default" "$FILE" && echo "ok: Halal Mode default off"
grep -cE "FR-T01-[0-9]{2}" "$FILE"   # expect 12
```
