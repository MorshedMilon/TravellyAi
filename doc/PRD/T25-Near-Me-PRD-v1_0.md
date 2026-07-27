# T25 · Near Me — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | T25 |
| Page | `near-me.html` (+ global "Nearest masjid now" quick action, D-011) |
| Companion Tech Spec | `T25-Near-Me-Tech-Spec-v1.0.md` |
| Companion Functional | `T25-Near-Me-Functional-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 ⭐ |
| Date | 2026-06-18 |
| Layer | Layer 5 · Context Overlays |
| Locked sources | CLAUDE.md · POSITIONING v1.0 · DECISIONS D-011 · T04 · T08 · HalalCore · T01 · TRAVELLYAI_DESIGN §10 · DEFINITION-OF-DONE.md |

> *Canonical positioning (quote verbatim, POSITIONING v1.0):*
> **TravellyAI is an AI travel-intelligence platform that helps anyone plan, price, predict, and book better trips from one intelligent workspace. Users set their preferences, describe a dream journey in plain language, and TravellyAI compares live travel data across providers in real time — surfacing true total cost, price trends, and when to book, all grounded in real market data. For travelers who want it, an optional Halal Mode adds halal-aware scoring, prayer-friendly scheduling, and a dedicated Hajj & Umrah suite — off by default, and never required to get full value from the platform.**

> T25 is **location-aware discovery around the user right now** — accessible venues, safety context, and (additively) mosques/prayer rooms/halal-scored food. Safety is an **embedded layer** here, not a separate page (locked decision E).

---

## 1. Overview & Purpose

T25 surfaces what's useful **around the user's current location**: accessible venues and general points of interest for everyone, with **safety context** embedded; and — additively — **mosques, prayer rooms, and halal-scored food** for travelers who want them. It scores venues through **T08** (when Halal Mode on), normalizes any prices through **T04**, and reads mosque/prayer/halal data + prayer windows from **Halal Core**.

A global **"Nearest masjid now"** quick action (D-011) reaches mosque-finding from anywhere — that single action works regardless of Halal Mode, because finding the nearest mosque is a discrete, opt-in request. Broader prayer-aware behavior (windows, Maghrib nudges) follows Halal Mode.

## 2. Goals & Success Metrics

| Goal | Metric | Target (v0) |
|---|---|---|
| Useful for everyone | Accessible venues + safety surfaced w/ Halal Mode off | yes (universal-first) |
| Honest data | Fabricated venues/mosques | 0 (absence ≠ none) |
| Fast on the ground | Time to nearby results | quick, cached |
| Halal additive | Halal-scored food / prayer nudges when Halal Mode on | 100% gated |
| Reachable | "Nearest masjid now" works globally | yes (D-011) |

## 3. User Stories & Personas

- **On-trip traveler (Maya):** "What's good and accessible around me right now — and is this area safe?"
- **Halal-conscious traveler (Bilal):** "Show halal food near me with scores, and the nearest mosque before Maghrib."
- **Any user, any time:** "Nearest mosque now" — one tap, wherever I am.
- **Consuming surface (T03):** "Surface nearby options into the workspace map."

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-T25-01 | T25 MUST request device location (with permission) and surface nearby venues; without permission it MUST prompt for a location/city, never silently default. |
| FR-T25-02 | T25 MUST surface, for everyone (Halal Mode off): accessible venues and general POIs, with **safety context** embedded where signals exist. |
| FR-T25-03 | T25 MUST surface mosques/prayer rooms via **Halal Core** with provenance per record; absence MUST read as "no nearby data," never fabricated. |
| FR-T25-04 | When Halal Mode is on, T25 MUST show **halal-scored food** (via T08) and **prayer-aware nudges** (e.g. "Maghrib in 40m") via Halal Core prayer windows. |
| FR-T25-05 | The global **"Nearest masjid now"** action (D-011) MUST work regardless of Halal Mode (a discrete opt-in request). |
| FR-T25-06 | Any price shown MUST be normalized via **T04** (display currency, mono, provenance-tagged); T25 MUST NOT fabricate prices. |
| FR-T25-07 | Halal Score chips (T08) MUST appear only when Halal Mode is on; unverified venues show the neutral chip. |
| FR-T25-08 | T25 MUST render a map (OSM/Leaflet) with typed pins and **OSM attribution always visible**, plus a list view. |
| FR-T25-09 | Safety signals MUST be presented as **clear, non-alarmist context** (not fear framing), embedded in cards/area info (decision E; SKILL §11). |
| FR-T25-10 | T25 MUST read shared modules (Halal Core, T08, T04); it MUST NOT reimplement prayer/halal/pricing logic. |
| FR-T25-11 | T25 MUST be reachable from the **mobile bottom-nav Map slot** (D-011) and embed nearby results into the workspace (T03). |
| FR-T25-12 | T25 MUST degrade gracefully: no location, no data, or source down → clear states, never invented results. |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN.md)

`near-me.html` — a map (teardrop pins: mosque teal, halal-food terracotta, accessible/general teal) with **OSM attribution**, plus scrollable nearby cards: name, distance (mono), type, Halal Score chip (gated), accessibility tags, and a brief safety/area note where available. A prominent **"Nearest masjid now"** action. A Maghrib/prayer nudge strip appears only with Halal Mode on. Calm, non-alarmist safety language. No shimmer; reduced-motion; ≥40px targets (mobile-primary, D-011).

## 6. Data Model & API Integration

- **Location:** device geolocation (permissioned) or chosen city.
- **Mosques/prayer rooms:** Halal Core `getMosques()` (MosqueFinder + Overpass + owned), provenance per record.
- **Prayer windows / Maghrib nudge:** Halal Core `getTimings()` (gated on Halal Mode, except the discrete masjid action).
- **Halal food scoring:** T08 `getVenueHCS()` (gated).
- **Prices:** T04 normalization (display currency).
- **Safety:** available area/safety signals (T11 is future; v0 uses what's available), shown as context.

## 7. AI Behavior & Prompts

No AI generation of venues, prayer times, scores, or prices — all from sourced data (Halal Core / T08 / T04). T25 never invents a nearby place or a prayer time; absence is shown honestly. (Honesty inherited from Halal Core/T08/T04.)

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| Location denied | Prompt for a city; no silent default. |
| No nearby data | "No nearby data" (absence ≠ none); never fabricated. |
| Overpass down | Owned mosque data only (Halal Core degrade). |
| Halal Mode off | Accessible/general/safety shown; halal food chips + prayer nudges hidden; "Nearest masjid now" still works. |
| Prayer times unavailable | No Maghrib nudge; never a guessed time. |
| Map fail | List fallback; attribution on map when it loads. |

## 9. Dependencies & Cross-Module Links

- **Depends on:** T04 (pricing), T08 (halal scoring), Halal Core (mosque/prayer data + windows), T01 (`halalMode()`), device location.
- **Consumed by:** T03 (nearby results into the workspace map).
- **Boundary:** T25 surfaces + arranges; it never computes prayer times, halal scores, or prices itself.

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0:** 11 sections; FRs testable; canonical paragraph; absence-≠-none + non-alarmist-safety rules; OSM attribution; open questions mirrored.
- **L1:** location flow; mosque/accessible/safety surfacing with provenance; halal food + prayer nudges gated on Halal Mode; "Nearest masjid now" global; prices via T04; OSM attribution visible; mobile-primary; design + a11y + reduced-motion gates.

## 11. Open Questions & Decisions Log

| ID | Question | Status |
|---|---|---|
| OQ-T25-1 | Safety data source for v0 (which signals are available pre-T11). | Open — use available; deepen with T11. |
| OQ-T25-2 | Default search radius + categories in v0. | Open — propose 1.5km, mosque+halal-food+accessible. |
| OQ-T25-3 | Prayer-nudge thresholds (how early to warn before Maghrib). | Open — propose 45m. |

> Locked inheritances: **D-011** (mobile Map slot + "Nearest masjid now"), absence-≠-none honesty, non-alarmist safety, universal-first.

---

### Self-review
```bash
FILE="docs/prd/T25-Near-Me-PRD-v1.0.md"
grep -qi "plan, price, predict, and book" "$FILE" && echo "ok: canonical para"
grep -qi "Nearest masjid now" "$FILE" && echo "ok: D-011 quick action"
grep -qi "absence" "$FILE" && echo "ok: absence-not-none"
grep -qi "OSM attribution" "$FILE" && echo "ok: OSM"
grep -cE "FR-T25-[0-9]{2}" "$FILE"  # expect 12
```
