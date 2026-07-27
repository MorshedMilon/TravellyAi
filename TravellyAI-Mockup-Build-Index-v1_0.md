# TravellyAI — Mockup Build Index v1.0

**Purpose:** the page-by-page list of HTML mockups to build, in order. Work straight down the recommended build sequence; check each off as it's done.

**Governing rules (apply to every page):**
- **Names:** follow Master Module List **v1.3** exactly (Price Intelligence Engine, Live Compare, Live Pricing Dashboard, Trip Autopilot, Halal Core, Halal Score Engine → Halal Trust Score / "Halal Score", Halal Mode).
- **Framing:** follow `TravellyAI-POSITIONING-v1_0.md` (universal-first; **Halal Mode OFF by default**). Do **not** inherit the old "religion-first" intro still sitting in the v1.3 file.
- **Default state rule (D-010):** every core app screen's primary mockup shows **Halal Mode OFF**. Halal features appear only in the opt-in variant or on the dedicated halal pages.
- **Design:** per `TRAVELLYAI_DESIGN.md`. ⚠️ **D-003 (teal) is still open** — `#00696E` vs `#0A5E63` — so don't hard-lock final brand color until resolved.
- **Build method:** shell-extraction + chunk-append, surgical `str_replace`. Two shell anchors below define reusable blocks for everything after them.

**Legend:** `[ ]` todo · 🟢 MVP · 🔵 v1.x · 🟣 future · ⭐ headline · 🕌 Halal-layer (opt-in)

---

## Shell anchors (build these first — they define reusable blocks)
- **Public shell** → `index.html` (Group A #1). Defines nav, footer, background, reveal JS for all pre-login pages.
- **App shell** → `workspace.html` (Group C #1). Defines the logged-in chrome (sidebar, top bar, 3-pane grid) that every other app screen reuses.

---

## Group A · Public / pre-login (universal-first)

- [ ] **A1 · `index.html` — Landing** 🟢 ⭐ · *Public shell anchor*
  Universal hero (plan · price · predict · book), live-compare demo, capability cards. Halal appears as **one capability card**, never the hero. *In progress — finish to lock the public shell.*
- [ ] **A2 · `pricing.html` — Plans & Pricing (public)** 🟢
  Plan tiers, feature matrix. Halal features listed as included capabilities, not a separate "Muslim plan."
- [ ] **A3 · `how-it-works.html` — How It Works** 🔵
  The plan·price·predict·book flow explained; the "grounded in real market data" claim front and center.

---

## Group B · Auth & Onboarding

- [ ] **B1 · `auth.html` — Sign Up / Sign In (T00)** 🟢
  Email + OAuth, session entry. States: signup, login, reset. No personalization shown yet.
- [ ] **B2 · `onboarding.html` — Values Engine (T01)** 🟢 ⭐
  Traveler profile (home airport, passports, languages) + values vector (diet, accessibility, family/solo, budget, safety). **Halal Mode is ONE optional, skippable value among many** — default OFF. This is the highest-stakes screen for the repositioning.

---

## Group C · Core app — MVP (default state = Halal Mode OFF)

- [ ] **C1 · `workspace.html` — Trip Workspace (T03)** 🟢 ⭐ · *App shell anchor*
  3-pane: **Chat │ Timeline │ Map + Budget**. Live running total. Everything renders into here. Build this before the other app screens.
- [ ] **C2 · `planner.html` — Dream Journey Planner (T02)** 🟢
  Natural-language input → structured itinerary skeleton (legs, nights, candidates). Generates structure only — no prices. Entry point into the workspace.
- [ ] **C3 · `compare.html` — Live Compare (T05)** 🟢 ⭐
  Side-by-side provider prices (Booking, Expedia, airline direct) off the normalized model. Apples-to-apples true total. Real API framing — never fabricated numbers.
- [ ] **C4 · `near-me.html` — Near Me (T25)** 🟢 ⭐
  Location-aware cards (food, transit, accessible venues nearby). Default = universal POIs; halal POIs only when Halal Mode on.
- [ ] **C5 · `dashboard.html` — Live Pricing Dashboard (T06)** 🔵 ⭐
  "Stock-market style" view: observed low/high, 24h/7d trend, route avg; predicted best-time-to-book + confidence band. **Observed vs predicted labeled distinctly.** (v1.x, but build for the demo since it's headline.)
- [ ] **C6 · `trust-center.html` — Trust Center (T20)** 🟢
  Account, subscription/plans, data & privacy controls. Houses the **Halal Mode toggle** in settings.

---

## Group D · Halal layer (🕌 opt-in — these are the Halal Mode ON pages/variants)

- [ ] **D1 · `workspace-halal.html` — Workspace, Halal Mode ON (T08 surfacing)** 🟢 🕌 ⭐
  Same shell as C1 with the **Halal Trust Score** badges on venues + halal overlays visible. Shows the toggled-on state explicitly against the C1 default.
- [ ] **D2 · `halal-score.html` — Halal Trust Score detail (T08)** 🟢 🕌
  Venue detail panel: score breakdown (mosque proximity, prayer room, alcohol policy, datasets/reviews). "Halal Score" label in UI.
- [ ] **D3 · `prayer-scheduler.html` — Prayer & Fasting Scheduler (T09)** 🟢 🕌
  Opt-in overlay: prayer windows / fasting / Jumu'ah constraining the timeline. Off by default.
- [ ] **D4 · `hajj-umrah.html` — Hajj & Umrah Suite (T15)** 🟢 🕌 ⭐
  Flagship: 14-step journey, group tools, Nusuk integration, fiqh-aware guidance (no madhab framing). Reached only via Halal Mode / explicit entry.

---

## Backend services — NO mockup
- **T04 · Price Intelligence Engine** — data plumbing; surfaces *through* C3/C5/C1, no standalone page.
- **Halal Core** — shared service; surfaces *through* D1–D4, no standalone page.

---

## Later mockups (backlog — not in MVP sequence)
🔵 near-term: **T12** Trip Wallet · **T13** Budget Ledger (note: partly lives in the C1 Map+Budget pane) · **T21** Smart Packing · **T23** Visa Autopilot.
🟣 future: **T07** Trip Autopilot · **T10** Local Copilot · **T11** Safety & Access Radar · **T14** Offline Capsule · **T16** Heritage Circuits · **T17** Marketplace · **T18** Disruption Guardian · **T19** Ambient Layer · **T22** Concierge · **T24** Discovery Feed.

---

## Recommended build order (one-by-one)

1. **A1 Landing** — finish; locks the public shell.
2. **C1 Trip Workspace** — locks the app shell (do early; everything reuses it).
3. **B1 Auth** → **B2 Onboarding** — the entry funnel.
4. **C2 Planner** → **C3 Live Compare** → **C4 Near Me** — the core MVP loop.
5. **C6 Trust Center** — settings + Halal Mode toggle.
6. **D1 Workspace (Halal ON)** → **D2 Halal Score** → **D3 Prayer Scheduler** → **D4 Hajj & Umrah** — the opt-in layer, built off the C1 shell.
7. **C5 Live Pricing Dashboard** — headline polish.
8. **A2 Pricing**, **A3 How It Works** — public marketing fill-in.

Total MVP-relevant mockups: **A1–A2, B1–B2, C1–C6, D1–D4 = 14 pages** (A3 optional).

---

*Mockup Build Index v1.0 · follows Master Module List v1.3 + Positioning v1.0 · D-003 teal unresolved.*
