# DEFINITION-OF-DONE.md
### TravellyAI.com — Definition of Done (DoD)

**Document:** DEFINITION-OF-DONE.md
**Date:** June 13, 2026
**Owner:** Milan (solo founder · IslamicInfo.org network)
**Status:** LOCKED — the acceptance authority for this repo
**Governed by / references:** `CLAUDE-TravellyAI-v1.0.md` · `TRAVELLYAI_DESIGN.md` · `travellyai-brand/SKILL.md` · `TravellyAI-Master-Module-List-v1.0.md` · `API-SPEC.md` · `DECISIONS.md` · `QA-CHECKLIST.md`

> **Purpose.** "Done" is not "it renders." A unit of work is done only when it meets the gates below for its level. If a gate cannot be met, the gap is logged in `DECISIONS.md` and the work is **not** marked done. Each PRD's §10 (Definition of Done & Acceptance Criteria) inherits from this file.

---

## 0. Levels of Done

| Level | Applies to | Section |
|---|---|---|
| **L0 — Document Done** | A PRD, spec, or governance doc | §1 |
| **L1 — Page/Module Done** | A built `.html` page or module slice | §2–§9 |
| **L2 — Feature Done** | A submodule/feature (`TXX.N`) | §10 |
| **L3 — Release Done** | A version cut (v1.0 MVP, v1.x) | §11 |

A higher level is done only when every contained lower-level item is done.

---

## 1. L0 — Document / PRD Done

A PRD or spec is done when:

- [ ] Filename follows the convention (`T<NN>-<Module>-PRD-v1.0.md`, etc. — `CLAUDE §4`).
- [ ] Contains **all 11 PRD sections in order** (`CLAUDE §9`): Overview · Goals & Metrics · User Stories · Functional Requirements · UX & UI Spec · Data Model & API · AI Behavior & Prompts · Edge Cases & Errors · Dependencies · DoD & Acceptance · Open Questions.
- [ ] Every Functional Requirement is numbered (`FR-T<NN>-NN`) and **testable** (states an observable outcome).
- [ ] UX & UI section binds to `TRAVELLYAI_DESIGN.md` tokens/components — no free-floating styling.
- [ ] AI Behavior section specifies the output schema, badging, and confidence/provenance.
- [ ] Open questions / deferrals are mirrored into `DECISIONS.md`.
- [ ] Ends with the bash self-review (see §12) and it passes.

---

## 2. L1 — Universal Page/Module Gates (apply to EVERY page)

- [ ] Renders on `localhost:3000` (`npx serve . -p 3000`) with **zero console errors / warnings**.
- [ ] Passes in **both** `[data-theme="dark"]` and `[data-theme="light"]`.
- [ ] Responsive and correct at **mobile (≤480) / tablet (768) / desktop (≥1024)** — no overflow, no broken grids, no clipped text.
- [ ] Edited via **`str_replace`** patches, not full-page regeneration (`CLAUDE §5`).
- [ ] No forbidden patterns present (`CLAUDE §12`).
- [ ] All internal links resolve; nav order matches the locked Navigation Map.
- [ ] No placeholder/lorem text, no dead buttons, no "TODO" left in shipped markup.

---

## 3. Design-System Compliance (from TRAVELLYAI_DESIGN.md)

- [ ] **Three fonts only** — Cormorant Garamond (headings/names), Inter (UI/body), JetBrains Mono (all numerics: prices, times, durations, distances, coordinates, confidence).
- [ ] Brand teal **`#00696E`** + gold **`#C5A059`** intact; terracotta/sage used as accents only (never primary surface or body text). *(Teal value pending D-003 confirmation — see DECISIONS.md.)*
- [ ] **`0.5px` hairline** borders (not `1px`); radii ladder (8/12/18/24/pill) respected.
- [ ] Shadows are deep teal-ink (`rgba(0,42,44,…)`) or teal glow — **never grey/black**.
- [ ] Glassmorphism tier matches the zone (heavy/deep/light) and has a solid `background` fallback.
- [ ] **No shimmer / sheen sweep** anywhere (hard ban).
- [ ] Hover = subtle lift + shadow/border warm-up only.
- [ ] AI orbs/avatars use the tri-stop teal→gold gradient + glow.
- [ ] Card families, buttons, and icon tiles match the mockup's shipped classes (not renamed).

---

## 4. House-Rules Compliance (CLAUDE §6)

- [ ] **Urgency/persuasion copy is allowed** and, where shown, reflects **real signals** (real price/availability) — no fabricated scarcity.
- [ ] AI-generated content carries the **AI badge + confidence + provenance**.
- [ ] Halal/HCS data is **source-grounded and cited** — no invented venues, certifications, distances, prices, or hours.
- [ ] Ritual/fiqh content is **opinion-tagged + scholar-routed** — **no fatwa language**.
- [ ] Affiliate links are **labeled**, and the permanent "show all options incl. non-affiliate" toggle is present.
- [ ] Privacy doctrine honored (data minimization; no continuous tracking).

---

## 5. AI / Claude Integration Done

- [ ] Planner returns **JSON matching `API-SPEC.md`**; page renders from JSON (no prose parsing hacks).
- [ ] Refinements are **JSON patches** with a reported cost delta — not full regen.
- [ ] The **T01 constraint vector** (halal strictness, prayer, dietary, accessibility, budget) is passed on every planning call; enabled hard-constraints (T08/T09) are enforced.
- [ ] **Loading/streaming, retry, and error fallback** exist for every AI call — no dead spinner.
- [ ] The **Claude API key is server-side** (serverless proxy); the page never calls `api.anthropic.com` directly or exposes a key.

---

## 6. Data Done

- [ ] Halal data conforms to the `/data/cities/*.json` schema; each venue carries source provenance.
- [ ] No scraping of OTA/airline sites; only official affiliate / documented APIs.
- [ ] Time-sensitive data (prices, hours, prayer times) shows a **freshness timestamp**.
- [ ] No secrets, tokens, or service-role keys in the repo or client; Supabase anon key only client-side, RLS policies in place on `trips`.

---

## 7. Near Me / Geolocation Done (T25, CLAUDE §8.1)

- [ ] Location via browser **Geolocation API, one-shot** (`getCurrentPosition`) on tap — **no** `watchPosition`/continuous tracking.
- [ ] **Permission-denied fallback** works (manual area/city input); the feature is usable without location.
- [ ] Served over **HTTPS**; no lat/lng in URLs or persisted server-side.
- [ ] MVP uses the **free data layer** (OSM Overpass + halal `/data` + MosqueFinder.net); Google Places not called in v1.0 (D-007).

---

## 8. Accessibility Done

- [ ] WCAG **AA** contrast (ink on light surfaces; white on teal-700+/gold-700; avoid gold-500 body text on white).
- [ ] Full **keyboard navigation**; visible focus states; logical tab order.
- [ ] Semantic HTML + ARIA where needed; images have alt text; form inputs have labels.
- [ ] **`prefers-reduced-motion: reduce`** disables pulses/blink/hover transforms.
- [ ] Touch targets **≥ 40px**; map controls and bottom nav usable one-handed.

---

## 9. Performance & Security Done

- [ ] **Lighthouse ≥ 90** (Performance, Accessibility, Best Practices) on landing, planner, workspace.
- [ ] No render-blocking bloat; fonts loaded once via CDN; images sized/lazy where appropriate.
- [ ] No mixed content; all third-party calls over HTTPS.
- [ ] No secrets committed; `.gitignore` covers env/proxy files (`CLAUDE §14`).

---

## 10. L2 — Feature (Submodule) Done

A feature `TXX.N` is done when:

- [ ] Every linked **Functional Requirement** in its PRD passes (manually verified).
- [ ] All universal gates (§2) and the relevant domain gates (§3–§9) pass for the surfaces it touches.
- [ ] Edge cases from the PRD §8 are handled (empty, offline, failure, conflict, permission-denied).
- [ ] Cross-module handoffs work (e.g., T25 → T08 HCS badge overlay; T25 → T09 prayer nudge).
- [ ] Committed with a single-purpose message `T<NN>: <summary>` (`CLAUDE §14`).

---

## 11. L3 — Release Done (version cut)

A version (e.g., v1.0 MVP) is done when:

- [ ] Every module in scope for that version (per Master Module List §5) is L2-done.
- [ ] Full pass of `QA-CHECKLIST.md` across all pages, both themes, all breakpoints.
- [ ] Auth + saved trips work end-to-end (Supabase, RLS verified) where in scope.
- [ ] The core happy path works on a real device (plan a trip → save → reopen; Near Me → results).
- [ ] No open **blocker** in `DECISIONS.md` (e.g., D-003 teal must be resolved before final design lock).
- [ ] Deployed to GitHub Pages on custom domain with SSL; smoke-tested live.
- [ ] `LAUNCH-CHECKLIST.md` (SEO/meta, favicon, 404, analytics-if-any, legal/privacy pages) complete.

---

## 12. Self-Review bash snippet (run before marking L0/L1 done)

```bash
# PRD structure + forbidden-pattern guard (adjust FILE)
FILE="docs/prd/T02-AI-Trip-Planner-PRD-v1.0.md"

echo "== 11 PRD sections =="
for s in "Overview" "Goals" "User Stories" "Functional Requirements" \
         "UX" "Data Model" "AI Behavior" "Edge Cases" "Dependencies" \
         "Definition of Done" "Open Questions"; do
  grep -qi "$s" "$FILE" && echo "ok: $s" || echo "MISSING: $s"
done

echo "== forbidden patterns (should be empty) =="
grep -niE "shimmer|::after .*sweep|fatwa|TODO|lorem|api[_-]?key" "$FILE"

echo "== fonts guard (pages) — only 3 families allowed =="
grep -roiE "font-family:[^;]+" src/ | grep -viE "Cormorant|Inter|JetBrains" || echo "ok: only 3 fonts"
```

---

## 13. The one-line test

> **Would Milan ship this to a paying traveler, in both themes, on a phone, with the AI badges honest and the halal data sourced — without a follow-up fix?** If not, it isn't done.

*End of document — DEFINITION-OF-DONE.md · LOCKED.*
