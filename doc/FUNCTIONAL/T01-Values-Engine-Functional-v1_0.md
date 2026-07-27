# T01 · Values Engine — Functional Specification v1.0

| Field | Value |
|---|---|
| Module ID | T01 |
| Page | `onboarding.html` (+ edit paths in `settings.html`) |
| Companion PRD | `T01-Values-Engine-PRD-v1.0.md` |
| Companion Tech Spec | `T01-Values-Engine-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Doc type | **Functional** — behaviour layer |

> Screen-by-screen behaviour for capturing the values vector, the acceptance criteria that prove the FRs, and the QA reference.

---

## 1. Scope & surfaces

- `onboarding.html` — the capture flow (this doc's focus).
- Edit entry points in `settings.html` — re-open any step to change a preference (re-validates on save).

## 2. Actors & entry points

| Actor | Enters from |
|---|---|
| New user (post sign-up) | T00 success → onboarding |
| Returning user with empty vector | guard sends to onboarding before planner |
| User refining later | `settings.html` → edit a cluster |

## 3. Screen-by-screen behaviour

### Step 1 — The basics
- Fields: `home_airport` (IATA typeahead), `languages` (ISO 639-1 chips), `nationalities` (ISO 3166-1 chips).
- All optional to proceed; `home_airport` can be deferred (prompted later when planning needs it).

### Step 2 — How you travel
- `budget_tier` — 4 single-select pills (budget·mid·premium·luxury), default **mid**.
- `pace` — 3 single-select pills (relaxed·balanced·packed), default **balanced**.
- `vibes` — multi chips with emoji (beach·adventure·foodie·family·wellness·culture·nightlife·nature).

### Step 3 — Anything to account for
- `dietary` — multi (halal·gluten_free·vegetarian·vegan·nut_allergy·shellfish_allergy·dairy_free).
- `accessibility` — multi (step_free·elder_pace·wheelchair_routing).
- Note: choosing `dietary:halal` here is a *dietary filter only* — it does **not** turn on Halal Mode.

### Step 4 — Optional: Halal Mode
- A single **off-by-default** toggle card ("Optional · off by default").
- **Off (default):** nothing else shown; faith fields stay empty/inert.
- **On:** reveals `halal_strictness` (none·flexible·strict·certified_only), `modesty` (multi), `prayer_scheduling` (toggle).
- Turning it back off retains the values but makes them inert.

### Step 5 — Summary & finish
- Read-back of all choices (mono where numeric/coded); "Start planning" → validates → persists → routes to planner.
- "Skip for now" at any point → persist least-restrictive defaults, proceed.

## 4. End-to-end flows

**Flow A — General traveler (no Halal Mode)**
Sign-up → Step 1 basics → Step 2 budget/pace/vibes → Step 3 dietary/accessibility → Step 4 (leaves Halal Mode off) → Summary → Start planning. Faith fields never appear beyond the single toggle.

**Flow B — Halal-conscious traveler**
…Step 4 → toggles Halal Mode on → sets strictness `strict`, modesty `[family_area]`, prayer_scheduling on → Summary → Start planning. Downstream modules now gate-on via `halalMode()`.

**Flow C — Skip & refine later**
Any step → "Skip for now" → defaults saved → planner. Later: `settings.html` → edit cluster → re-validate → save.

## 5. State & transition model

| State | Trigger | Next |
|---|---|---|
| `empty` | onboarding start | `step1` |
| any step | next/back | adjacent step |
| `step4` | Halal Mode on | reveal faith fields |
| `step4` | Halal Mode off | hide/retain faith fields (inert) |
| any | "Skip for now" | persist defaults → `done` |
| `summary` | "Start planning" | validate → persist → `done` (→ planner) |
| `done` | edit from settings | re-open cluster → validate → save |

## 6. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | Profile captures home_airport/nationalities(ISO-2)/languages(ISO-1)/accessibility. | FR-T01-01 |
| AC-2 | Vector values match the D-010 enum sets exactly. | FR-T01-02 |
| AC-3 | Halal Mode toggle exists and is **off** on a fresh onboarding. | FR-T01-03 |
| AC-4 | Faith fields appear only when Halal Mode is on; defaults are least-restrictive. | FR-T01-03, 04 |
| AC-5 | A completed vector persists to `profiles` under the T00 session (RLS). | FR-T01-05 |
| AC-6 | Consumers read the vector via `values.js`; none redefine the schema. | FR-T01-06 |
| AC-7 | An out-of-contract value is rejected inline, not coerced. | FR-T01-07 |
| AC-8 | Theme persists under `islamicinfo-theme` as `prefs.theme`. | FR-T01-08 |
| AC-9 | Any preference is editable later from settings and re-validates. | FR-T01-09 |
| AC-10 | "Skip for now" yields a valid default vector and reaches the planner. | FR-T01-10 |
| AC-11 | Appending a multi-select value doesn't break existing vectors. | FR-T01-11 |
| AC-12 | General steps precede the Halal Mode step; no halal framing opens the flow. | FR-T01-12 |

## 7. Empty / error / loading catalogue

| Context | Loading | Error | Empty |
|---|---|---|---|
| Save (summary) | button spinner | inline; values preserved; no partial save | — |
| Typeahead (airport/lang) | inline spinner | "no match — try a code" | suggestions on focus |
| Invalid enum | — | inline field error, save blocked | — |
| Resume onboarding | restore from cache/profile | fall to defaults | start at step 1 |

## 8. Out of scope / handoffs

- **Prayer times / halal scores →** Halal Core / T08 / T09 (consume the faith settings).
- **Planning →** T02 (reads the vector as the brief).
- **Account/plan settings →** T20.
- **Free-text "describe yourself" parsing →** v1.x (OQ-T01-6).

## 9. Self-review
```bash
FILE="docs/functional/T01-Values-Engine-Functional-v1.0.md"
grep -qi "Acceptance criteria" "$FILE" && echo "ok: AC section"
grep -cE "AC-[0-9]+ " "$FILE"            # expect 12
grep -cE "FR-T01-[0-9]{2}" "$FILE"       # every AC traces to an FR
grep -qi "off-by-default\|off by default\|off\b" "$FILE" && echo "ok: Halal Mode default"
```
