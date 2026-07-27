# T08 · Halal Confidence Engine — PRD v1.0

| Field | Value |
|---|---|
| Module ID | T08 ⭐ |
| Companion spec | `T08-Halal-Confidence-Engine-Tech-Spec-v1.0.md` (exists) |
| Surfaces on | planner (T02), workspace (T03), compare (T05), Near Me (T25) — badge overlay |
| Pillar / Phase / Status | Halal intelligence (brand moat) / Phase 1 / 🟢 **v0** → 🔵 v1.x |
| Date | 2026-06-16 |
| Locked sources | `CLAUDE §6.1/§8/§12.9` (no invented facts) · `API-SPEC §7` (v1.x community) · `TRAVELLYAI_DESIGN.md §10` · `DEFINITION-OF-DONE.md` · `Master Module List §T08` (T08.1–T08.8) · **`T08 Tech-Spec` (formula, bands, schema — authoritative for "how")** · `DECISIONS.md` |

> **What/why** here; the **how** (formula, schema, code) is in the existing Tech Spec — this PRD aligns to it and does not restate the math. T08 is the **brand moat**: a verifiable, sourced halal-confidence score that the product never fabricates.

**Provenance tags:** **[data]** = curated, hand-verified seed; **[resolve]** = §11. The honesty gate is the heart of the module.

---

## 1. Overview & Purpose

The **Halal Confidence Engine** computes a transparent **HCS** for a venue from **sourced signals** and renders it as a badge with an expandable, cited breakdown. It is a **deterministic, client-side function over verified data** — **no AI, no fabrication**. v0 ships a curated dataset for the **5 launch cities** and the scoring/badge/breakdown UI; the community-review loop and city expansion are v1.x.

It is **🟢 v0**: composite score, badge + breakdown, per-signal source citation, the curated 5-city dataset, and the JSON schema all ship now.

**Submodules** (`Master Module List §T08`): T08.1 Composite score (food cert + alcohol + prayer + modesty + community) · T08.2 Badge + breakdown popover · T08.3 Source citation per signal · T08.4 Curated seed dataset (5 cities × ~30 venues) · T08.5 Data schema + JSON store · T08.6 Community correction loop (**v1.x**) · T08.7 Expansion to 50 cities (**v1.x**) · T08.8 Menu/ingredient assessment hook (consumed by T10.4, later).

---

## 2. Goals & Success Metrics

| # | Goal | Metric | Target |
|---|---|---|---|
| G1 | Never fabricate | a numeric score appears **only** when sourced coverage ≥ 0.60 (else "unverified") | 100% |
| G2 | Always cited | every non-unknown signal carries a `source` (URL or `internal:*`) | 100% |
| G3 | One implementation | T02/T05/T25 import the **same** `hcs.js` — no duplicate scoring | 100% |
| G4 | Legible trust | badge + breakdown show score, band, per-signal points, and sources | 100% |
| G5 | Launch coverage | 5 launch cities × ~30 hand-verified venues seeded | 5 cities |

---

## 3. User Stories & Personas

- *As the values-driven traveler,* I tap a hotel's HCS badge and see *why* it scored that way — food certification, alcohol policy, prayer access — each with a source I can check.
- *As Aisha,* when a venue isn't verified I see an honest **"unverified"** chip, not a made-up number.
- *As Marcus,* the same badge means the same thing on the planner, the workspace, and compare — it's consistent everywhere.

---

## 4. Functional Requirements

Testable, numbered `FR-T08-NN`. (Formula/threshold values are owned by the Tech Spec; FRs assert observable behavior.)

| FR | Requirement (observable outcome) | Sub |
|---|---|---|
| FR-T08-01 | HCS is computed by a **pure, deterministic** `computeHCS(signals)` over five weighted signals (food_cert, alcohol, prayer, modesty, community). | T08.1 |
| FR-T08-02 | A **numeric score is emitted only when sourced coverage ≥ COVERAGE_MIN (0.60)**; below it the venue is **`band:"unverified"`, `score:null`** — absence is never scored as "low". | T08.1 |
| FR-T08-03 | Bands map score→{high ≥ 80, moderate 55–79, low < 55}; partial coverage / low confidence **caps at moderate** (per Tech-Spec §4). | T08.1 |
| FR-T08-04 | The **badge** renders score + band cue (`teal-50` chip; unverified = neutral chip), mono numerics **[design]**. | T08.2 |
| FR-T08-05 | The **breakdown popover** shows each signal's label, value, **points** (mono), and **source link**, plus the "informational, not a ruling" line. | T08.2/T08.3 |
| FR-T08-06 | **Every non-unknown signal carries a `source`** (URL or `internal:*`); the dataset validator fails CI otherwise. | T08.3 |
| FR-T08-07 | v0 data lives in **`/data/cities/{slug}.json`** to the documented schema; loaded client-side and cached. | T08.4/T08.5 |
| FR-T08-08 | **5 launch cities × ~30 venues**, hand-verified, are seeded for launch. | T08.4 |
| FR-T08-09 | `getVenueHCS()` resolves a venue by `venue_id` **or** rounded `lat,lng` (for Near Me proximity). | T08.5 |
| FR-T08-10 | **T02 never synthesizes HCS** — the planner attaches sourced HCS post-return; venues absent from the dataset show "unverified". | T08.1 |
| FR-T08-11 | **T05/T25** render the same badge/breakdown by importing the same module — no forked logic. | T08.2 |
| FR-T08-12 | The breakdown frames HCS as **informational guidance, not a fatwa/ruling** (`CLAUDE §12.8`). | T08.2 |
| FR-T08-13 | A **validator** (`scripts/validate-hcs.mjs`) checks schema, source presence, and that no numeric score lacks coverage — the **integrity gate**, enforced in CI before deploy. | T08.5 |
| FR-T08-14 | Missing/oversized city fetch → all venues treated as **unverified**; the planner is **never blocked**. | T08.5 |
| FR-T08-15 | Badge/breakdown pass **both themes**, no shimmer, `prefers-reduced-motion`. | T08.2 |

---

## 5. UX & UI Specification

Binds to `TRAVELLYAI_DESIGN.md §10`. `renderBadge(hcs)` → teal-50 chip + mono score + band cue (unverified = neutral chip). `renderBreakdown(hcs)` → `glass-light` popover: per-signal label · value · `points` (mono) · source link · the "informational, not a ruling" line. No shimmer; `prefers-reduced-motion` respected; the breakdown is keyboard-reachable and dismissible.

---

## 6. Data Model & API Integration

### 6.1 Signal model (per Tech-Spec §2)
Five signals, each `{ value (enum), weight (fixed), confidence (0–1), source }`. Weights: food_cert 0.35 · alcohol 0.25 · prayer 0.15 · modesty 0.10 · community 0.15 (proposed defaults — lock in DECISIONS, OQ-T08-1).

### 6.2 Store (T08.5)
- v0: `/data/cities/{slug}.json`, fetched + cached, keyed by `venue_id` and rounded `lat,lng`. Validator gates integrity.
- v1.x: the `community` signal sources from Supabase `reviews` (`API-SPEC §7`); everything else stays static-first.

### 6.3 Consumption (T02/T05/T25)
`import { getVenueHCS } from '/assets/js/hcs.js'` → `{ score, band, signals, basis } | { band:'unverified', score:null }`. Single implementation; **planner must not synthesize** (FR-T08-10).

---

## 7. AI Behavior & Prompts

**T08 uses no AI.** Its only relationship to the planner is a **prohibition**: T02 must attach sourced HCS after the model returns and must **never invent** a score, certification, or venue fact (`CLAUDE §12.9`). The T08.8 menu/ingredient hook (later, consumed by T10.4) is the only future AI touchpoint and is out of v0.

---

## 8. Edge Cases & Error States

| Case | Behavior |
|---|---|
| Coverage < 0.60 | `unverified`, no number (G1). |
| Signal value `unknown` | Excluded from coverage; never penalized as "low". |
| Venue not in dataset | `getVenueHCS` → unverified. |
| City JSON missing/oversized | All venues unverified; planner unblocked (FR-T08-14). |
| Source missing on a scored signal | Validator fails CI (FR-T08-13). |
| Proximity lookup ambiguous | Match within the set radius (OQ-T08-3); else unverified. |

---

## 9. Dependencies & Cross-Module Links

**Upstream:** the curated dataset + validator; design badge/popover. **Downstream (consumers):** **T02** (stop enrichment), **T05** (compare cards), **T25** (Near Me overlay), and later **T03** workspace (renders attached HCS). **v1.x:** Supabase `reviews` (community), 50-city expansion, T08.8 menu decoder hook.

---

## 10. Definition of Done & Acceptance Criteria

Inherits `DEFINITION-OF-DONE.md`. T08 v0 is done when all FRs pass and:

- [ ] **Integrity gate (the moat):** validator blocks any numeric score without sourced coverage; every non-unknown signal cited; CI green before deploy (`DoD L3`).
- [ ] **Honesty:** unverified rule holds; no fabricated scores/facts anywhere (`CLAUDE §12.9`).
- [ ] **Reuse:** T02/T05/T25 import the same `hcs.js`.
- [ ] **Design:** badge/breakdown bound to tokens; mono numerics; no shimmer; both themes; reduced-motion.
- [ ] **Data:** 5 cities × ~30 venues seeded; schema-valid; sources present.
- [ ] **Resilience:** missing data never blocks the planner.

---

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

- **OQ-T08-1 — Final signal weights [resolve].** Confirm food 0.35 / alcohol 0.25 / prayer 0.15 / modesty 0.10 / community 0.15 → lock in DECISIONS.
- **OQ-T08-2 — Band thresholds [resolve].** Confirm high ≥ 80 / moderate 55–79 / low < 55 and the partial-coverage cap.
- **OQ-T08-3 — Proximity match radius.** Set the venue↔HCS lat/lng radius for Near Me (e.g. ~40 m).
- **OQ-T08-4 — Launch city list [resolve].** Confirm the 5 cities (proposed: Istanbul, Kuala Lumpur, Dubai, London, Toronto — `Build-Plan §C2`) before data collection.
- **OQ-T08-5 — Community recompute (v1.x).** When community moves to Supabase: recompute on read vs nightly job.

---

### Self-review
```bash
FILE="docs/prd/T08-Halal-Confidence-Engine-PRD-v1.0.md"
echo "== 11 sections =="; for s in "Overview" "Goals" "User Stories" "Functional Requirements" "UX" "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do grep -qi "$s" "$FILE" && echo "ok: $s" || echo "MISSING: $s"; done
echo "== FR count =="; grep -oE "FR-T08-[0-9]+" "$FILE" | sort -u | wc -l
echo "== moat =="; grep -qi "unverified" "$FILE" && echo "ok: unverified rule"; grep -qi "never synthesize\|never invent\|never fabricat" "$FILE" && echo "ok: no-fabrication"; grep -qi "validate-hcs" "$FILE" && echo "ok: integrity gate"; grep -qi "hcs.js" "$FILE" && echo "ok: shared module"
echo "== forbidden (should be empty) =="; grep -niE "shimmer| TODO|lorem" "$FILE"
```
