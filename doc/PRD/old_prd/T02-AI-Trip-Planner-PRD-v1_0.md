# T02 · AI Trip Planner — PRD v1.0

| Field | Value |
|---|---|
| Module ID | T02 |
| Companion spec | `T02-AI-Trip-Planner-Tech-Spec-v1.0.md` |
| Route | `planner.html` (`IA map §2`) |
| Pillar / Phase / Status | P1 (total-cost) + P3 (halal/faith) / Phase 1 / 🟢 MVP — **core of v1.0** |
| Date | 2026-06-16 |
| Locked sources | `CLAUDE §7` · `API-SPEC §2` (planner) · `TRAVELLYAI_DESIGN.md` · `DEFINITION-OF-DONE.md §5` · `Master Module List §4` (T02.1–T02.9) · `T01 PRD §6.2` (constraint vector) · `T08 Tech-Spec §7` (HCS contract) · `DECISIONS.md` (D-008, D-010) · IA-Map · App-Shell-Spec |

> **What/why** here; **how** in the companion Tech Spec. T02 is the conversational engine that turns the T01 constraint vector + a plain-language prompt into a day-by-day itinerary. It is the heart of the MVP and the brand promise ("your dream trip, planned in 30 seconds").

---

## 1. Overview & Purpose

The **AI Trip Planner** takes a traveler's plain-language request ("7 days in Istanbul, mid-budget, foodie + culture, halal") plus their saved **constraint vector** (T01) and returns a structured, day-by-day itinerary — stops, times, costs, geo, and trust signals — rendered as an editable timeline. Follow-up messages **refine** the plan as JSON patches, never full regenerations. "Save as trip" hands the itinerary to the **Workspace** (T03).

T02 is where the product's promise becomes real: it consumes the T01 vector on **every** call (`CLAUDE §7`), respects enabled halal/prayer/dietary/accessibility constraints, and renders honest AI badges and **sourced** HCS — never fabricated. It is **🟢 MVP — full**, and the most important page in v1.0.

**Submodules** (`Master Module List §4`): T02.1 NL prompt intake + quick chips · T02.2 Constraint assembly · T02.3 Claude planning call → JSON · T02.4 Render pipeline (JSON → timeline) · T02.5 Refinement loop (patch + cost delta) · T02.6 Cost estimation · T02.7 AI badging + confidence/provenance · T02.8 Loading/streaming + error states · T02.9 "Save as trip" → T03.

---

## 2. Goals & Success Metrics

| # | Goal | Metric | Target |
|---|---|---|---|
| G1 | Deliver the "30-second plan" promise | Prompt submit → rendered itinerary (typical) | ≤ 30s perceived (streaming) |
| G2 | Honor the traveler's constraints | Plans respecting **all enabled** hard constraints (halal/dietary/accessibility) | 100% (audited on sample) |
| G3 | Refinement, not regen | Refinements returning a valid **patch** (not full regen) | ≥ 95% |
| G4 | HCS honesty (the moat) | Numeric HCS scores **sourced from T08**, never model-fabricated | 100% |
| G5 | No dead spinners | AI calls with loading + retry + error fallback | 100% (`DoD §5`) |
| G6 | Convert plan → saved trip | Generated plans saved to Workspace | ≥ 40% |

---

## 3. User Stories & Personas

Personas carry over from T01 (Aisha — halal + prayer; Marcus — mainstream/fast; the Khan family — group + accessibility), plus **Riya the refiner**, who iterates ("swap that for vegetarian," "add a beach day").

- *As Aisha,* I type "5 days Istanbul, halal, mid-budget" and get a plan where every food stop is halal-aware and prayer times aren't trampled — without restating my profile.
- *As Marcus,* I type a one-liner and get a beautiful itinerary in seconds; no faith prompts, no friction.
- *As the Khan-family planner,* my elder-pace + step-free flags produce a feasible, relaxed plan.
- *As Riya,* I say "make day 3 cheaper" and watch just that day change, with the cost delta shown — the rest of my plan stays put.
- *As any traveler,* if the planner hiccups I see a friendly retry, not a frozen screen, and I can save the plan I like to revisit later.

---

## 4. Functional Requirements

Testable, numbered `FR-T02-NN`.

| FR | Requirement (observable outcome) | Sub |
|---|---|---|
| FR-T02-01 | `planner.html` shows a natural-language prompt input + **quick-prompt chips** (beach / solo / family / foodie / "surprise me"). | T02.1 |
| FR-T02-02 | On submit, T02 **assembles a brief** = T01 constraint vector (§6.2 JSON) + the user prompt. | T02.2 |
| FR-T02-03 | T02 calls Claude **via the proxy** (Anthropic-direct, D-008) and receives an itinerary **JSON matching `API-SPEC §2.2`**. | T02.3 |
| FR-T02-04 | The JSON renders to a **day-by-day timeline of stop cards** — no prose parsing, render-from-JSON only. | T02.4 |
| FR-T02-05 | Every `cost`, `time`, `duration_min`, `lat/lng`, and `confidence` renders in **JetBrains Mono**. | T02.6 |
| FR-T02-06 | Each AI-generated object carries the **AI badge + confidence + provenance** chip. | T02.7 |
| FR-T02-07 | HCS badges on stops are **sourced from T08** (`hcs.js`); the planner **never fabricates** a score; venues absent from the dataset show **no numeric HCS** (unverified), not an invented one. | T02.4 / T08 |
| FR-T02-08 | When a constraint is enabled (halal/dietary/accessibility), the plan **respects it**; a constraint-violating stop is not silently produced. | T02.2 |
| FR-T02-09 | User can **refine via chat**; a refinement returns a **JSON patch + budget delta** (`API-SPEC §2.3`), not a full regen. | T02.5 |
| FR-T02-10 | Cost shows **per stop, per day, and trip total** (mono); a refinement updates totals via the delta. | T02.6 |
| FR-T02-11 | Generation shows a **loading/streaming** state; `429/529` → backoff+retry with a "planner is busy" notice; invalid JSON → one **repair retry** then a graceful error card. **No dead spinner.** | T02.8 |
| FR-T02-12 | **"Save as trip"** persists the itinerary (Supabase `trips` if signed in, local if guest) and opens `workspace.html` (T03). | T02.9 |
| FR-T02-13 | The **Claude API key is never client-side**; the page calls the proxy, never `api.anthropic.com` directly. | T02.3 |
| FR-T02-14 | Quick-prompt chips **prefill and submit** a sample brief in one tap. | T02.1 |
| FR-T02-15 | With `prayer_scheduling:true`, the planner **avoids scheduling across prayer windows** (best-effort v1.0); T09 v0 surfaces conflict warnings; hard auto-solve is v1.x. | T02.2 / T09 |

---

## 5. UX & UI Specification

Binds to `TRAVELLYAI_DESIGN.md`; renders inside the App Shell (active nav = **Plan**, `App-Shell §9.3`).

### 5.1 Layout
- **Prompt intake** mirrors the landing hero search bar (`§9`): a glass bar with the **tri-stop AI orb**, a serif-italic placeholder ("7 days in Tokyo, mid-budget, foodie + culture"), blinking teal cursor, and a `btn-primary`. Below it, **quick-prompt chips** (pill, emoji + label, hover → `teal-50`).
- **Generated itinerary** renders as a **day-tab timeline** of stop cards (`§10`): left spine teal-500→gold-500; node recolors by type (food = terracotta, hotel = gold). Stop card (`§8.1`): mono time + tag + serif name + meta + mono cost.
- **Refinement** is a persistent **AI chat panel** (`§9`): user bubble = `teal-50`/`teal-700` solid (right); AI = white/glass with hairline (left), day-cards get a gold left border.
- **Budget** strip: segmented bar (flights/hotels/food/activities) with a 2-col legend, mono values (`§10`).

### 5.2 Trust & AI surfaces (hard requirements)
- **AI badge** on generated content: confidence + provenance (e.g. "84% · model + halal dataset"), mono, `teal-50` chip (`§9`, `DoD §4`).
- **HCS badge** sourced from T08 (`§11.2`); unverified venues show the neutral chip, never a number (FR-T02-07).
- **Costs are estimates** in v1.0 (no live pricing until T04, v1.x) — shown plainly as estimates via the AI confidence, no fabricated precision (`DoD §4`).
- Urgency/persuasion copy allowed but only on **real** signals (none fabricated in v1.0 since there's no live price feed yet) (D-001).
- Fiqh/ritual notes (if any) are opinion-tagged, never fatwa (`§11`, `DoD §4`).

### 5.3 States
- Empty: prompt + chips, friendly invitation.
- Loading/streaming: progressive indicator / "Building your itinerary…" (`§12.5`), never a dead spinner.
- Error: graceful card with retry (FR-T02-11).
- Both themes, `0.5px` hairlines, no shimmer, `prefers-reduced-motion` (`DoD §3`).

---

## 6. Data Model & API Integration

### 6.1 Claude planner (`API-SPEC §2`)
- **Routing:** Anthropic-direct via proxy (D-008); **model `claude-sonnet-4-6`** default (`API-SPEC §2`).
- **Request (§2.1):** `system` = planner system prompt (cached prefix, §7); `messages[0].user` = assembled brief (prompt + T01 vector JSON, §6.2 of T01 PRD).
- **Output (§2.2):** the `trip` JSON — `days[].stops[]` with `id, type, name, time, duration_min, cost, lat, lng, tags, hcs, ai, note`; plus `budget.total` / `by_category` and a trip-level `ai` block. **Rendering rule:** all numerics in mono; any `ai` block → AI badge; `hcs` → HCS badge (sourced, FR-T02-07).
- **Refinement (§2.3):** `{ ops[], budget_delta, explanation }` patch; applied to the in-memory itinerary.

### 6.2 Persistence (`API-SPEC §7`)
"Save as trip" writes to **`trips`** (`itinerary jsonb` = the §2.2 object, `budget jsonb`, `status`), RLS `own_rows`, if signed in; else held in local storage (guest, mirrors T01) until sign-in. The trip then opens in `workspace.html` (T03).

### 6.3 Constraint & HCS contracts
- **In:** T01 constraint vector (enums locked by **D-010**) on every call.
- **HCS:** attached **client-side** from `hcs.js` (`getVenueHCS`, T08 §7) after the model returns — the planner proposes; the client enriches; **scores are never synthesized** (FR-T02-07, the honesty gate).
- **Prayer (T09):** when enabled, prayer windows from aladhan (`API-SPEC §3`) inform the brief; v1.0 best-effort + warnings (FR-T02-15).

---

## 7. AI Behavior & Prompts

Two system prompts live in `/prompts/system/` (`API-SPEC §2.4`).

**Planner prompt — hard rules:**
- Return **JSON only** matching `API-SPEC §2.2` (no prose, no Markdown fences); parse defensively.
- **Respect every enabled constraint** (halal strictness, prayer scheduling, dietary, accessibility, budget tier) as a **hard constraint** (`CLAUDE §7`, `DoD §5`).
- **Never invent** venue facts, certifications, distances, prices, or hours (`DoD §4`); costs are realistic **estimates** flagged via the `ai` confidence.
- **Do not synthesize HCS** — propose stops; the client attaches sourced HCS from T08 (FR-T02-07). The model may *flag* a stop as halal-relevant, but never emits a numeric score as fact.
- Tag each stop; attach an `ai` block (confidence + provenance) to generated content. Fiqh/ritual notes opinion-tagged, **no fatwa**.

**Refinement prompt:** emit **only** the patch ops (`§2.3`) + `budget_delta` + a one-line `explanation`. Never regenerate the whole trip.

**Prompt caching (D-008):** the large, static **planner system prompt is the cached prefix**; only the variable brief (prompt + vector) changes per call — real cost/latency saving. Detail in Tech Spec §3.

**Streaming & repair (`§2.5`):** optional SSE for perceived speed (progress indicator, not partial cards — JSON renders only when complete and valid); one JSON-repair retry ("return valid JSON only") before the error card.

---

## 8. Edge Cases & Error States

| Case | Behavior |
|---|---|
| Empty / too-vague prompt | Friendly nudge for a destination or vibe; chips offer a starting point. |
| Invalid JSON from model | One repair retry; then a graceful error card with "try again" (`§2.5`). |
| Impossible/conflicting brief | Planner returns the closest feasible plan + a note on what it couldn't satisfy; never a silent constraint violation (FR-T02-08). |
| Venue not in halal dataset | No numeric HCS — neutral "unverified" chip; never an invented score (FR-T02-07). |
| 429 / 529 / API down | Backoff + retry (max 2), "planner is busy" notice, then friendly fallback (`API-SPEC §9`). |
| Guest save | Itinerary held locally; non-blocking prompt to sign in to persist (mirrors T01). |
| Refine before a plan exists | Refinement disabled until an itinerary is generated. |
| Very long trip | Day cap to fit `max_tokens` (Tech Spec §9 / OQ-T02-5); planner returns within budget. |
| Offline | Generation requires connectivity; clear offline state; a previously generated/saved plan still viewable. |

---

## 9. Dependencies & Cross-Module Links

**Upstream (T02 consumes):** T01 constraint vector (every call); T08 HCS (`hcs.js` enrichment); T09 prayer windows (aladhan) when enabled; the serverless **proxy** + Claude (D-008); design tokens + App Shell.

**Downstream (T02 feeds):** T03 Workspace (the saved itinerary opens there; the **render pipeline is shared** — `/assets/js/itinerary.js`, single implementation per the DoD reuse rule); later T04/T06 enrich costs/predictions (v1.x).

**Route & nav:** `planner.html`; active nav **Plan**; reachable from the landing hero, the **Plan** nav item, the mobile **FAB**, and Discover's "plan this" (T16.6) (`IA map §4/§7`, `App-Shell §3/§9.3`).

---

## 10. Definition of Done & Acceptance Criteria

Inherits `DEFINITION-OF-DONE.md`. T02 is **L2-done** (`DoD §10`) when all FRs pass and:

- [ ] **L1 universal** (`DoD §2`): renders on `localhost:3000` zero console errors; both themes; responsive ≤480/768/≥1024; `str_replace` edits; no forbidden patterns; links resolve; no lorem/dead buttons.
- [ ] **AI/Claude done** (`DoD §5`): returns JSON matching `API-SPEC`; renders from JSON; refinements are patches with cost delta; constraint vector passed every call; enabled hard-constraints enforced; loading/retry/error on every call; **key server-side only**.
- [ ] **House rules** (`DoD §4`): AI badge + confidence/provenance on generated content; **HCS sourced from T08, never fabricated**; no invented venue facts; fiqh opinion-tagged; urgency only on real signals.
- [ ] **Design** (`DoD §3`): 3 fonts; mono numerics; teal/gold; `0.5px` hairlines; teal-ink shadows; AI orb tri-stop; **no shimmer**; correct glass tiers.
- [ ] **Accessibility** (`DoD §8`): keyboard prompt + refine; labelled inputs; AA contrast; `prefers-reduced-motion`; touch targets ≥ 40px.
- [ ] **Performance** (`DoD §9`): **Lighthouse ≥ 90** on `planner.html`.
- [ ] Cross-module: save → opens T03 with the itinerary intact; HCS enrichment verified against the curated dataset.

---

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

- **OQ-T02-1 — Prayer enforcement depth (v1.0).** Recommend **best-effort soft** scheduling + T09 v0 warnings in MVP; hard auto-solve at v1.x with T09.6. → confirm/log.
- **OQ-T02-2 — HCS proximity match.** Venue↔HCS lookup radius for stops matched by lat/lng (inherits T08 open item — e.g. 40 m). → set in DECISIONS with T08.
- **OQ-T02-3 — Cost estimate sourcing.** v1.0 costs are model estimates (flagged); when T04 Deals Graph lands (v1.x), real pricing replaces them. Confirm the "estimate" caveat copy. → open.
- **OQ-T02-4 — Streaming default.** Recommend `stream:true` for perceived speed, rendering only on complete valid JSON (progress indicator, not partial cards). → confirm.
- **OQ-T02-5 — Trip length cap.** Cap days to fit `max_tokens: 4096` (e.g. ≤ 14 days MVP); confirm the cap and the over-cap message. → set.

---

### Self-review
```bash
FILE="docs/prd/T02-AI-Trip-Planner-PRD-v1.0.md"
echo "== 11 PRD sections =="
for s in "Overview" "Goals" "User Stories" "Functional Requirements" "UX" \
         "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do
  grep -qi "$s" "$FILE" && echo "ok: $s" || echo "MISSING: $s"; done
echo "== FR count =="; grep -c "FR-T02-" "$FILE"
echo "== forbidden (should be empty) =="; grep -niE "shimmer|fatwa|TODO|lorem|api[_-]?key" "$FILE"
echo "== honesty gates present =="; grep -qi "never fabricate" "$FILE" && echo "ok: HCS no-synthesis"
grep -qi "JSON" "$FILE" && echo "ok: JSON contract"
```
