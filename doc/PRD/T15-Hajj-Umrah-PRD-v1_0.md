# T15 · Hajj & Umrah Suite — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | T15 |
| Page | `umrah.html` (reached via Halal Mode · Discover · footer Hub — not forced) |
| Companion Tech Spec | `T15-Hajj-Umrah-Tech-Spec-v1.0.md` (refreshes the prior flagship spec) |
| Companion Functional | `T15-Hajj-Umrah-Functional-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 → 🔵 ⭐ |
| Date | 2026-06-18 |
| Layer | Layer 4 · Halal Core (consumer) |
| Locked sources | CLAUDE.md · POSITIONING v1.0 · DECISIONS D-011 · HalalCore · T01/T02/T04/T09 · TRAVELLYAI_DESIGN §11.3 · DEFINITION-OF-DONE.md |

> *Canonical positioning (quote verbatim, POSITIONING v1.0):*
> **TravellyAI is an AI travel-intelligence platform that helps anyone plan, price, predict, and book better trips from one intelligent workspace. Users set their preferences, describe a dream journey in plain language, and TravellyAI compares live travel data across providers in real time — surfacing true total cost, price trends, and when to book, all grounded in real market data. For travelers who want it, an optional Halal Mode adds halal-aware scoring, prayer-friendly scheduling, and a dedicated Hajj & Umrah suite — off by default, and never required to get full value from the platform.**

> **Reframed.** T15 is the **opt-in** Hajj & Umrah suite — a deep specialty for travelers who want it, reached via Halal Mode, Discover, and the footer Hub (no desktop top-nav slot, D-011). It is *not* the product's identity. Within the suite, contextual/devotional language is appropriate (TRAVELLYAI_DESIGN §11.3) — still calm and guiding, never preachy, never fatwa or madhab framing.

---

## 1. Overview & Purpose

T15 is the end-to-end **Hajj & Umrah** companion: a **14-step ritual journey** with checklists, curated guidance, progress tracking, Haramain prayer/Qibla context, and package pricing. v0 ships the journey structure + core guidance; v1.x adds group coordination, Nusuk/Rawdah slot monitoring, Haramain transfers, and accessibility routing.

Its defining rule is **authenticity**: all ritual/manasik content is **curated, sourced, scholar-reviewed** — never AI-generated. Guidance is presented as a *scholarly position* with a "consult your scholar" note and sources, never as a ruling or fatwa, and with **no madhab framing** (Halal Core inheritance).

## 2. Goals & Success Metrics

| Goal | Metric | Target (v0) |
|---|---|---|
| Authentic content | Ritual content that is AI-generated | 0 (curated only) |
| Sourced guidance | Guidance blocks with `tag:opinion` + consult_note + ≥1 source | 100% |
| Opt-in placement | Forced on general users | 0 (reached via opt-in entry points) |
| Useful journey | 14-step journey trackable end-to-end | yes |
| Grounded pricing | Package cost via T04 (no fabricated prices) | 100% |

## 3. User Stories & Personas

- **First-time pilgrim (Fatima):** "Guide me step by step, with what to do and a checklist — and tell me to confirm with my own scholar."
- **Returning pilgrim (Omar):** "Track my progress and show Haramain prayer times + Qibla."
- **Planner (Bilal):** "Price an Umrah package honestly and keep it in my workspace."
- **General user:** never sees this forced — it's there when they want it.

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-T15-01 | T15 MUST render a **14-step ritual journey** (Umrah/Hajj) from curated `steps.json` with per-step checklist + guidance. |
| FR-T15-02 | All ritual/manasik content MUST be **curated, sourced, scholar-reviewed** — **never AI-generated or edited at runtime**. |
| FR-T15-03 | Every guidance block MUST carry `tag:"opinion"`, a "consult your scholar" note, and ≥1 `source`; any du'a MUST carry a source (CI authenticity gate). |
| FR-T15-04 | T15 MUST track per-pilgrim **progress** (signed-in → Supabase RLS; guest → localStorage), with `complete`/`current`/`pending` step states. |
| FR-T15-05 | T15 MUST show Haramain **prayer times + Qibla** via **Halal Core** (Umm al-Qura method) — never a guessed time. |
| FR-T15-06 | T15 MUST price an Umrah/Hajj **package** via **T04** (display currency, provenance-tagged); it MUST NOT fabricate prices. |
| FR-T15-07 | T15 MUST contain **no fatwa language and no madhab framing** anywhere (grep gate). |
| FR-T15-08 | T15 MUST be reached via **opt-in entry points** (Halal Mode, Discover, footer Hub) — **no desktop top-nav slot** in v1.0 (D-011). |
| FR-T15-09 | Devotional/contextual Arabic terms (gold italic serif, ﷺ for the Prophet's name) are **allowed here** (DESIGN §11.3) — calm, optional, never preachy. |
| FR-T15-10 | T15 MUST read prayer/Qibla/fasting from Halal Core and packaging from T04/T02 — it MUST NOT reimplement that logic. |
| FR-T15-11 | v0 scope = journey + guidance + progress + Haramain context + package pricing; v1.x = group, Nusuk/Rawdah, HSR/transfers, accessibility routing (clearly deferred). |
| FR-T15-12 | T15 MUST degrade gracefully: missing content/timings → honest states, never an invented step or time. |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN §11.3)

`umrah.html` — **night-sky hero** (teal-900→teal-700, gold star field, Kaaba/mosque SVG, gold gradient-italic headline) with countdown/plan/nights pills (gold `pulse` dot); a **14-step timeline** (gold→teal spine; node states complete=filled gold, current=`pulse-gold`, pending) with step cards (serif title + Arabic, checklist, guidance carrying the "scholarly position · consult your scholar" tag + source links); a Haramain prayer/Qibla widget (mono countdown); "things to know" cards; package pricing (mono, T04). Pulse-gold disabled under reduced-motion. This is the sanctioned devotional zone.

## 6. Data Model & API Integration

- **Content:** `/data/hajj/steps.json` — curated, scholar-reviewed; each step: id, title (en + Arabic), checklist, guidance{tag:"opinion", consult_note, sources[]}.
- **Prayer/Qibla:** Halal Core `getTimings()` (Umm al-Qura) + `getQibla()`.
- **Progress:** Supabase `hajj_progress` (RLS) signed-in; localStorage guest.
- **Pricing:** T04 package normalization; T02 may structure the surrounding trip.
- **Validation:** `validate-hajj.mjs` fails CI on any guidance lacking tag/consult_note/source, any du'a lacking a source, or any fatwa/madhab token.

## 7. AI Behavior & Prompts

**No AI generates ritual content — ever.** The authenticity gate is the moat: manasik steps, guidance, and du'a are curated/sourced/scholar-reviewed static content, served verbatim with their opinion tag + sources. AI may help *plan the surrounding trip* (T02) or price it (T04), but never produces or rephrases ritual guidance at runtime.

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| Content missing for a step | Show what exists + "more guidance coming"; never invent a step. |
| Haramain timings unavailable | No countdown; never a guessed time. |
| Guest (not signed in) | Progress in localStorage; offer sign-in to sync. |
| Package price unavailable | "price unavailable" (T04); never fabricated. |
| General user lands here | Welcomed, not forced; clear it's an optional suite. |

## 9. Dependencies & Cross-Module Links

- **Depends on:** Halal Core (prayer/Qibla), T01 (Halal Mode entry), T02 (surrounding trip), T04 (package pricing), T09 (reuses prayer widget).
- **Consumed by:** the pilgrim (destination surface); Discover links into it.
- **Boundary:** T15 curates + arranges the journey; it never computes prayer times, prices, or generates ritual content.

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0:** 11 sections; FRs testable; canonical paragraph; authenticity gate explicit; no fatwa/madhab; opt-in placement; open questions mirrored.
- **L1:** 14-step journey from curated JSON; `validate-hajj.mjs` passes; progress (Supabase/localStorage); Haramain prayer/Qibla via Halal Core; package price via T04; reached via opt-in entry points (no top-nav); devotional zone styling; reduced-motion; design + a11y gates.

## 11. Open Questions & Decisions Log

| ID | Question | Status |
|---|---|---|
| OQ-T15-1 | **Scholar source set** for Umrah/Hajj ritual content (shared with OQ-HC-3). | Open — lock named, reviewable sources before authoring. |
| OQ-T15-2 | Canonical **14-step** list (Umrah vs Hajj variants). | Open — finalize `steps.json`. |
| OQ-T15-3 | v1.x order: group vs Nusuk/Rawdah first. | Open. |

> Locked inheritances: authenticity gate (no AI ritual content; sourced/opinion-tagged), no fatwa/madhab, opt-in placement (D-011), devotional zone (DESIGN §11.3).

---

### Self-review
```bash
FILE="docs/prd/T15-Hajj-Umrah-PRD-v1.0.md"
grep -qi "plan, price, predict, and book" "$FILE" && echo "ok: canonical para"
grep -qi "never AI-generated\|never be AI\|curated" "$FILE" && echo "ok: authenticity gate"
grep -qi "opt-in" "$FILE" && echo "ok: opt-in placement"
grep -niE "fatwa|madhab" "$FILE"   # only the forbidding rule should match
grep -cE "FR-T15-[0-9]{2}" "$FILE" # expect 12
```
