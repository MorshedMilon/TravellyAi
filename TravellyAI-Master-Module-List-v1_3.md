# TravellyAI — Master Module Index v1.3 (standalone SaaS)

**Positioning:** TravellyAI is a standalone SaaS travel decision platform. Users create an account, set a persistent traveler profile (home airport, passports, languages) and a values profile (halal strictness, diet, accessibility, family/solo, budget, safety), then describe dream journeys in natural language. The system analyzes live market data through a global Price Intelligence Engine to find, price, and explain the best options in front of the user.

The platform is universal, with a deep, best-in-class **Halal Core** so it functions as a true one-stop travel system for Muslims while remaining fully valuable to everyone else. Muslim users see the purpose immediately: **Halal Mode**, the **Halal Trust Score**, and a dedicated Hajj & Umrah suite.

---

## What changed in v1.3

Naming pass only — no architecture or scope change. T-codes stay locked.

1. **Faith Core → Halal Core.** The shared Islamic-logic service is renamed so the product reads as halal-specific, not generic multi-faith, the moment a Muslim user lands.
2. **Cleaner SaaS naming system** across Pricing Intelligence — *Engine* = backend logic, *Dashboard* = user-facing view, *Compare* = side-by-side, *Autopilot* = automated action:
   - **T04** Deals Graph & Total-Cost Engine → **Price Intelligence Engine**
   - **T06** Market View → **Live Pricing Dashboard**
   - **T07** Guardian Agent (Autopilot) → **Trip Autopilot**
   - **T05** Live Compare — unchanged.
3. **Halal user-facing vocabulary fixed.** T08's output is the **Halal Trust Score** ("Halal Score" in UI); the preference toggle in T01 is **Halal Mode**.

---

## What changed in v1.2

This revision is structural, not a scope change. T-codes are locked; names are unchanged. Three fixes:

1. **Added T00 · Account & Auth** as Layer 0. A SaaS needs a real foundation: every module assumes a `user_id`, so auth is the literal first build, not an implied side-effect of T01/T20.
2. **Defined a shared Halal Core service.** Halal scoring, prayer/fasting timing, and Hajj fiqh logic were spread across T08, T09, and T15. They are now implemented once in Halal Core and *consumed* by those modules — no triplicated prayer-time math or madhab framing.
3. **Carved a T04-v0 into the MVP.** Live Compare (T05), Halal Confidence (T08), and Near Me (T25) cannot show real prices or true total cost without a normalization layer underneath. T04-v0 (ingest → normalize → serve) ships in the MVP; the full historical graph stays v1.x.

The clean verb split that prevents module bleed:
- **T02 generates** the trip *structure* (legs, nights, candidates) — no prices.
- **T04 normalizes** live travel data into one cost model.
- **T05 compares** sources side-by-side off that model.
- **T06 shows** observed trends and (later) predictions.
- **T03 is the surface** where all of it is seen and edited.

---

## Legend

- 🟢 MVP — first SaaS release (login + core system)
- 🔵 v1.x — near-term expansion
- 🟣 Future — 2030 vision
- ⭐ Headline / must-have feature
- `v0` — thin MVP slice of a larger module

---

## Layer 0 · Platform Foundation

### T00 · Account & Auth 🟢 ⭐
**Role:** owns identity. Issues the `user_id` everything else depends on.
**How it works:** Supabase Auth — email/password + OAuth, session management, password reset, email verification. Establishes the authenticated context for the whole app. No personalization, planning, or pricing happens until a session exists.
**Depends on:** nothing (root).
**Consumed by:** every module.

---

## Layer 1 · Traveler Brain

### T01 · Values Engine 🟢 ⭐
**Role:** the values brain of the platform.
**How it works:** onboarding captures two persistent objects in Supabase:
- *Traveler profile* — home airport, passports, languages, accessibility needs.
- *Values vector* — halal strictness, diet (vegetarian/vegan/allergies), family vs solo, budget tier, risk tolerance, **Halal Mode** (the master toggle that switches on every Halal Core consumer).

This vector is injected into every downstream module as filters and ranking weights. Nothing personalizes without reading from T01 first.
**Depends on:** T00.
**Consumed by:** T02, T03, T05, T06, T08, T09, T11, T15, T25 (and all future personalization).

---

## Layer 2 · Planning Surface

### T02 · Dream Journey Planner 🟢
**Role:** **generates structure** from natural language.
**How it works:** user describes a dream trip ("10 days Japan, halal food, wheelchair-friendly, under $2000"). T02 + the T01 values vector produce a *structured itinerary skeleton* — legs, nights, candidate cities and activities. It outputs structure only and hands off to Layer 3 for all numbers. Halal/accessibility/safety constraints are applied as candidate filters at generation time.
**Depends on:** T00, T01. Halal Core (when Halal Mode is on).
**Consumed by:** T03, T04, T05.
**Note:** AI generation calls go Anthropic-direct for native prompt caching (D-008); OpenRouter is dev-time experimentation only.

### T03 · Trip Workspace 🟢 ⭐
**Role:** the main operating surface — **see and edit everything**.
**How it works:** the logged-in SaaS app view. 3-pane layout: **Chat │ Timeline │ Map + Budget**. Manages multiple trips, shows a live running total cost, and lets users adjust on the fly. Every other module renders *into* this surface — Live Compare results, Live Pricing Dashboard charts, Near Me cards, Halal Core overlays.
**Depends on:** T00, T01, T02 (structure), T04/T05 (prices), T06 (trends).
**Consumed by:** the user — this is the destination, not a dependency for others.

---

## Layer 3 · Pricing Intelligence
*The actual differentiator. All prices grounded in real API responses — never synthesized.*

### T04 · Price Intelligence Engine 🟢 v0 → 🔵 ⭐
**Role:** **normalizes** live travel data into one cost model — the engine room.
**How it works:**
- **v0 (MVP):** live ingestion → normalization → storage → serve. Pulls flights, hotels, trains, transfers, visas, eSIM into one schema and computes an itinerary's *true total cost*, not just headline ticket prices.
- **Full (v1.x):** historical price graph, route-level price memory — the foundation the Live Pricing Dashboard (T06) prediction needs.

**Depends on:** T00; provider/affiliate APIs (Amadeus, Duffel, Kiwi, Travelpayouts, etc.).
**Consumed by:** T05, T06, T08, T25, T13.

### T05 · Live Compare 🟢 ⭐
**Role:** **compares** sources side-by-side.
**How it works:** real-time prices across multiple providers/affiliates where terms permit — Booking, Expedia, airline direct, etc. — read off the T04 normalized model so totals are apples-to-apples. Shows the cross-provider advantage in one view.
**Depends on:** T04 (v0 minimum), T01 (ranking weights).
**Consumed by:** T03, T08 (halal-scored options inherit compare data).

### T06 · Live Pricing Dashboard 🔵 ⭐
**Role:** **shows** trend and prediction dashboards — the "stock-market style" view.
**How it works:** per route/trip dashboard.
- *Observed (ships with data):* today's low/high, 24h/7d trend, route average.
- *Predicted (once T04 history exists):* likely change, best time to book, confidence band.

Hard rule: observed and predicted are labeled distinctly and never blended.
**Depends on:** T04 full graph (needs history).
**Consumed by:** T03.
**Decision note:** TravellyAI is the one product in the ecosystem where urgency/scarcity/conversion copy is permitted (D-001). "Best time to book" is legitimate *only* when it reflects real model output — never manufactured scarcity.

### T07 · Trip Autopilot 🟣
**Role:** acts on price rules on the user's behalf, within limits.
**How it works:** rules like "book if price drops below X," executed via affiliate APIs where supported. Sits on T04/T05/T06. Out of MVP scope.
**Depends on:** T04, T05, T06.

---

## Layer 4 · Halal Core
*Shared service — implemented once, consumed by T08/T09/T15/T16/T25. No halal or prayer logic lives anywhere else.*

### Halal Core (shared service)
**Role:** the single source of truth for Islamic logic, branded **Halal Core** so its purpose is obvious to users.
**Provides:** prayer-time computation (Aladhan-grounded), Qibla, Ramadan/fasting windows, Jumu'ah handling, mosque/prayer-room datasets, halal scoring primitives, and fiqh-aware guidance. **No madhab framing** — consistent with the IslamicInfo inheritance-calculator precedent. Any module needing prayer windows or halal data calls Halal Core; none reimplement it.
**Depends on:** T00, T01 (halal strictness + Halal Mode).
**Consumed by:** T08, T09, T15, T16, T25.

### T08 · Halal Score Engine (Halal Trust Score) 🟢 v0 → 🔵 ⭐
**Role:** produces the **Halal Trust Score** ("Halal Score" in UI) for hotels, restaurants, activities. Flagship halal feature.
**How it works:** combines mosque proximity, prayer-room availability, alcohol policy, datasets, and reviews (via Halal Core primitives + T04 venue data) into a single Halal Trust Score. v0 scores core categories; v1.x deepens datasets and review signals.
**Depends on:** Halal Core, T04, T01.
**Consumed by:** T02, T03, T05, T25.

### T09 · Prayer & Fasting Scheduler 🟢 v0 → 🔵
**Role:** constrains itinerary *timing* around prayer/fasting windows. Optional, tied to Halal Mode.
**How it works:** when Halal Mode is on in T01, reads prayer windows / fasting / Jumu'ah from Halal Core and constrains T02 structure and T03 timeline. Off by default for general users.
**Depends on:** Halal Core, T01, T02/T03.

### T15 · Hajj & Umrah Suite 🟢 v0 → 🔵 ⭐
**Role:** end-to-end Hajj/Umrah planning and execution — the deep specialty.
**How it works:** 14-step journey, group tools, Nusuk integration, fiqh-aware guidance (no madhab framing). v0 ships the journey structure + core guidance; v1.x adds group coordination and Nusuk depth.
**Depends on:** Halal Core, T01, T02, T04 (pricing the package).

### T16 · Islamic Heritage Circuits 🟣
**Role:** discovery layer for Islamic sites and heritage routes.
**Depends on:** Halal Core, T24 (feed).

---

## Layer 5 · Context Overlays
*Filters and warnings layered onto the itinerary.*

### T25 · Near Me 🟢 v0 → 🔵 ⭐
**Role:** location-aware discovery around the user *now*.
**How it works:** surfaces halal food, mosques, prayer rooms, accessible venues near current location, scored through T08 and priced/normalized through T04. v0 covers halal + mosque + accessibility basics.
**Depends on:** T04, T08, Halal Core, device location.
**Consumed by:** T03.

### T10 · Local Copilot 🟣
**Role:** real-time translation + fair-price checks (taxis, tours) against local norms.

### T11 · Safety & Access Radar 🟣
**Role:** neighborhood safety, accessibility constraints, women-safety indicators — surfaced as filters/warnings.
**Consumed by:** T02, T03, T05.

---

## Layer 6 · Trip Operations

### T12 · Trip Wallet 🔵
Docs, visas, and confirmations in one place. **Depends on:** T00.

### T13 · Budget Ledger 🔵
Planned vs actual spend tracking. **Depends on:** T04 (cost model), T03.

### T21 · Smart Packing Assistant 🔵
Profile + destination + weather → packing list. **Depends on:** T01, T02.

### T14 · Offline Trip Capsule 🟣
Downloadable offline trip pack. **Depends on:** T03.

### T23 · Visa & Documentation Autopilot 🔵
Requirement lookup + application guidance per passport. **Depends on:** T01 (passports), T04 (visa cost feed).

---

## Layer 7 · Platform & Growth

### T20 · Trust Center (Settings & Plans) 🟢
**Role:** account, subscription, data/privacy controls.
**How it works:** owns plan management and all auth-adjacent settings on top of T00. Ships in MVP.
**Depends on:** T00, T01.

### T22 · AI Concierge (24/7) 🟣
Always-on assistant across trips.

### T24 · Hyper-Personalized Discovery Feed 🟣
Profile-driven inspiration feed. **Feeds:** T16.

### T17 · Community & Itinerary Marketplace 🟣
Share/sell itineraries.

### T18 · Disruption Guardian 🟣
Monitors and reroutes on delays/cancellations. **Depends on:** T04, T07.

### T19 · Ambient Layer (AR, Voice, Wearables) 🟣
Surface-level expansion across devices.

---

## Dependency spine (read top-down)

```
T00 Auth
 └─ T01 Values Engine (Halal Mode lives here)
     ├─ T02 Planner ──────────generates structure──┐
     │                                              │
     ├─ T04 Price Intelligence ──normalizes data───┤
     │     ├─ T05 Live Compare ──────────compares──┤
     │     ├─ T06 Live Pricing Dashboard ──trends──┤
     │     ├─ T07 Trip Autopilot (future)          │
     │     └─ T13 Budget Ledger                     │
     │                                              ▼
     ├─ Halal Core ──┬─ T08 Halal Score ──────► T03 Trip Workspace
     │               ├─ T09 Prayer/Fasting       (see + edit everything)
     │               ├─ T15 Hajj & Umrah
     │               └─ T16 Heritage
     ├─ T25 Near Me (T04 + T08 + Halal Core)
     └─ T20 Trust Center
```

---

## MVP build order

1. **T00** — Account & Auth (foundation; everything assumes `user_id`).
2. **T01** — Values Engine (the vector everything reads).
3. **T04-v0** — Price Intelligence Engine: ingest + normalize + serve (the data plumbing).
4. **T05 + T08-v0 + T25-v0** — the things users actually see, all consuming T04.
5. **T02 + T03** — Planner generates structure into the Workspace surface.
6. **T20** — Trust Center / plans.

Everything 🔵 / 🟣 layers on after this spine is live.

---

## Cross-cutting decisions (TravellyAI-specific)

- **D-001** — urgency/scarcity/conversion copy is *permitted* here (unlike the rest of the IslamicInfo ecosystem), but only when grounded in real T06 model output.
- **D-003 (open)** — canonical brand teal `#00696E` (from mockup) vs `#0A5E63` elsewhere. Needs confirmation.
- **D-008** — AI production calls go Anthropic-direct (native prompt caching); OpenRouter is dev-time only.
- **Fiqh framing** — no madhab framing anywhere in Halal Core, consistent with the inheritance-calculator precedent.

---

*v1.3 · standalone SaaS · T-codes locked · stack: vanilla HTML/CSS/JS, GitHub Pages, Supabase.*
