# T16 · Heritage Circuits & Discover — PRD v1.0

| Field | Value |
|---|---|
| Module ID | T16 |
| Companion spec | `T16-Heritage-Circuits-Discover-Tech-Spec-v1.0.md` |
| Route | `discover.html` (`IA-Map §2`) |
| Pillar / Phase / Status | P7 (heritage) / Module = 🟣 Phase 3 Vision · **Discover v0 ships in v1.0 MVP** (`CLAUDE §10`) |
| Date | 2026-06-16 |
| Locked sources | `CLAUDE §6.1/§8/§10/§12.9` · `API-SPEC §2` (planner handoff) · `TRAVELLYAI_DESIGN.md §10` · `DEFINITION-OF-DONE.md` · `Master Module List §T16` (T16.1–T16.7) · `T02 PRD` (handoff target) · `T08 Tech-Spec §7` (HCS tags) · `IA-Map §6/§7` · `DECISIONS.md` (proposed D-009) · `index.html` (`#featured` `.trip-*` markup) |

> **What/why** here; **how** in the companion Tech Spec. The full **Heritage Circuits** module is Phase-3 Vision, but a **Discover v0** ships in the v1.0 MVP because `discover.html` is one of the nine MVP pages (`CLAUDE §10`) — exactly the T25-style split (a Vision module with a v0 in MVP, mirroring `D-005`). This PRD scopes that v0 and stubs the Vision layer.

**Provenance tags:** **[mockup]** = shipped `.trip-*`/`#featured` in `index.html` (reuse, never rename); **[live]** = built from families; **[resolve]** = §11.

---

## 1. Overview & Purpose

**Discover** is the inspiration surface — curated **destination cards** with halal-friendly context that a traveler can browse and turn into a plan with **one tap** ("Plan this" → planner). **v0** is cards + the planner handoff; the richer **story-first heritage circuits** (Andalusia, Ottoman, Silk Road, …), narrated audio, seasonal intelligence, and the personalized **feed** are the Vision-phase build.

**MVP v0 (ships now):** T16.1 destination cards · T16.6 one-tap planner handoff.
**Vision (deferred):** T16.2 guided circuits · T16.3 per-circuit verified masjids/dining/sites · T16.4 narrated audio (AR-ready → T19) · T16.5 seasonal intelligence (Ramadan-in-destination, Eid) · T16.7 content-feed source for the Discovery Feed (T24).

---

## 2. Goals & Success Metrics

| # | Goal | Metric | Target |
|---|---|---|---|
| G1 | Inspire → act | "Plan this" opens the planner with a prefilled brief | 100% |
| G2 | Honest cards | card facts/tags are **curated/sourced**, never invented; prices shown as ranges/estimates labeled as such | 100% |
| G3 | Trust on cards | halal-friendly tags reflect **T08-sourced** data, never fabricated | 100% |
| G4 | Reuse the look | cards use the shipped `.trip-*` family, not new styling | 100% |
| G5 | Works everywhere | grid + cards pass both themes, responsive | both pass |

---

## 3. User Stories & Personas

Personas carry over (Aisha, Marcus, the Khan family, Riya) + **the values-driven traveler**.

- *As Riya,* I browse Discover, see a destination I like, tap **"Plan this,"** and land in the planner with the trip pre-described.
- *As the values-driven traveler,* a card's halal-friendly tag is real (sourced from T08), not marketing.
- *As Marcus,* I favorite a few destinations to come back to.
- *As any traveler,* prices on cards are clearly **estimates/ranges**, not fake precise fares.

---

## 4. Functional Requirements

Testable, numbered `FR-T16-NN`.

| FR | Requirement (observable outcome) | Sub |
|---|---|---|
| FR-T16-01 | `discover.html` renders a **grid of destination cards** using the shipped `.trips-grid` / `.trip-card` / `.trip-image` / `.trip-image-title` / `.trip-tag(.gold)` / `.trip-tag-row` / `.trip-price` / `.trip-byline` / `.trip-cta` / `.trip-foot` family **[mockup]**. | T16.1 |
| FR-T16-02 | Each card shows destination, a short editorial line, **halal-friendly tag(s)**, an estimate/range price (mono), and a rating where present. | T16.1 |
| FR-T16-03 | Card data is **curated/sourced** — no invented places, facts, certifications, or precise fabricated prices (`CLAUDE §12.9`). | T16.1 |
| FR-T16-04 | Halal-friendly tags / any HCS chip come from **T08** (`hcs.js`); unverified → neutral chip, **never a fabricated score**. | T16.3 / T08 |
| FR-T16-05 | **"Plan this"** (`.trip-cta`) opens `planner.html` with a **prefilled planning brief** derived from the card (T16.6 → T02). | T16.6 |
| FR-T16-06 | A **favorite** control (`.trip-fav`) toggles and persists (profile signed in / local guest). | T16.1 |
| FR-T16-07 | A **"see all" / category** control (`.see-all`) lets the user browse more (filtered views: halal-friendly, budget, city guides per `IA-Map §8`). | T16.1 |
| FR-T16-08 | Prices/time-sensitive facts show a **freshness** note; nothing is presented as a live fare. | T16.1 |
| FR-T16-09 | **Guided heritage circuits (T16.2/T16.3)** are **Vision-deferred**, flagged not faked; v0 may show a "circuits coming" teaser, never fabricated circuit content. | T16.2 |
| FR-T16-10 | **Narrated audio (T16.4)** and **seasonal intelligence (T16.5)** are **Vision-deferred**. | T16.4/.5 |
| FR-T16-11 | Discover is a **content source** for the Discovery Feed (T24) later (T16.7) — the data shape anticipates it but the feed itself is deferred. | T16.7 |
| FR-T16-12 | Urgency/scarcity on cards, if any, reflects **real signals** only (D-001) — no fabricated "selling fast". | T16.1 |
| FR-T16-13 | Cards/grid pass **both themes**, keep the `ft-` footer, 3 fonts, mono numerics, `0.5px` hairlines, **no shimmer**. | all |
| FR-T16-14 | Empty/zero-results and image-load-failure states render gracefully (no dead UI). | T16.1 |
| FR-T16-15 | Ritual/fiqh references in any editorial copy are **opinion-tagged, never fatwa** (`CLAUDE §12.8`). | T16.3 |

---

## 5. UX & UI Specification

Binds to `TRAVELLYAI_DESIGN.md §10`; reuse the `#featured` `.trip-*` family from the mockup.

- **Section head:** `.section-head` (`.section-label` + `.section-title`) + `.see-all` control.
- **Card:** `.trip-card` → `.trip-image` (themed image tile) + `.trip-image-title`; body with `.trip-tag-row` (halal-friendly + gold tags), editorial `.trip-byline`, `.trip-price` (mono estimate/range), `.trip-foot` with rating + **`.trip-cta` "Plan this"** + `.trip-fav` favorite.
- **Trust surfaces:** halal tag/HCS sourced from T08 (FR-T16-04); prices labeled estimates; urgency only on real signals.
- **Vision teaser:** an optional, clearly-labeled "Heritage circuits coming" block — **no fabricated circuit content**.
- **States:** loading skeleton; empty; image-fail fallback. Both themes; no shimmer; `prefers-reduced-motion`; touch targets ≥ 40px.

---

## 6. Data Model & API Integration

### 6.1 Discover content (v0)
- Curated destination entries (static/curated JSON), e.g. `{ id, destination, country, blurb, tags[], price_estimate{min,max,currency}, rating?, image_key, source }`. **Sourced, non-fabricated**; prices are ranges labeled as estimates. Shape leaves room for the T24 feed (T16.7) without building it.

### 6.2 Planner handoff (T16.6 → T02)
- "Plan this" builds a **planning brief** from the card (destination + any tags/季节 context) and opens `planner.html` with it prefilled — the same entry T02 accepts from the hero. Brief only; **no PII/coords in the URL** (`CLAUDE §8`).

### 6.3 HCS & favorites
- Halal tags/HCS via `getVenueHCS()`/dataset from T08 — never synthesized. Favorites persist to the profile (signed in) / `localStorage` (guest), merged on sign-in.

---

## 7. AI Behavior & Prompts

Discover v0 has **no generative AI** — it presents curated cards and hands a **brief** to the planner (T02), which is where generation happens. The card→brief mapping is deterministic. Any future "circuits" narration (T16.4) is sourced content, not model-generated ritual/heritage claims. HCS shown is from T08, not modeled.

---

## 8. Edge Cases & Error States

| Case | Behavior |
|---|---|
| No results / empty category | Friendly empty state + browse suggestions. |
| Image fails to load | Graceful tile fallback; card still usable. |
| HCS tag absent | Neutral chip, no number (FR-T16-04). |
| "Plan this" with thin card data | Brief still opens the planner; planner asks for specifics. |
| Guest favorites | Local store; merges on sign-in. |
| Circuit/audio teaser tapped (v0) | "Coming soon" — never fabricated content (FR-T16-09/10). |

---

## 9. Dependencies & Cross-Module Links

**Upstream:** curated Discover content; **T08** (`hcs.js` halal tags); design `.trip-*` family + App Shell. **Downstream:** **T02** (one-tap "Plan this" brief, T16.6); **T24** Discovery Feed (Vision) consumes Discover content (T16.7); **T19** AR (Vision) builds on circuits audio (T16.4); ties to T17 social ("trips your friends took") at Vision. **Route & nav:** `discover.html`, public; nav label **Discover**; filtered views linked from the footer Travel column (`IA-Map §8`).

---

## 10. Definition of Done & Acceptance Criteria

Inherits `DEFINITION-OF-DONE.md`. Discover **v0** is done when all v0 FRs pass and:

- [ ] **L1 universal:** localhost:3000 zero console errors; both themes; responsive; `str_replace` edits; links resolve; no lorem/dead buttons.
- [ ] **House rules:** card data curated/sourced, **never invented**; prices labeled estimates; halal tags from T08, never faked; urgency only on real signals; fiqh refs opinion-tagged.
- [ ] **Handoff:** "Plan this" opens the planner with a correct prefilled brief (G1); no PII/coords in URL.
- [ ] **Reuse:** `.trip-*` shipped classes reused (not renamed).
- [ ] **Design:** 3 fonts; mono numerics; teal/gold; `0.5px` hairlines; **no shimmer**; both themes; reduced-motion; targets ≥ 40px.
- [ ] **Scope honesty:** circuits/audio/seasonal/feed are visibly **deferred**, not faked.

---

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

- **OQ-T16-1 — Scope split [resolve, propose D-009].** T16 is 🟣 Vision in the Master Module List, but `discover.html` is a v1.0 MVP page (`CLAUDE §10`). Log a DECISIONS entry (mirroring **D-005** for T25) that a **Discover v0 (T16.1 + T16.6) ships in MVP**; the rest is Vision. → *needs Milan's call.*
- **OQ-T16-2 — v0 card data source [resolve].** Where curated Discover entries come from (hand-picked list vs reuse of the landing `#featured` set) — must be **sourced, non-fabricated**. Confirm.
- **OQ-T16-3 — Filtered views.** Which categories ship in v0 (halal-friendly / budget / city guides per `IA-Map §8`) vs later.
- **OQ-T16-4 — Price display.** Confirm prices are **estimate ranges** in v0 (no live fares); align with T05's no-live-rate stance.
- **OQ-T16-5 — Circuits content (Vision).** Heritage circuit content (T16.2/T16.3) requires sourced research + (for any ritual/scholarly sites) the same opinion-tag/scholar doctrine as T15 — defer with that gate noted.

---

### Self-review
```bash
FILE="docs/prd/T16-Heritage-Circuits-Discover-PRD-v1.0.md"
echo "== 11 sections =="; for s in "Overview" "Goals" "User Stories" "Functional Requirements" "UX" "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do grep -qi "$s" "$FILE" && echo "ok: $s" || echo "MISSING: $s"; done
echo "== FR count =="; grep -oE "FR-T16-[0-9]+" "$FILE" | sort -u | wc -l
echo "== doctrine =="; grep -qi "trip-card" "$FILE" && echo "ok: reuse trip-* family"; grep -qiE "never invent|never fabricat|never synthes" "$FILE" && echo "ok: no-fabrication"; grep -qi "Plan this" "$FILE" && echo "ok: planner handoff"; grep -qi "D-005" "$FILE" && echo "ok: T25-style scope precedent"
echo "== forbidden (should be empty) =="; grep -niE "shimmer| TODO|lorem" "$FILE"
```
