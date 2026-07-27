# T05 · Live Compare — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | T05 |
| Page | `compare.html` |
| Companion Tech Spec | `T05-Live-Compare-Tech-Spec-v1.0.md` |
| Companion Functional | `T05-Live-Compare-Functional-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 ⭐ |
| Date | 2026-06-18 |
| Layer | Layer 3 · Pricing Intelligence |
| Locked sources | CLAUDE.md · POSITIONING v1.0 · DECISIONS D-001 · T04 PRD/Tech-Spec · T08 · T01 · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md |

> *Canonical positioning (quote verbatim, POSITIONING v1.0):*
> **TravellyAI is an AI travel-intelligence platform that helps anyone plan, price, predict, and book better trips from one intelligent workspace. Users set their preferences, describe a dream journey in plain language, and TravellyAI compares live travel data across providers in real time — surfacing true total cost, price trends, and when to book, all grounded in real market data. For travelers who want it, an optional Halal Mode adds halal-aware scoring, prayer-friendly scheduling, and a dedicated Hajj & Umrah suite — off by default, and never required to get full value from the platform.**

> Renamed from "Compare Engine" → **Live Compare**. It **compares**; it does not normalize (that's T04) or predict (that's T06).

---

## 1. Overview & Purpose

T05 shows travel options **side by side, ranked by true total cost**, so the cross-provider advantage is visible in one view. It reads every option off the **T04 normalized cost model**, so totals are apples-to-apples — not headline fares with hidden fees. When Halal Mode is on, each option can carry its **Halal Trust Score** (T08).

**Scope honesty (v0):** options are sourced via **affiliate deep-links + planner/user estimates** normalized by T04; **live fare-API inventory is Phase 2**. Affiliate links are always labeled, always beside a permanent "show all options" toggle, and sorted by total cost — never by commission (D-001 / CLAUDE §6.1).

## 2. Goals & Success Metrics

| Goal | Metric | Target (v0) |
|---|---|---|
| Apples-to-apples | Options compared on true total cost | 100% (off T04 model) |
| Affiliate transparency | Affiliate links labeled + show-all present | 100% (hard gate) |
| Honest ranking | Default sort key | true total cost (never commission) |
| No dark patterns | Urgency/scarcity copy in v0 | 0 (D-001) |
| Faith-aware (opt-in) | Halal Score on rows when Halal Mode on | 100% |

## 3. User Stories & Personas

- **Comparison shopper (Yusuf):** "Show me every option's real all-in price in my currency, side by side."
- **Value seeker (Maya):** "Rank by what I actually pay, and don't hide the no-commission option."
- **Halal-conscious traveler (Bilal):** "Put the Halal Score next to each so I can weigh price and confidence together."

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-T05-01 | T05 MUST render options side-by-side reading each option's normalized cost from **T04** (`{amount,currency,category,provenance,asOf}` → true total). |
| FR-T05-02 | Default sort MUST be **true total cost ascending**; never by commission (DoD §4). |
| FR-T05-03 | Every affiliate option MUST display an **affiliate label**, and the page MUST keep a permanent **"show all options incl. non-affiliate"** toggle. |
| FR-T05-04 | Each row MUST show a **true-total breakdown** (fare + bags + taxes + fees) with estimate provenance marked (T04 FR-05). |
| FR-T05-05 | All amounts MUST be in the user's display currency (T04 currency normalization) and rendered in **mono**. |
| FR-T05-06 | When Halal Mode is on, each row MUST be able to show the **Halal Trust Score** (T08); when off, no score. |
| FR-T05-07 | Ranking MAY apply T01 weights as a secondary sort within equal-ish totals, but the **primary** sort stays total cost. |
| FR-T05-08 | T05 MUST NOT use urgency/scarcity copy in v0 (D-001; no live availability). |
| FR-T05-09 | Booking CTAs MUST route via T04-constructed affiliate links; a link-build failure falls back to a labeled plain brand link (never a dead CTA). |
| FR-T05-10 | T05 MUST degrade gracefully: a missing price → "price unavailable" row excluded from ranking with a note (never a fabricated number). |
| FR-T05-11 | T05 MUST be universal-first: it works fully with Halal Mode off; halal is additive. |
| FR-T05-12 | T05 MUST read options/totals via shared modules (T04 pricing, T08 score); it MUST NOT recompute totals or scores. |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN.md)

`compare.html` — a comparison table/cards: provider logo tile, name + affiliate label, route/duration meta, **true total (mono)** with breakdown, Halal Score chip (if Halal Mode), and a `btn-outline` "View" / `btn-primary` for the best total. The **lowest-total row** gets a teal "Lowest total" flag. A footer carries the **show-all toggle** + "Ranked by true total cost · never by commission." Estimates marked ("≈"/"est."). No urgency copy. No shimmer; reduced-motion honored; ≥40px targets.

## 6. Data Model & API Integration

- **Reads:** T04 normalized line items + `affiliateLink()` (Travelpayouts `tp.media`, API-SPEC §6); exchangerate via T04.
- **Halal Score:** `getVenueHCS()` from T08 (gated on Halal Mode).
- **Ranking weights:** `getRankingWeights()` from T01.
- **No own store** — T05 is a view over T04/T08/T01 outputs.

## 7. AI Behavior & Prompts

No AI pricing. T05 displays normalized, sourced/estimate-tagged figures from T04; it never generates or adjusts a price, and never manufactures urgency. (Honesty inherited from T04/D-001.)

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| Missing price for an option | "price unavailable" row, excluded from ranking, noted. |
| Show-all toggled off | Show affiliate options only; toggle clearly reflects state. |
| Affiliate link build fails | Labeled plain brand link fallback. |
| Halal Mode off | No score chips; ranking unaffected. |
| Single provider only | Show it honestly; no fake "compare" padding. |
| Currency API down (via T04) | Cached rate + "rates as of {date}". |

## 9. Dependencies & Cross-Module Links

- **Depends on:** T04 (v0 minimum — the normalized model), T01 (ranking weights). Halal Score via T08 when Halal Mode on.
- **Consumed by:** T03 (compare results render into the workspace), T08 (halal-scored options inherit compare data).
- **Boundary:** T05 compares; it never normalizes (T04), predicts (T06), or scores (T08).

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0:** 11 sections; FRs testable; canonical paragraph; affiliate house rules as FRs; no-urgency rule; open questions mirrored.
- **L1:** reads T04 model; affiliate label + show-all + total-cost sort verified (hard gate); Halal Score gated on Halal Mode; no urgency copy; design + a11y gates; no recomputation of totals/scores.

## 11. Open Questions & Decisions Log

| ID | Question | Status |
|---|---|---|
| OQ-T05-2 | Travelpayouts **marker + program IDs** (shared with T04). | Open — from dashboard. |
| OQ-T05-3 | Secondary ranking weight blend (how strongly T01 weights tie-break). | Open — finalize with build. |
| OQ-T05-4 | Categories beyond flights in v0 compare (hotels/activities side-by-side)? | Open — propose flights + hotels v0. |

> Locked inheritances: **D-001** (no manufactured urgency), affiliate house rules (CLAUDE §6.1 / DoD §4), universal-first.

---

### Self-review
```bash
FILE="docs/prd/T05-Live-Compare-PRD-v1.0.md"
grep -qi "plan, price, predict, and book" "$FILE" && echo "ok: canonical para"
grep -qi "show all options" "$FILE" && echo "ok: show-all"
grep -qi "never by commission" "$FILE" && echo "ok: sort rule"
grep -cE "FR-T05-[0-9]{2}" "$FILE"  # expect 12
```
