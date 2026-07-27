# TravellyAI — Site Map & User Flows
### TravellyAI.com · v1.0 (MVP scope)

**Document:** TravellyAI-Site-Map-and-User-Flows-v1.0.md
**Date:** 2026-06-14
**Owner:** Milan (solo founder · IslamicInfo.org network)
**Status:** DRAFT for review — fills build-plan items B10 (User Flow Maps) + B11 (Navigation Map)
**Sources (authoritative, not duplicated here):** `CLAUDE-TravellyAI-v1.0.md` §3/§13 · `TRAVELLYAI_DESIGN.md` §13 · `TravellyAI-Master-Module-List-v1.0.md` · `API-SPEC.md` · `doc/PRD/T01,T02,T03,T05,T08,T09,T15,T20,T25`

> This document maps **structure** (pages, nav, URLs) and **flows** (how a user moves through them). It does **not** restate functional requirements — those live in the PRDs. Where a step has rules, it cites the owning PRD/spec.

---

## 1. Page Inventory (v1.0 MVP)

Locked page set from `CLAUDE-TravellyAI §3`. Slugs are GitHub-Pages-flat (`/page.html`); custom domain `travellyai.com`.

| # | Page | File / slug | Primary module(s) | MVP status | Auth required |
|---|---|---|---|---|---|
| 01 | Landing | `index.html` `/` | marketing · T02 hero demo | ✅ built | No |
| 02 | Begin Your Journey (onboarding) | `onboarding.html` | T01 | 🟢 | becomes auth'd at end |
| 03 | AI Trip Planner | `planner.html` | T02 | 🟢 | No (save → yes) |
| 04 | Trip Workspace | `workspace.html` | T03 | 🟢 | Yes (RLS) |
| 05 | Compare | `compare.html` | T05 v0 | 🟢 | No |
| 06 | Umrah | `umrah.html` | T15 v0 | 🟢 | No |
| 07 | Discover | `discover.html` | T16/T24 surface (v0) | 🟢 | No |
| 08 | Settings | `settings.html` | T20 | 🟢 | Yes |
| 09 | Trust Center | `trust-center.html` (+ `/trust/*`) | T20.3–T20.5 | 🟢 | No |
| 10 | Near Me | `near-me.html` | T25 v0 | 🟢 | No (geolocation consent) |

> **Open item logged here:** `CLAUDE §3` lists 9 pages and does not name a standalone `near-me.html`; `Master-Module-List` D-005 ships **T25 Near Me v0 in the MVP**. This doc treats Near Me as its own page (`near-me.html`) reachable from nav "Discover" and the workspace map. Confirm or fold into `discover.html`. → mirror decision into `DECISIONS.md` as D-009.

---

## 2. Navigation Map

### 2.1 Desktop top nav (`TRAVELLYAI_DESIGN §13`)
Wordmark `Travelly·Ai` (gold-italic "Ai") · links in fixed order:

```
Plan  ·  Discover  ·  My Trips  ·  Marketplace  ·  Insights  ·  Premium      [Sign in] [Start free]
```

| Nav label | Routes to (MVP) | Notes |
|---|---|---|
| Plan | `planner.html` | primary entry to T02 |
| Discover | `discover.html` (+ Near Me) | T16/T24 v0 |
| My Trips | `workspace.html` (trip list) | auth-gated; redirects to onboarding if signed out |
| Marketplace | `discover.html#marketplace` (stub) | 🔵 v1.x — link present, content stubbed |
| Insights | `planner.html#insights` (stub) | 🔵 v1.x predictive cards |
| Premium | `settings.html#plans` | T20.6 |
| Sign in (ghost) | onboarding/auth | T01.2 |
| Start free (primary) | `onboarding.html` | T01.1 |

Active link = teal-700 text + gold underline. Collapses below 900px (`DESIGN §4.4`).

### 2.2 Mobile bottom nav (5 slots, glass)
```
Discover   ·   Trips   ·   [ AI FAB ]   ·   Map   ·   Profile
```
Center FAB = tri-stop AI orb → opens planner prompt. Active item = teal-700 + teal-50 icon pill (`DESIGN §13`).

### 2.3 Footer (`ft-` system, all pages)
Columns: **Product** (Plan, Discover, Umrah, Compare, Near Me) · **Company** (About, IslamicInfo family, Contact) · **Trust** (Affiliate disclosure, AI policy, Privacy → Trust Center) · **Legal** (Terms, Privacy Policy). Brand block carries the "POWERED BY CLAUDE" pill + family links (IslamicInfo · QuranlyAI · MosqueFinder).

---

## 3. Site Map (tree)

```
travellyai.com
├── / (index.html) ............... Landing — hero planner demo, featured trips, Umrah teaser, CTA
├── /onboarding .................. T01 — welcome → auth → profile → style → values/constraints
├── /planner ..................... T02 — NL prompt → itinerary JSON → render → "Save as trip"
├── /workspace ................... T03 — 3-pane (chat │ timeline │ map+budget); trip list when no id
│     └── ?trip={id} ............. a saved trip (Supabase, RLS)
├── /compare ..................... T05 — provider cards, affiliate deep-links, total-cost X-ray (v0)
├── /umrah ....................... T15 — 14-step ritual timeline, checklists, essentials
├── /discover .................... T16/T24 — destination/heritage cards (v0)
├── /near-me ..................... T25 — geolocation → nearby mosques/halal/malls (free data v0)
├── /settings .................... T20 — theme, units/currency, account, plans, agent perms (stub)
└── /trust-center ................ T20 — hub
      ├── /trust/affiliates ...... how ranking works (T20.3)
      ├── /trust/ai-policy ....... badging, confidence, provenance (T20.4)
      └── /trust/privacy ......... data minimization, sharing toggles (T20.5)
```

---

## 4. Core User Flows

Five MVP flows. Each is the **happy path + key branches**; error/empty states are specified in the owning PRD's §8.

### Flow 1 · Auth & Onboarding (T01)

```mermaid
flowchart TD
  A[Landing / any CTA] --> B[onboarding.html: Welcome]
  B --> C{Sign up or continue as guest?}
  C -->|Sign up| D[Auth: email or Google · Supabase T01.2]
  C -->|Guest| E[Skip auth — limited: cannot save]
  D --> F[Traveler profile T01.3: home airport, nationalities, languages, party size]
  E --> F
  F --> G[Travel style T01.4: budget tier, pace, vibe tags]
  G --> H[Values & constraints T01.5 — the CONSTRAINT VECTOR]
  H --> I[Dietary & allergy T01.6]
  I --> J[Accessibility T01.7]
  J --> K[Theme + units/currency/language T01.8]
  K --> L[Write profile row -> Supabase profiles]
  L --> M[Planner with profile pre-loaded]
```

**The constraint vector (T01.5)** is the payload every later module consumes: `{ halal_strictness, prayer_scheduling, dietary[], modesty/gender_facility, accessibility[], budget_tier, party_size }`. Persisted to `profiles` (see Database Schema doc). Guests hold it in `localStorage` until they sign up.

### Flow 2 · Plan a Trip (T02)

```mermaid
flowchart TD
  A[planner.html or hero prompt] --> B[NL prompt + quick-prompt chips T02.1]
  B --> C[Assemble brief = prompt + constraint vector T02.2]
  C --> D[Claude call via proxy -> itinerary JSON T02.3 · API-SPEC §2.2]
  D --> E{Valid JSON?}
  E -->|No| F[One repair retry -> else graceful error card]
  E -->|Yes| G[Render timeline cards T02.4 · mono costs/times]
  G --> H[AI badge + confidence/provenance chips T02.7]
  H --> I{Refine?}
  I -->|"swap ramen for veg"| J[Claude patch ops + budget delta T02.5 · §2.3]
  J --> G
  I -->|Looks good| K[Save as trip T02.9 -> Workspace/Supabase]
  K --> L{Signed in?}
  L -->|No| M[Prompt sign-up -> Flow 1 -> then save]
  L -->|Yes| N[Insert trips row -> open workspace?trip=id]
```

Hard rule: every planning call carries the constraint vector; halal/prayer constraints (where enabled) are passed as **hard** constraints (`CLAUDE §7`). No key in client — proxy only (D-008).

### Flow 3 · Workspace Edit Loop (T03)

```mermaid
flowchart TD
  A[workspace.html?trip=id] --> B[Load itinerary jsonb from Supabase]
  B --> C[3-pane: chat │ day-timeline │ map+budget T03.1]
  C --> D{User action}
  D -->|Chat edit| E[Claude patch ops T03.5 -> apply to JSON -> re-render + cost delta]
  D -->|Day tab| F[Switch active day timeline T03.3]
  D -->|Map| G[Leaflet day-route pins T03.7 · OSM attribution]
  D -->|Budget| H[Category bars + on-track indicator T03.6]
  E --> I[Auto-save -> trips.updated_at]
  I --> C
  C --> J[Share/export link T03.9]
```

### Flow 4 · Umrah Journey (T15 v0)

```mermaid
flowchart TD
  A[umrah.html] --> B[Hero: countdown pill + plan type T15.1]
  B --> C[14-step ritual timeline · complete/current states]
  C --> D[Tap step -> checklist + 'before you go' essentials T15.2]
  D --> E[Manasik guidance — opinion-tagged, scholar-routed, NEVER fatwa T15.3 · CLAUDE §12.8]
  C --> F[Things-to-know cards + budget template T15.4]
  F --> G[Prayer context via aladhan T09.1 + Haramain distance]
  G --> H[CTA: plan trip around Umrah -> Flow 2 with Umrah brief]
```

### Flow 5 · Near Me (T25 v0)

```mermaid
flowchart TD
  A[near-me.html or workspace 'nearest masjid'] --> B{Geolocation permission?}
  B -->|Granted| C[getCurrentPosition — one-shot only, no watchPosition D-006]
  B -->|Denied| D[Manual 'enter your area/city' fallback T25.2]
  C --> E[Category picker: Mosque · Halal food · Mall · Café · Pharmacy · ATM T25.3]
  D --> E
  E --> F[Query OSM Overpass + curated /data + MosqueFinder T25.4 · API-SPEC §4]
  F --> G[Claude near-me ranker vs constraint vector T25.6 · §2.4]
  G --> H[Results list + map · distance, walk-time, HCS badge, open-now T25.5/7]
  H --> I[Quick action: 'Nearest masjid now' + Qibla handoff T25.8]
```

HTTPS-only; no lat/lng in URLs or persisted server-side (D-006).

---

## 5. Cross-flow handoffs (the spine)

```
onboarding(constraint vector) ──► planner ──► workspace ──► [compare | near-me]
        │                            ▲            │
        └──────── settings edits ────┘            └──► trust-center (disclosures)
umrah ──► planner (Umrah brief)
```

- **T01 → everything:** constraint vector feeds T02/T08/T09/T25.
- **T02 ↔ T03:** planner emits the JSON the workspace renders/edits.
- **T08 (HCS) →** overlays planner, workspace, compare, near-me cards.
- **T09 (prayer) →** shapes planner output + near-me "before Maghrib" nudges.

---

## 6. Review checklist (before this doc is "done")
- [ ] Page slugs match `CLAUDE §3` (resolve `near-me.html` D-009).
- [ ] Nav order matches `TRAVELLYAI_DESIGN §13` exactly (locked).
- [ ] Every flow cites the owning PRD; no FRs restated here.
- [ ] Each flow has a guest vs. signed-in branch where saving is involved.
- [ ] Mirrors into `DECISIONS.md` for any structural choice (Near Me page).

*End of document — TravellyAI-Site-Map-and-User-Flows-v1.0.md*
