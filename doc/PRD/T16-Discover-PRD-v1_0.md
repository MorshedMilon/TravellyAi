# T16 · Discover — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | T16 |
| Page | `discover.html` |
| Companion Tech Spec | `T16-Discover-Tech-Spec-v1.0.md` |
| Companion Functional | `T16-Discover-Functional-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP (per D-012) |
| Date | 2026-06-18 |
| Layer | Layer 4 (discovery surface) |
| Locked sources | CLAUDE.md · POSITIONING v1.0 · DECISIONS **D-012** (discover scope) · D-011 (nav) · T01/T02/T04/T08/HalalCore · IA Nav Map · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md |

> *Canonical positioning (quote verbatim, POSITIONING v1.0):*
> **TravellyAI is an AI travel-intelligence platform that helps anyone plan, price, predict, and book better trips from one intelligent workspace. Users set their preferences, describe a dream journey in plain language, and TravellyAI compares live travel data across providers in real time — surfacing true total cost, price trends, and when to book, all grounded in real market data. For travelers who want it, an optional Halal Mode adds halal-aware scoring, prayer-friendly scheduling, and a dedicated Hajj & Umrah suite — off by default, and never required to get full value from the platform.**

> **Scope (D-012, locked this cycle):** MVP `discover.html` is a **universal destination-discovery hub** — browseable, filterable destination cards with a one-tap "plan this" handoff to the planner. The narrow **Islamic Heritage Circuits** (the original T16 reading) and the **personalized feed (T24)** are **deferred to v1.x**.

---

## 1. Overview & Purpose

T16 is where a user explores **where to go**. It presents destination cards — cities and themed collections (budget trips, city guides, beach, family, halal-friendly) — that anyone can browse and filter, each with the real reason it fits and a one-tap **"Plan this"** that sends it to the planner (T02). Estimated costs come from T04 (tagged); the halal-friendly view uses Halal Core/T08 data.

It is **universal-first**: the hub serves everyone with Halal Mode off; halal-friendly is just one filter. The heritage circuits and the personalized feed are explicitly later phases (D-012) — discover does not pretend to be them yet.

## 2. Goals & Success Metrics

| Goal | Metric | Target (MVP) |
|---|---|---|
| Browse without friction | Destinations visible/filterable without sign-in | yes (public) |
| Real fit | Each card states a concrete reason it fits | yes |
| One-tap to plan | "Plan this" → planner brief | 100% |
| Universal-first | Usable with Halal Mode off | yes (halal = one filter) |
| Honest | Fabricated destinations or prices | 0 |

## 3. User Stories & Personas

- **Inspiration-seeker (Maya):** "Show me places that fit my budget and vibe, and let me plan one in a tap."
- **Filterer (Yusuf):** "Filter to budget + beach + family and browse."
- **Halal-conscious traveler (Bilal):** "Show halal-friendly destinations as a filter."
- **Consuming surface (T02):** "Hand me a discover item as a planning brief."

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-T16-01 | `discover.html` MUST present browseable **destination/collection cards** (city + themed: budget, city guides, beach, family, wellness, etc.), public (no sign-in required to browse). |
| FR-T16-02 | T16 MUST support **filters** drawn from the T01 enum vocabulary: vibes, budget tier, family, accessibility, and **halal-friendly**. |
| FR-T16-03 | Each card MUST state a concrete **reason it fits** (e.g. "great street food, walkable, mid-budget") — not a generic blurb. |
| FR-T16-04 | Each card MUST offer **"Plan this"** that sends the item to **T02** as a planning brief (IA map T16.6 → T02). |
| FR-T16-05 | Any cost shown MUST be a **T04 estimate**, tagged and marked ("≈", mono) — never a fabricated confirmed price. |
| FR-T16-06 | The **halal-friendly** filter MUST use Halal Core/T08 data and work as a preference filter **even with Halal Mode off** (a dietary/preference filter), while Halal Scores themselves stay Halal-Mode-gated (T08). |
| FR-T16-07 | T16 MUST be **universal-first**: the hub is fully usable with Halal Mode off; halal-friendly is one filter among many. |
| FR-T16-08 | T16 MUST personalize ordering using the **T01 vector** when available (better-fit first), without hiding other options. |
| FR-T16-09 | T16 MUST NOT fabricate destinations, reasons, or prices; absence of data → fewer cards, never invented ones. |
| FR-T16-10 | T16 MUST defer **Islamic Heritage Circuits** and the **personalized feed (T24)** to v1.x (D-012) — not shipped as MVP. |
| FR-T16-11 | T16 MUST read shared modules (T01 filters, T04 estimates, Halal Core/T08 halal data); it MUST NOT reimplement them. |
| FR-T16-12 | Discover MUST be reachable from the desktop top nav ("Discover") and the mobile experience (IA map / D-011); Hajj/Umrah is reachable *from* Discover (contextual), not as a forced nav slot. |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN.md)

`discover.html` — a filter bar (vibe/budget/family/accessibility/halal-friendly chips) over a grid of **destination cards** (procedural gradient + SVG silhouette header per SKILL §8.2, name overlay, the fit-reason, estimated all-in price in mono marked "≈", and a "Plan this" CTA). Themed collection rails (Budget trips, City guides, Beach, Family). Cards lift on hover (no shimmer). Halal-friendly filter chip available to all; Halal Score chips only when Halal Mode on. Reduced-motion honored; AA contrast.

## 6. Data Model & API Integration

- **Destinations:** a curated destination/collection dataset (`/data/discover/*.json`) — real places + fit metadata; v1.x enriches with the personalized feed (T24).
- **Filters/ordering:** T01 vector (D-010 enums).
- **Estimates:** T04 (display currency, provenance tagged).
- **Halal data:** Halal Core/T08 for the halal-friendly filter.
- **Handoff:** "Plan this" → T02 brief (city + theme + constraints).

## 7. AI Behavior & Prompts

MVP discover is **curated/data-driven**, not AI-generated; fit-reasons come from the dataset, not runtime invention. (AI personalization of the feed is the deferred T24, v1.x.) No fabricated destinations or prices.

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| No matches for filters | "No matches — try widening filters"; never invent cards. |
| Estimate unavailable | Card without a price ("est. soon"), never a fabricated one. |
| Halal-friendly with no data | Filter returns fewer/no cards honestly. |
| Not signed in | Browse + filter freely; "Plan this" may prompt sign-in to save the resulting trip (T00). |
| Halal Mode off | Halal-friendly filter still works; no Halal Score chips. |

## 9. Dependencies & Cross-Module Links

- **Depends on:** T01 (filters/ordering), T02 ("Plan this" handoff), T04 (estimates), Halal Core/T08 (halal-friendly).
- **Consumed by:** the user; feeds T02. Links contextually to T15 (Hajj/Umrah).
- **Boundary:** T16 surfaces + filters + hands off; it never plans (T02), prices (T04), or scores (T08).

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0:** 11 sections; FRs testable; canonical paragraph; D-012 scope explicit (heritage/feed deferred); no-fabrication rule; open questions mirrored.
- **L1:** browseable/filterable cards (public); fit-reasons from data; "Plan this" → T02; estimates via T04 marked; halal-friendly filter works with Halal Mode off; universal-first ordering via T01; heritage/feed not shipped; design + a11y gates.

## 11. Open Questions & Decisions Log

| ID | Question | Status |
|---|---|---|
| OQ-T16-1 | Initial **destination dataset** scope (how many cities/collections at launch). | Open — align with T08 launch cities (OQ-T08-4). |
| OQ-T16-2 | Fit-reason authoring (curated copy vs structured tags rendered to text). | Open — propose structured tags. |
| OQ-T16-3 | v1.x sequencing: heritage circuits vs personalized feed (T24) first. | Open. |

> Locked inheritance: **D-012** (universal hub; heritage circuits + T24 feed deferred), universal-first, no fabricated destinations/prices.

---

### Self-review
```bash
FILE="docs/prd/T16-Discover-PRD-v1.0.md"
grep -qi "plan, price, predict, and book" "$FILE" && echo "ok: canonical para"
grep -qi "D-012" "$FILE" && grep -qi "deferred" "$FILE" && echo "ok: scope per D-012"
grep -qi "Plan this" "$FILE" && echo "ok: planner handoff"
grep -qi "universal-first" "$FILE" && echo "ok: universal-first"
grep -cE "FR-T16-[0-9]{2}" "$FILE"  # expect 12
```
