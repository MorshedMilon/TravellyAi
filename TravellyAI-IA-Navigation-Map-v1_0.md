# TravellyAI — Information Architecture & Navigation Map
### TravellyAI.com · Route Inventory, Site Map & Navigation Systems · v1.0

**Document:** TravellyAI-IA-Navigation-Map-v1.0.md
**Date:** June 16, 2026
**Owner:** Milan (solo founder · IslamicInfo.org network)
**Stage:** A — Foundations (first of the two base docs; the App Shell spec depends on this one)
**Source docs:** `CLAUDE-TravellyAI-v1.0.md` (§3 repo structure, §10 MVP pages), `TravellyAI-Master-Module-List-v1.0.md` (modules T01–T25), `TRAVELLYAI_DESIGN.md` (§13 nav & shell), `index.html` (mockup nav/footer markup), `DECISIONS.md`.
**Purpose:** The single authoritative map of *every place a user can be* in TravellyAI and *every way they move between those places* — routes, hierarchy, the three navigation systems (top nav, mobile bottom nav, footer), contextual entry points, and the route→module traceability that every page spec from T01 onward is written against. This doc is the contract the App Shell spec implements.

---

## 0. How to read this doc

- **Phase flags** match the Master Module List: 🟢 **MVP** (28-day build) · 🔵 **v1.x** (2027) · 🟣 **Vision** (2028–2030).
- **Routes** are the actual files shipped to GitHub Pages, kebab-case `.html` per `CLAUDE §4`.
- Where the mockup currently uses an **in-page hash anchor** (e.g. `#hajj`) but the repo defines a **dedicated page** (e.g. `umrah.html`), this doc names the **canonical** target and records the reconciliation in §11.
- Nothing here invents a module or feature; every route traces back to a module ID in §6.

---

## 1. Scope & principles

TravellyAI is a **multi-page app (MPA)** of single-file HTML pages on GitHub Pages — no router, no framework (`CLAUDE §2`). "Navigation" therefore means three things working together: real page loads between `.html` files, in-page anchor scrolling on long pages (the landing page especially), and a persistent shell (header + mobile bottom bar + footer) repeated on every page.

Five principles govern the IA:

1. **One job per page.** Each route owns one module's primary surface (planner.html = T02, workspace.html = T03). Secondary modules appear *inside* a page as components, not as new routes.
2. **The shell is constant.** Header nav order, the mobile bottom nav, the `ft-` footer system, and the theme toggle survive every page untouched (`CLAUDE §5.5`). Only the active state changes.
3. **Faith features are woven in, not walled off.** Halal/prayer/Hajj surfaces are reachable from primary nav and contextual entry points — not buried — but devotional framing stays scoped to the Hajj/Umrah route (`TRAVELLYAI_DESIGN §11`).
4. **Future routes are reserved, not built.** Vision-phase destinations (Marketplace, Insights, AR) get a named route and a placeholder now so links never dead-end and the map is stable.
5. **Honest, privacy-preserving links.** No precise location in URLs (`DECISIONS`, T25 geolocation rule); affiliate links are labeled at the component level, not hidden in routing.

---

## 2. Route inventory (the canonical page set)

These nine pages are the v1.0 MVP surface (`CLAUDE §10`). Each is a single `.html` file at the site root.

| # | Route (file) | Page name | Primary module | Phase | Auth |
|---|---|---|---|---|---|
| 01 | `index.html` | Landing (marketing) | — (entry) | 🟢 | Public |
| 02 | `onboarding.html` | Begin Your Journey | **T01** | 🟢 | Public → writes profile on sign-in |
| 03 | `planner.html` | AI Trip Planner | **T02** | 🟢 | Public to try; save needs auth |
| 04 | `workspace.html` | Trip Workspace | **T03** | 🟢 | Auth (RLS-scoped trips) |
| 05 | `compare.html` | Compare Engine (v0) | **T05** | 🟢 v0 | Public |
| 06 | `umrah.html` | Hajj & Umrah Flagship (v0) | **T15** | 🟢 v0 | Public |
| 07 | `discover.html` | Discover | **T16** (+ feed surface T24 later) | 🟢 | Public |
| 08 | `settings.html` | Settings, Plans & Trust Center | **T20** | 🟢 | Auth for account; policy pages public |
| 09 | `trust-center.html` | Trust Center hub (+ `/trust/` subpages) | **T20** | 🟢 | Public |

### 2.1 Trust Center subpages (`/trust/`)

`trust-center.html` is the hub; these are its child pages (`CLAUDE §3` notes "+ /trust/ subpages"). They map to T20 submodules:

| Route | Subpage | Module |
|---|---|---|
| `trust/affiliates.html` | How ranking & affiliates work | T20.3 |
| `trust/ai-policy.html` | AI badging, confidence & provenance | T20.4 |
| `trust/privacy.html` | Privacy & data-minimization controls | T20.5 |

### 2.2 Reserved future routes (placeholder now, built in phase order)

Named so nav/footer links never dead-end. Each ships as a "coming in v1.x / 2027" placeholder until its module enters the pipeline.

| Route (file) | Destination | Primary module | Phase |
|---|---|---|---|
| `near-me.html` | Near Me — location-aware discovery | **T25** | 🟢 v0 (ships in MVP — see §2.3) |
| `deals.html` | Deals Graph & dynamic pricing | T04 | 🔵 |
| `insights.html` | Predictive Travel Intelligence | T06 | 🔵 |
| `wallet.html` | Trip Wallet (documents/visas) | T12 | 🔵 |
| `ledger.html` | Budget Ledger | T13 | 🔵 |
| `packing.html` | Smart Packing Assistant | T21 | 🔵 |
| `visa.html` | Visa & Documentation Autopilot | T23 | 🔵 |
| `marketplace.html` | Community & Itinerary Marketplace | T17 | 🟣 |
| `concierge.html` | AI Travel Concierge (voice) | T22 | 🟣 |
| `feed.html` | Hyper-Personalized Discovery Feed | T24 | 🟣 |

### 2.3 Near Me is the MVP exception

`near-me.html` is the one headline-feature route outside the original nine that **ships a v0 in the 28-day MVP** (`Master Module List §5`), because location-aware discovery is core on-trip behavior and reuses the Workspace map (T03.7) + MosqueFinder data. It is reachable from the **mobile bottom nav "Map" slot** and the **"Nearest masjid now" quick action** (§5.3), not from the desktop top nav in v1.0.

---

## 3. Site map (hierarchy)

```
TravellyAI.com
│
├── index.html ............................. Landing (marketing, single scroll)
│     ├─ #hero ............................. prompt entry → planner
│     ├─ #featured ........................ Discover teaser → discover.html
│     ├─ #workspace ....................... Workspace teaser → workspace.html
│     ├─ #hajj ............................ Hajj/Umrah teaser → umrah.html
│     ├─ #insights ........................ Insights teaser → insights.html (v1.x)
│     ├─ #stories ......................... Marketplace teaser → marketplace.html (vision)
│     └─ #pricing ......................... Premium/plans → settings.html#plans
│
├── onboarding.html ........................ T01 · Begin Your Journey
│     └─ steps: welcome → profile → style → values/constraints → dietary → accessibility → done
│
├── planner.html ........................... T02 · AI Trip Planner
│     └─ "Save as trip" → workspace.html
│
├── workspace.html ......................... T03 · Trip Workspace (chat │ timeline │ map+budget)
│     ├─ trip list / load (T03.8)
│     └─ share/export (T03.9)
│
├── compare.html ........................... T05 · Compare Engine (v0)
│
├── umrah.html ............................. T15 · Hajj & Umrah (v0, 14-step)
│
├── discover.html .......................... T16 · Discover (feed surface = T24, v1.x)
│
├── near-me.html ........................... T25 · Near Me (v0, MVP)
│
├── settings.html .......................... T20 · Settings & Plans
│     ├─ #account, #preferences (theme/units/currency/lang)
│     └─ #plans ........................... T20.6 freemium tiers
│
└── trust-center.html ...................... T20 · Trust Center hub
      ├── trust/affiliates.html ........... T20.3
      ├── trust/ai-policy.html ............ T20.4
      └── trust/privacy.html .............. T20.5
```

---

## 4. Global navigation system #1 — Desktop top nav

Per `TRAVELLYAI_DESIGN §13` and the live mockup markup (`index.html` lines 978–986). Wordmark is `Travelly` + gold-italic `Ai`; logo mark is the rounded-square teal-gradient tile with a route arrow + gold dot. Collapses below **900px** (`@media` in mockup) into the mobile system (§5).

### 4.1 Link set, labels, and canonical targets

The mockup links point to landing-page anchors because index.html is currently the only built page. This table is the **canonical mapping** the App Shell must implement once the app pages exist: on the landing page the label scrolls to its section; **everywhere else** it loads the real page.

| Order | Label | On landing (anchor) | Canonical app route | Module | Phase |
|---|---|---|---|---|---|
| 1 | **Plan** | `#hero` | `planner.html` | T02 | 🟢 |
| 2 | **Discover** | `#featured` | `discover.html` | T16 | 🟢 |
| 3 | **My Trips** | `#workspace` | `workspace.html` | T03 | 🟢 |
| 4 | **Marketplace** | `#stories` | `marketplace.html` | T17 | 🟣 (placeholder) |
| 5 | **Insights** | `#insights` | `insights.html` | T06 | 🔵 (placeholder) |
| 6 | **Premium** | `#pricing` | `settings.html#plans` | T20.6 | 🟢 |

Actions (right side, constant): **theme toggle** (`#themeToggle`), ghost **"Sign in"** → auth (T01.2), primary **"Start free"** → `onboarding.html`.

### 4.2 Active-state & behavior rules

- Active link = `--accent-teal` text + a `1.5px` gold underline (`.nav-links a.active::after`, mockup line 223). Exactly one link is active per page.
- Page→active-link mapping: planner→Plan, workspace/My-Trips→My Trips, discover→Discover, umrah→(no top-nav slot in v1.0; reachable via Discover + footer + contextual links), settings/trust→(none active; these are utility routes).
- Placeholder routes (Marketplace, Insights) keep their nav slot but resolve to a "coming 2027" page; the label still highlights correctly so the shell logic needs no special-casing later.
- Theme toggle writes the shared `islamicinfo-theme` localStorage key (never renamed — `CLAUDE §12.13`); state persists across every page and the whole family.

---

## 5. Global navigation system #2 — Mobile bottom nav

Per `TRAVELLYAI_DESIGN §13`: 5 slots, glass + blur, appears below 900px. Center slot is the raised tri-stop AI orb FAB. Touch targets ≥ 40px (`§16`).

| Slot | Label | Target route | Module | Notes |
|---|---|---|---|---|
| 1 | **Discover** | `discover.html` | T16 | Active = `--teal-700` + `teal-50` icon pill |
| 2 | **Trips** | `workspace.html` | T03 | List/load enters here |
| 3 | **[FAB]** | `planner.html` | T02 | Raised orb; the primary "plan a trip" action |
| 4 | **Map** | `near-me.html` | T25 | On-trip "what's around me" surface |
| 5 | **Profile** | `settings.html` | T20 | Account, preferences, plans, trust links |

The FAB is the conversion anchor on mobile: it always opens the planner regardless of current page, mirroring the hero prompt on desktop.

---

## 6. Route → module/submodule traceability matrix

This is the assurance that **every route earns its place** and every MVP submodule has a home. (Full submodule detail lives in each PRD; this maps the surface only.)

| Route | Modules surfaced | Key submodules on this route |
|---|---|---|
| `index.html` | entry, T02 teaser, T08/T09 trust signals | hero prompt → T02.1; trust badges → T08.2 / T11 framing |
| `onboarding.html` | **T01** | T01.1–T01.8 (welcome→profile→style→values/constraints→dietary→accessibility→theme) |
| `planner.html` | **T02** (+ consumes T01, T08, T09) | T02.1–T02.9; constraint vector in from T01; HCS/prayer as constraints |
| `workspace.html` | **T03** (+ T08 overlay, T09 warnings) | T03.1–T03.9; map = T03.7 (reused by T25) |
| `compare.html` | **T05** (+ T08 overlay) | T05.1–T05.4, T05.7 (HCS on cards); live APIs T05.5 are v1.x |
| `umrah.html` | **T15** | T15.1–T15.3 in v0 (14-step, checklists, manasik); T15.4–T15.10 phase in |
| `discover.html` | **T16** (feed = T24 later) | T16.1–T16.6; one-tap "plan this" → planner (T16.6 → T02) |
| `near-me.html` | **T25** (+ T08, T09, T22) | T25.1–T25.8 in v0; T25.9 Google Places = v1.x |
| `settings.html` | **T20** | T20.1, T20.2, T20.6; agent perms T20.7 / notifs T20.8 as modules land |
| `trust-center.html` (+/trust/) | **T20** | T20.3 (affiliates), T20.4 (AI policy), T20.5 (privacy) |

---

## 7. Contextual & cross-page entry points

Not every path is a nav bar. These are the in-page links that stitch the journey together — and several are explicit cross-module dependencies from `Master Module List §6`.

- **Hero prompt → Planner.** The landing search bar submits straight into `planner.html` with the prompt prefilled (T02.1).
- **Planner → Workspace.** "Save as trip" hands the itinerary JSON to `workspace.html` (T02.9 → T03).
- **Discover card → Planner.** "Plan this" sends a feed/circuit item as the planning brief (T16.6 → T02).
- **"Nearest masjid now" quick action → Near Me.** One-tap from anywhere in the app opens `near-me.html` focused on mosques, with a Qibla handoff to T09.1 (T25.8). This is the one truly global contextual control besides the shell.
- **HCS badge → breakdown.** Any halal badge on compare/workspace cards expands its sourced breakdown in place (T08.2/T08.3) — no route change.
- **Compare deep-links → partner sites.** Labeled affiliate links open externally with a permanent "show all options incl. non-affiliate" toggle (T05.2/T05.3).
- **Premium / plan upsell → `settings.html#plans`.** Any "upgrade" CTA across pages resolves to the plans section (T20.6), never a separate paywall route.
- **Trust signals → Trust Center.** "How ranking works" / "AI confidence" microcopy links into the matching `/trust/` subpage.

---

## 8. Global navigation system #3 — Footer

Per the mockup `ft-` system (lines 1985–2055). Four link columns + brand + social + copyright + family strip. Identical on every page. Below 900px the brand spans full width (`ft-brand { grid-column: 1 / -1 }`).

| Column | Links (label → canonical route) |
|---|---|
| **Product** | Plan a trip → `planner.html` · Discover → `discover.html` · The workspace → `workspace.html` · Smart insights → `insights.html` (v1.x) · Premium → `settings.html#plans` |
| **Travel** | Hajj & Umrah `[Hub]` → `umrah.html` · Halal-friendly → `discover.html` (filtered) · Budget trips → `discover.html` (filtered) · City guides → `discover.html` · Insights → `insights.html` (v1.x) |
| **Company** | About · IslamicInfo family · Careers · Contact (static pages, phase as needed) |
| **Legal** | Privacy → `trust/privacy.html` · Terms · Pricing transparency → `trust/affiliates.html` · Trust & safety → `trust-center.html` |

Bottom strip: `© 2026 TravellyAi · All rights reserved.`, the IslamicInfo family strip, and X / Instagram / LinkedIn social icons. The `[Hub]` pill on Hajj & Umrah uses the `pill-new` style and is the footer's one emphasis marker.

---

## 9. URL, anchor & state conventions

- **Files:** kebab-case `.html`, lowercase, no spaces (`CLAUDE §4`). Subpages nest under `/trust/`.
- **In-page anchors:** lowercase, hyphenated, matching the section's `id` (`#featured`, `#workspace`, `#hajj`, `#insights`, `#stories`, `#pricing`). Used for the single-scroll landing page and for `settings.html#plans` / `settings.html#preferences`.
- **No state in the query string.** Never put precise location (lat/lng), trip data, or any personal data in URLs (`DECISIONS` geolocation rule; privacy doctrine T11.6). Near Me passes coordinates to the proxy only for the immediate query, never persisted or routed.
- **Trip identity:** saved trips load inside `workspace.html` from Supabase (RLS-scoped, T03.8); the trip id is not exposed as a public route in v1.0.
- **Theme/session:** the `islamicinfo-theme` localStorage key carries theme (and shared family session) across all routes; set on first paint to avoid a flash (mockup lines 2061–2068).
- **Freshness:** any page showing time-sensitive data (prices, hours, prayer times) renders a freshness timestamp at the component level (`CLAUDE §8`).

---

## 10. Accessibility, responsive & quality rules for navigation

Bound to `TRAVELLYAI_DESIGN §16` and the DoD (`CLAUDE §11`):

- **Breakpoint:** top nav links hide and the mobile bottom nav + FAB appear below **900px**. Tablet/desktop keep the top nav.
- **Touch targets ≥ 40px** on the bottom nav, FAB, and map controls.
- **Active state** is conveyed by colour **and** the gold underline (not colour alone), meeting WCAG AA; the active item also carries `aria-current="page"`.
- **Keyboard:** nav is a real `<nav>` with focusable `<a>`/`<button>`; visible focus rings; logical tab order header → main → footer.
- **Reduced motion:** the FAB and any nav transitions honour `prefers-reduced-motion` (no pulse/transform). No shimmer anywhere (`§12.5`, hard rule).
- **Labels:** icon-only controls (theme toggle, social, FAB) carry `aria-label`.

---

## 11. Open questions & decisions (mirror to DECISIONS.md)

1. **Landing anchors vs. app routes — RESOLVED here, log to DECISIONS.** The mockup's nav uses in-page anchors because index.html is the only built page. Canonical rule: **on the landing page a nav label scrolls to its section; on every other page the same label loads the dedicated route** (§4.1). The App Shell spec implements this as shared shell markup with per-page link targets. → *Proposed DECISIONS entry.*
2. **Umrah has no desktop top-nav slot in v1.0.** It's reachable via Discover, the footer `[Hub]` link, and contextual links — but not the six-item top nav. Confirm this is intended, or promote it (would push the nav to 7 items / re-order). → *Open for Milan.*
3. **Near Me on desktop.** v0 surfaces Near Me via the mobile bottom-nav "Map" slot and the global "Nearest masjid now" action. Desktop currently has no dedicated entry beyond contextual links — acceptable for an on-trip/mobile-first feature, or add a desktop affordance? → *Open.*
4. **Placeholder pages copy.** Reserved routes (Marketplace, Insights, etc.) need a consistent "coming 2027" placeholder template so links never dead-end. → *Define in the App Shell spec.*
5. **`settings.html` vs `trust-center.html` overlap.** Both map to T20; settings hosts account/preferences/plans, trust-center hosts the public-facing policy hub. Confirm the split (rather than folding trust pages under settings). → *Open.*

---

## 12. Definition of Done for this map

This IA is "done" (and the App Shell spec may begin) when:

- [x] Every MVP page in `CLAUDE §10` has a canonical route (§2).
- [x] Every route traces to a module ID, and every MVP submodule has a surface (§6).
- [x] All three nav systems are specified with **exact labels, order, targets, and active states** matching the mockup markup (§4, §5, §8).
- [x] Contextual cross-module entry points are enumerated (§7) and consistent with `Master Module List §6` dependencies.
- [x] URL/anchor/state/privacy conventions are stated (§9) and consistent with the geolocation/privacy decisions.
- [x] Accessibility & responsive nav rules tie to the DoD and design system (§10).
- [ ] Milan signs off on the five open questions in §11 (or they're logged to `DECISIONS.md` as resolved).

---

*End of document — TravellyAI-IA-Navigation-Map-v1.0.md · Stage A foundation. The App Shell spec is written directly against this map; any route or nav change here propagates there.*
