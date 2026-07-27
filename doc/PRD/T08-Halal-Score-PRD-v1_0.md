# T08 · Halal Score (Halal Trust Score) — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | T08 |
| Surfaces into | `compare.html`, `near-me.html`, `workspace.html`, planner candidate filtering (no own page) |
| Companion Tech Spec | `T08-Halal-Score-Tech-Spec-v1.0.md` (supersedes "Halal Confidence Engine" v1.0) |
| Companion Functional | `T08-Halal-Score-Functional-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 → 🔵 ⭐ |
| Date | 2026-06-18 |
| Layer | Layer 4 · Halal Core (consumer) |
| Locked sources | CLAUDE.md · POSITIONING v1.0 · Master Module List v1.3 · DECISIONS · HalalCore PRD/Tech-Spec · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md |

> *Canonical positioning (quote verbatim, POSITIONING v1.0):*
> **TravellyAI is an AI travel-intelligence platform that helps anyone plan, price, predict, and book better trips from one intelligent workspace. Users set their preferences, describe a dream journey in plain language, and TravellyAI compares live travel data across providers in real time — surfacing true total cost, price trends, and when to book, all grounded in real market data. For travelers who want it, an optional Halal Mode adds halal-aware scoring, prayer-friendly scheduling, and a dedicated Hajj & Umrah suite — off by default, and never required to get full value from the platform.**

> **What changed from the prior spec.** "HCS / Halal Confidence Engine" is renamed the **Halal Trust Score** ("Halal Score" in UI). Signal *definitions*, the city-data loader, and the proximity helper move to **Halal Core**; T08 keeps the **composite formula** (`computeHCS`). The score is a **Halal Mode** feature — off by default.

---

## 1. Overview & Purpose

T08 produces the **Halal Trust Score** — a single, transparent score for how confidently a hotel, restaurant, or activity supports a halal-conscious traveler. It composes **primitives from Halal Core** (signal definitions, city datasets, mosque/prayer-room proximity) plus **T04 venue/price data** into one number with a clear band and a visible basis.

The score never appears as the product's opening pitch (universal-first); it surfaces when **Halal Mode** is on. Its defining rule is honesty: **scores are computed only from sourced signals — never synthesized** — and venues without enough data show a **neutral "unverified" chip**, not a low score.

## 2. Goals & Success Metrics

| Goal | Metric | Target (v0) |
|---|---|---|
| Honest scoring | Numeric scores emitted with coverage < 0.60 | 0 (hard gate) |
| Transparent basis | Scored venues showing their signal breakdown + sources | 100% |
| One implementation | Distinct halal-scoring formulas in codebase | exactly 1 (T08) |
| Universal-first | Score shown when Halal Mode off | 0 (off by default) |
| Coverage | Core categories scored in launch cities | hotels·restaurants·activities |

## 3. User Stories & Personas

- **Halal-conscious traveler (Bilal):** "Show me how halal-confident a place is, and *why* — not a vague claim."
- **Cautious traveler (Aisha):** "If you don't actually know, tell me you don't know — don't guess."
- **Consuming surface (T05 compare):** "Attach a Halal Score to each option so I can rank halal-confident choices."
- **Consuming surface (T25 near me):** "Score nearby venues so I can pick with confidence on the ground."

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-T08-01 | T08 MUST compute a Halal Trust Score from **sourced signals only** (via Halal Core primitives + T04 venue data) — it MUST NOT synthesize, estimate, or AI-generate a score. |
| FR-T08-02 | T08 MUST use the signal set defined in **Halal Core `SIGNAL_DEFS`** (food_cert, alcohol, prayer, modesty, community) — it MUST NOT redefine the signal enums. |
| FR-T08-03 | T08 MUST emit `{ score, band, signals[], basis }`; when signal **coverage < 0.60**, it MUST return `band:"unverified"`, `score:null` (absence ≠ low). |
| FR-T08-04 | Bands MUST be: high ≥ 80, moderate 55–79, low < 55, plus unverified (proposed thresholds — confirm via decision). |
| FR-T08-05 | Every non-`unknown` signal used MUST carry a `source`; a numeric score lacking coverage MUST fail the CI honesty gate. |
| FR-T08-06 | The score and breakdown MUST surface **only when Halal Mode is on** (T01 `halalMode()`); never when off. |
| FR-T08-07 | The UI MUST render the score in **JetBrains Mono**, with band wording, a "why this score" breakdown, and visible sources. |
| FR-T08-08 | Unverified venues MUST show a **neutral chip** (e.g. "Not yet verified"), visually distinct from a low score. |
| FR-T08-09 | T08 MUST expose one shared function consumed by T02/T05/T25; no consumer re-implements scoring. |
| FR-T08-10 | T08 MUST NOT use fatwa or madhab framing anywhere (Master Module List; Halal Core inheritance). |
| FR-T08-11 | T08 MUST degrade gracefully when Halal Core data is unavailable (return unverified, never a guessed score). |
| FR-T08-12 | Halal data MAY power a non-scored **dietary:halal filter** even when Halal Mode is off (Halal Core gating note) — but the *score* stays Halal-Mode-only. |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN.md)

- **Score chip** — mono number + band word; teal for high, gold accent for "featured/verified," neutral grey for unverified. Terracotta reserved for food markers, not the chip.
- **Breakdown panel** — per-signal rows: signal name, value, contribution points (mono), source link. Title "Why this Halal Score."
- **Unverified state** — neutral chip "Not yet verified — we don't have enough sourced signals," never styled as low/red.
- **Placement** — on compare rows, near-me cards, workspace stop cards; appears only with Halal Mode on. No devotional copy; this is a trust/feature element (SKILL §11). No shimmer; reduced-motion honored.

## 6. Data Model & API Integration

- **Signals (from Halal Core `SIGNAL_DEFS`):** food_cert (certified>muslim_owned>self_declared>unknown), alcohol (none>byob>served; unknown=neutral-low), prayer, modesty, community. Each: `value`, `weight`, `confidence`, `source`.
- **Datasets:** `loadCity()` (Halal Core) → venue records; T04 supplies price/venue context.
- **Composite (T08):** value-score mapping + weights + coverage + banding (see Tech Spec).
- **Validation:** `validate-halal-score.mjs` asserts schema, requires `source` on non-unknown signals, fails CI if a numeric score lacks coverage.

## 7. AI Behavior & Prompts

**No AI in the score.** The Halal Trust Score is a deterministic function of sourced signals. AI may *describe* a venue elsewhere, but it never sets or adjusts the score, and never fills missing signals with guesses. This is the flagship honesty gate of the halal layer.

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| Coverage < 0.60 | `unverified`, score null, neutral chip. |
| Conflicting signals | Score reflects weighted blend; breakdown shows the conflict honestly. |
| Halal Core data down | Unverified; never a guessed score. |
| Halal Mode off | No score shown; halal dietary filter still allowed (FR-12). |
| New launch city not in dataset | Venues unverified until data exists (absence ≠ none). |

## 9. Dependencies & Cross-Module Links

- **Depends on:** Halal Core (`SIGNAL_DEFS`, `loadCity`, `venueProximity`), T04 (venue/price), T01 (`halalMode()`).
- **Consumed by:** T02 (candidate filtering), T03 (workspace chips), T05 (compare rows), T25 (near-me cards).
- **Boundary:** Halal Core owns primitives/data; **T08 owns the composite formula**. T08 does not compute prayer times or load datasets itself.

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0:** 11 sections; FRs testable; canonical paragraph verbatim; no fatwa/madhab; honesty rule explicit; open questions mirrored.
- **L1:** single scoring module importing Halal Core primitives; `validate-halal-score.mjs` passes; unit tests (known→score, missing→unverified, partial→capped); score gated on Halal Mode; neutral unverified chip; design + a11y gates.

## 11. Open Questions & Decisions Log

| ID | Question | Status |
|---|---|---|
| OQ-T08-1 | Final signal **weights** (defaults live in Halal Core `SIGNAL_DEFS`). | Open → lock as decision. |
| OQ-T08-2 | Band **thresholds** (high≥80 / moderate 55–79 / low<55). | Open → lock as decision. |
| OQ-T08-4 | **5-city launch dataset** list. | Open → product call. |
| OQ-T08-5 | When `community` signal sources from Supabase reviews (v1.x), recompute on read vs nightly. | Open (v1.x). |

> Locked inheritances: honesty gate (no synthesized scores), no fatwa/madhab framing, Halal-Mode-gated surfacing (universal-first).

---

### Self-review
```bash
FILE="docs/prd/T08-Halal-Score-PRD-v1.0.md"
grep -qi "plan, price, predict, and book" "$FILE" && echo "ok: canonical para"
grep -qi "never synthesize\|MUST NOT synthesize" "$FILE" && echo "ok: honesty gate"
grep -qi "unverified" "$FILE" && echo "ok: neutral unverified"
grep -niE "fatwa|madhab" "$FILE"   # only the rule forbidding them should match
grep -cE "FR-T08-[0-9]{2}" "$FILE" # expect 12
```
