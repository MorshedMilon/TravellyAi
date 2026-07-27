# T15 · Hajj & Umrah Flagship — PRD v1.0

| Field | Value |
|---|---|
| Module ID | T15 |
| Companion spec | `T15-Hajj-Umrah-Flagship-Tech-Spec-v1.0.md` (exists) |
| Route | `umrah.html` (`IA-Map §2`) |
| Pillar / Phase / Status | Faith flagship / Phase 1 / 🟢 **v0** → 🔵 v1.x |
| Date | 2026-06-16 |
| Locked sources | `CLAUDE §6.1/§12.8/§12.9` (no fatwa, no invented facts) · `API-SPEC §3` (aladhan, Umm al-Qura) / `§7` (progress) · `TRAVELLYAI_DESIGN.md` (Hajj surfaces) · `DEFINITION-OF-DONE.md` · `Master Module List §T15` (T15.1–T15.10) · **`T15 Tech-Spec` (content model, authenticity gate — authoritative for "how")** · `T09` (prayer/Qibla reuse) · `DECISIONS.md` |

> **What/why** here; the **how** (content schema, integrity gate, rendering) is in the existing Tech Spec — this PRD aligns to it. T15 is the **faith flagship**: a calm, sourced, scholar-respectful guided journey. **No ritual content is AI-generated** (`CLAUDE §12`).

**Provenance tags:** **[content]** = curated, sourced, scholar-reviewed JSON; **[resolve]** = §11. The **authenticity gate** is the heart of the module.

---

## 1. Overview & Purpose

The **Hajj & Umrah Flagship** guides a pilgrim through the journey as a **14-step ritual timeline** with checklists, "before you go" essentials, and **manasik guidance** framed as recognized scholarly positions with "consult your local scholar." All ritual content is **curated, sourced, scholar-reviewed** — **never model-generated**. It reuses the **T09** prayer/Qibla widget (forced **Umm al-Qura** for the Haramain).

It is **🟢 v0**: the 14-step timeline (T15.1), checklists + essentials (T15.2), and manasik guidance (T15.3) ship. Budget template, audio, Nusuk/Rawdah monitoring, HSR, group coordination, and accessibility routing are **v1.x**.

**Submodules** (`Master Module List §T15`): T15.1 14-step ritual timeline · T15.2 Checklists + essentials · T15.3 Manasik guidance (opinion-tagged) · T15.4 Budget template + Haramain hotel distance (**v1.x**) · T15.5 Talbiyah/du'a audio (**v1.x**) · T15.6 Nusuk/Rawdah monitoring (**v1.x**) · T15.7 Haramain HSR + transfers (**v1.x**) · T15.8 Group/family coordination (**v1.x**) · T15.9 Elderly-pace/wheelchair routing (**v1.x**) · T15.10 Madinah/Taif extensions + heat protocols (**v1.x**).

---

## 2. Goals & Success Metrics

| # | Goal | Metric | Target |
|---|---|---|---|
| G1 | Authentic content | every guidance block is opinion-tagged + scholar-routed + sourced | 100% |
| G2 | Never a ruling | **no fatwa language** anywhere | 0 violations |
| G3 | Clear journey | the 14 steps render in order with checklists + essentials | complete |
| G4 | Progress that sticks | step progress saves (signed in) / locally (guest), lossless | 100% |
| G5 | Haramain context | prayer/Qibla widget shows Umm al-Qura times for Makkah/Madinah | 100% |

---

## 3. User Stories & Personas

- *As a first-time pilgrim,* I follow the steps from e-Visa → ihram → Tawaf → Sa'i → Madinah, each with a plain-language explanation and a checklist.
- *As a careful believer,* guidance is shown as a recognized position with a source and "consult your local scholar" — never as a ruling.
- *As Aisha,* I see the practical essentials (SIM, heat, SAR cash, Rawdah windows) before I go.
- *As any pilgrim,* my progress is remembered so I can pick up where I left off.

---

## 4. Functional Requirements

Testable, numbered `FR-T15-NN`. (Content schema + integrity gate are owned by the Tech Spec.)

| FR | Requirement (observable outcome) | Sub |
|---|---|---|
| FR-T15-01 | `umrah.html` renders the **14-step ritual timeline** in order from `/data/hajj/steps.json` (e-Visa → ihram → Tawaf → Sa'i → Madinah). | T15.1 |
| FR-T15-02 | Each step shows a **checklist** and the page surfaces **"before you go" essentials** (STC SIM, heat, SAR cash, Rawdah windows) from `essentials.json`. | T15.2 |
| FR-T15-03 | **Manasik guidance** renders with `tag:"opinion"`, a **`consult_note`**, and **≥1 `source`** per block. | T15.3 |
| FR-T15-04 | **No fatwa/ruling language** anywhere; guidance is framed as recognized scholarly position(s) (`CLAUDE §12.8`). | T15.3 |
| FR-T15-05 | **No ritual content is AI-generated or edited at runtime** — all curated JSON (`CLAUDE §12`). | all |
| FR-T15-06 | A **validator** (`scripts/validate-hajj.mjs`) fails CI if any guidance lacks opinion-tag + consult_note + source (the **authenticity gate**). | T15.3 |
| FR-T15-07 | Arabic step titles / du'a render **RTL** in the serif/Amiri face; transliteration + translation present. | T15.1 |
| FR-T15-08 | **Step progress** persists: Supabase `hajj_progress` (signed in, RLS own-row) / `localStorage` (guest); reopen restores state. | T15.1 |
| FR-T15-09 | The **current** step (first non-complete) is visually distinguished (pulse, disabled under reduced-motion). | T15.1 |
| FR-T15-10 | The **prayer/Qibla widget** (T09) is reused with **Umm al-Qura** forced for Makkah/Madinah. | T15.1 |
| FR-T15-11 | Religious text (du'a/Talbiyah) is reproduced from **properly attributed, licensed sources** with a per-entry `source`. | T15.5 |
| FR-T15-12 | aladhan failure → **cached/known Makkah times**; the timeline is never blocked. | T15.1 |
| FR-T15-13 | **Budget template + Haramain hotel distance** (T15.4) is **v1.x**, flagged not faked. | T15.4 |
| FR-T15-14 | **Audio** (Talbiyah/du'a) is **v1.x** (text always available as the fallback); licensing confirmed before ship. | T15.5 |
| FR-T15-15 | Hero/timeline/step cards pass **both themes**, **no shimmer**, reduced-motion honored. | all |
| FR-T15-16 | Hajj-specific facts (distances, visa/heat/cash details) are **sourced, never invented** (`CLAUDE §12.9`). | T15.2 |

---

## 5. UX & UI Specification

Binds to `TRAVELLYAI_DESIGN.md` (Hajj surfaces). **Hero:** night-sky gradient, gold star field, Kaaba/mosque SVG, gold gradient-italic headline, countdown/plan/nights pills (gold pill pulse dot). **Timeline:** gold→teal spine; nodes `complete` (filled gold) / `current` (pulse, reduced-motion disables) / `pending`. **Step card:** serif title (+ Arabic), checklist, guidance with the "scholarly position · consult your scholar" tag + source links. **Du'a:** Arabic (RTL) + translit + translation + optional audio (v1.x). No shimmer; both themes; calm, guiding tone throughout.

---

## 6. Data Model & API Integration

### 6.1 Content (per Tech-Spec §2/§3)
- `/data/hajj/steps.json` — canonical step model (`id`, `order`, titles, summary, checklist, `guidance{ text, positions[], tag:"opinion", consult_note, source }`, location, du'a keys, state). `/data/hajj/essentials.json` — checklists/essentials. `/data/hajj/duas.json` (+ `/assets/audio/*`, v1.x) — Talbiyah/du'a with `source`.
- **Integrity rule:** every guidance block requires opinion-tag + consult_note + ≥1 source; every du'a requires a source — enforced by the validator (FR-T15-06).

### 6.2 Progress (`API-SPEC §7`)
- `hajj_progress { user_id, journey, step_states, updated_at }` (RLS own-row) / guest `localStorage` `tai-hajj-progress`.

### 6.3 Prayer/Qibla (T09 + `API-SPEC §3`)
- Reuse the T09 widget; **Umm al-Qura** method for the Haramain; cache timings per day; show next prayer + Qibla.

---

## 7. AI Behavior & Prompts

**T15 uses no generative AI for ritual content** — by rule (`CLAUDE §12`). The journey is curated JSON, scholar-reviewed. AI may *later* assist with surrounding logistics (budget, transfers) in v1.x, never with manasik/ritual guidance. This prohibition is a hard acceptance criterion, not a preference.

---

## 8. Edge Cases & Error States

| Case | Behavior |
|---|---|
| aladhan down | Cached/known Makkah times; never block. |
| Guidance missing tag/source | Validator fails CI (FR-T15-06) — never ships. |
| Audio missing/unlicensed | Text fallback; audio is v1.x (FR-T15-14). |
| Guest progress | `localStorage`; merges to `hajj_progress` on sign-in. |
| Hijri/season ambiguity | Show sourced guidance; don't fabricate dates (OQ-T15-4). |
| Hajj vs Umrah | Correct step set per `journey` (OQ-T15-2 finalizes the canonical list). |

---

## 9. Dependencies & Cross-Module Links

**Upstream:** curated content + validator; **T09** (prayer/Qibla widget, Umm al-Qura); Supabase `hajj_progress`; design Hajj surfaces; ecosystem synergy w/ QuranlyAI (audio, v1.x). **Downstream / v1.x:** budget template (T15.4), audio (T15.5), Nusuk/Rawdah monitoring (T15.6), HSR/transfers (T15.7), group/family → ties to T17 (T15.8), accessibility routing (T15.9), extensions/heat protocols (T15.10). **Route & nav:** `umrah.html`, public, the footer's `[Hub]` emphasis.

---

## 10. Definition of Done & Acceptance Criteria

Inherits `DEFINITION-OF-DONE.md`. T15 v0 is done when all FRs pass and:

- [ ] **Authenticity gate (the moat):** validator blocks any guidance lacking opinion-tag + consult_note + source, and any du'a lacking a source; CI green before deploy.
- [ ] **No fatwa:** grep gate clean; guidance framed as scholarly position + consult-your-scholar (`DoD §12`).
- [ ] **No fabrication:** distances/visa/heat/cash facts sourced (`CLAUDE §12.9`); no AI-generated ritual content.
- [ ] **Progress:** save→reopen lossless (signed in + guest).
- [ ] **Reuse:** T09 prayer/Qibla widget (Umm al-Qura) reused, not reimplemented.
- [ ] **Design:** Hajj hero/timeline/cards bound to tokens; Arabic RTL/Amiri; no shimmer; both themes; reduced-motion.

---

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

- **OQ-T15-1 — Source/scholar reference set [resolve].** Lock the trusted sources (e.g. sunnah.com doctrine) and the scholar-review sign-off in DECISIONS before content build.
- **OQ-T15-2 — Canonical step list [resolve].** Finalize the 14-step Umrah list (and the Hajj variant) in `steps.json`.
- **OQ-T15-3 — Audio licensing (v1.x).** Confirm Talbiyah/du'a audio licensing before shipping audio; text-only until then.
- **OQ-T15-4 — Hijri date + moon-sighting policy.** Choose the Hijri source and how seasonal/Hajj-window dates are presented (sourced, not fabricated).
- **OQ-T15-5 — Budget template scope (v1.x, T15.4).** Define per-person template + Haramain hotel distance/walking-time data source for when it lands.

---

### Self-review
```bash
FILE="docs/prd/T15-Hajj-Umrah-Flagship-PRD-v1.0.md"
echo "== 11 sections =="; for s in "Overview" "Goals" "User Stories" "Functional Requirements" "UX" "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do grep -qi "$s" "$FILE" && echo "ok: $s" || echo "MISSING: $s"; done
echo "== FR count =="; grep -oE "FR-T15-[0-9]+" "$FILE" | sort -u | wc -l
echo "== moat =="; grep -qi "opinion" "$FILE" && echo "ok: opinion-tag"; grep -qi "consult" "$FILE" && echo "ok: scholar-routing"; grep -qi "validate-hajj" "$FILE" && echo "ok: authenticity gate"; grep -qiE "no ritual content is AI-generated|never model-generated|no.*AI-generated ritual" "$FILE" && echo "ok: no-AI-ritual"; grep -qi "Umm al-Qura" "$FILE" && echo "ok: Haramain method"
echo "== forbidden: shimmer/lorem only as ban =="; grep -niE "shimmer| TODO|lorem" "$FILE"; echo "(fatwa appears only as the *no fatwa* rule)"; grep -ni "fatwa" "$FILE"
```
