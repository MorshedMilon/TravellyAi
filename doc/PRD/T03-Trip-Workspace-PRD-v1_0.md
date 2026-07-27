# T03 · Trip Workspace — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | T03 |
| Page | `workspace.html` |
| Companion Tech Spec | `T03-Trip-Workspace-Tech-Spec-v1.0.md` |
| Companion Functional | `T03-Trip-Workspace-Functional-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP ⭐ |
| Date | 2026-06-18 |
| Layer | Layer 2 · Planning Surface |
| Locked sources | CLAUDE.md · POSITIONING v1.0 · DECISIONS D-008 · T00/T01/T02/T04/T05/T06/T08/HalalCore · API-SPEC §7 · TRAVELLYAI_DESIGN.md §4.3 · DEFINITION-OF-DONE.md |

> *Canonical positioning (quote verbatim, POSITIONING v1.0):*
> **TravellyAI is an AI travel-intelligence platform that helps anyone plan, price, predict, and book better trips from one intelligent workspace. Users set their preferences, describe a dream journey in plain language, and TravellyAI compares live travel data across providers in real time — surfacing true total cost, price trends, and when to book, all grounded in real market data. For travelers who want it, an optional Halal Mode adds halal-aware scoring, prayer-friendly scheduling, and a dedicated Hajj & Umrah suite — off by default, and never required to get full value from the platform.**

> T03 is the **operating surface** — see and edit everything in one living view. Every other module **renders into** it; T03 is the destination, not a dependency for others.

---

## 1. Overview & Purpose

T03 is the logged-in app view where a trip lives. A **3-pane layout — Chat │ Timeline │ Map + Budget** — keeps planning, itinerary, location, and cost always in sync. The user manages multiple trips, sees a **live running total** (T04), and adjusts on the fly: ask to swap a stop and just that card and the total update — no reloads, no lost work.

T03 owns the *surface and orchestration*; it does not generate structure (T02), price (T04), compare (T05), predict (T06), or score halal (T08) — it **renders** those modules' outputs into one coherent view.

## 2. Goals & Success Metrics

| Goal | Metric | Target |
|---|---|---|
| One living view | Panes kept in sync on edit | 100% (no reload) |
| Live cost | Total reflects current itinerary | always current (via T04) |
| Multi-trip | Users manage >1 trip | supported |
| No lost work | Edits persisted reliably | autosave (Supabase) |
| Universal-first | Fully usable with Halal Mode off | yes (halal overlays additive) |

## 3. User Stories & Personas

- **Planner (Maya):** "See my chat, my day-by-day, the map, and my budget in one place, always in sync."
- **Tinkerer (Yusuf):** "Swap a stop and watch only that card and my total change."
- **Multi-tripper (Sara):** "Keep my Tokyo and Lisbon trips separate and switch between them."
- **Halal-conscious traveler (Bilal):** "With Halal Mode on, show prayer windows and halal scores right in my day."

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-T03-01 | T03 MUST render the 3-pane layout — **Chat │ Timeline │ Map + Budget** (TRAVELLYAI_DESIGN §4.3) — kept in sync on every edit. |
| FR-T03-02 | T03 MUST show a **live running total** sourced from **T04** (`totalCost`), updating when the itinerary changes — no full reload. |
| FR-T03-03 | T03 MUST let users **edit on the fly** (add/remove/swap/reorder stops) with only the affected card + total updating. |
| FR-T03-04 | T03 MUST manage **multiple trips** per user, switchable, each isolated. |
| FR-T03-05 | T03 MUST persist trips to Supabase (`trips`, RLS `auth.uid()`); autosave so work isn't lost. |
| FR-T03-06 | Trip **save/persist** MUST honor the T00 email-verification gate (FR-T00-03) for first persisted trip. |
| FR-T03-07 | T03 MUST **render components from other modules**: T05 compare results, T06 trend/verdict, T08 Halal Score chips, Halal Core prayer strip, T04 budget bar — without reimplementing them. |
| FR-T03-08 | The **budget bar** MUST segment by category (flights/hotels/food/activities) per design tokens, values in mono (T04 model). |
| FR-T03-09 | The **map** MUST show itinerary pins (teal/terracotta-food/gold-hotel) with OSM attribution always visible. |
| FR-T03-10 | The **chat** pane MUST drive structural edits via the Anthropic proxy (D-008); it MUST NOT synthesize prices (those come from T04). |
| FR-T03-11 | Halal overlays (prayer strip, Halal Score chips) MUST appear **only when Halal Mode is on**; the workspace is fully usable with it off. |
| FR-T03-12 | T03 MUST support a **share** path for a trip (read-only token) — schema per OQ-T03-1. |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN.md)

`workspace.html` — 3 columns `0.8fr 1fr 0.7fr` (§4.3): **Chat** (bubbles: user teal-50 right, AI white/glass left), **Timeline** (left spine teal→gold; stop cards with mono time, serif name, type-colored node, mono cost), **Map + Budget** (flat map with teardrop pins + OSM attribution; budget total in mono + segmented bar + 2-col legend). Live updates animate only the changed card (subtle lift, no shimmer). Prayer strip + Halal chips appear only with Halal Mode on. Reduced-motion honored; ≥40px targets; AA contrast.

## 6. Data Model & API Integration (ref API-SPEC §7)

- **Store:** `trips` (RLS `auth.uid() = user_id`): trip meta + legs/stops (the T02 skeleton, enriched). Autosave on edit.
- **Reads:** T04 `totalCost`/line items, T05 compare, T06 trend/verdict, T08 `getVenueHCS`, Halal Core prayer windows.
- **Chat edits:** Anthropic proxy (D-008, prompt caching), key server-side only.
- **Share:** read-only token (OQ-T03-1) — does not expose the owner's account.
- **Map:** OSM/Leaflet, attribution always visible.

## 7. AI Behavior & Prompts

The chat pane interprets edit requests ("swap day 2 lunch for something cheaper & halal") and applies **structural** changes; pricing is re-fetched from T04 (estimates tagged), halal status from T08 — the chat never invents a price or a halal claim. Anthropic-direct via proxy with caching (D-008).

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| Edit fails to save | Inline retry; keep local state; never silently drop an edit. |
| Price unavailable for a stop | Show "price unavailable," total marked partial (T04). |
| Unverified email on first save | Verify-first prompt (T00); planning continues unsaved meanwhile. |
| Halal Mode off | No prayer strip / halal chips; everything else works. |
| Empty trip | Friendly empty state → "Describe a trip" (→ T02). |
| Map/OSM load fail | List view fallback; attribution still shown when map loads. |

## 9. Dependencies & Cross-Module Links

- **Depends on:** T00, T01, T02 (skeleton), T04/T05 (prices), T06 (trends), T08 + Halal Core (overlays).
- **Consumed by:** the user — T03 is the destination surface.
- **Boundary:** T03 orchestrates + renders; it never owns pricing, scoring, prediction, or generation logic.

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0:** 11 sections; FRs testable; canonical paragraph; renders-not-reimplements rule; OSM attribution rule; open questions mirrored.
- **L1:** 3-pane in sync; live total from T04; on-the-fly edits update only affected card + total; multi-trip + autosave (RLS); halal overlays gated; chat edits via proxy (no client key, no price synthesis); OSM attribution visible; design + a11y + reduced-motion gates.

## 11. Open Questions & Decisions Log

| ID | Question | Status |
|---|---|---|
| OQ-T03-1 | Workspace **share-token schema** (read-only trip link). | Open — design token schema (no account exposure). |
| OQ-T03-2 | Autosave cadence (debounce vs explicit save) + conflict handling. | Open — propose debounced autosave, last-write-wins. |
| OQ-T03-3 | Mobile layout for 3 panes (tabbed vs stacked). | Open — propose tabbed on mobile. |

> Locked inheritances: **D-008** (proxy + caching), OSM attribution always visible, universal-first, render-don't-reimplement.

---

### Self-review
```bash
FILE="docs/prd/T03-Trip-Workspace-PRD-v1.0.md"
grep -qi "plan, price, predict, and book" "$FILE" && echo "ok: canonical para"
grep -qi "Chat" "$FILE" && grep -qi "Timeline" "$FILE" && grep -qi "Budget" "$FILE" && echo "ok: 3-pane"
grep -qi "OSM attribution" "$FILE" && echo "ok: OSM attribution"
grep -cE "FR-T03-[0-9]{2}" "$FILE"  # expect 12
```
