# DECISIONS.md
### TravellyAI.com — Decision & Override Log

**Purpose:** The permanent record of intentional decisions, scope cuts, and rules that **override** `CLAUDE-TravellyAI-v1.0.md`. If a governance doc and reality disagree, the resolution is recorded here. Append-only; never delete an entry — supersede it with a new one.

**Format:** `D-NNN · date · status · decision · rationale · affects`

---

## D-001 · 2026-06-13 · LOCKED
**Decision:** TravellyAI runs on its **own ruleset** and does **not** inherit the IslamicInfo ecosystem copy restrictions.
**Detail:** Urgency, scarcity, and persuasion copy ("book now," "prices rising," "X rooms left," countdowns, conversion CTAs) are **allowed and AI-driven**. The blanket "no urgency / informational-framing-only" rule does **not** apply to this site.
**Guardrail kept:** displayed urgency/scarcity must reflect **real signals** (real price moves, real availability) — honest urgency, not fabricated — so it stays credible.
**Rationale:** Founder decision (Milan): the model is the expert and should decide when urgency helps the traveler; TravellyAI is a standalone commercial product, not an ecosystem content page.
**Affects:** `CLAUDE-TravellyAI-v1.0.md §6`, all copy/UX. Supersedes the ecosystem "no urgency copy" rule for this repo only.

## D-002 · 2026-06-13 · LOCKED
**Decision:** **Kept** from the ecosystem (because they power features or protect the brand): the locked design system (3 fonts, teal/gold/terracotta, 0.5px hairlines, **no shimmer**, dark/light themes, `islamicinfo-theme` localStorage key); **AI badging with confidence + provenance** (treated as a feature); **source-grounded halal data**; **opinion-tagged fiqh + scholar routing / no fatwa language**; **transparent affiliates + privacy doctrine**.
**Rationale:** These are either feature enablers (badging renders the predictive cards) or the brand moat (verifiable halal data, respectful fiqh).
**Affects:** `CLAUDE-TravellyAI-v1.0.md §6.1`, `TRAVELLYAI_DESIGN.md`.

## D-003 · 2026-06-13 · OPEN — needs Milan's call
**Decision (pending):** Canonical brand **teal** value.
**Conflict:** `TRAVELLYAI_DESIGN.md` + mockup (`travellyai_design_v2.html`) use **`#00696E`**; the build plan's A2 line referenced the ecosystem teal **`#0A5E63`**.
**Current state:** All docs built so far use **`#00696E`** (mockup-true).
**Action needed:** Confirm `#00696E` (recommended — matches the actual mockup) or standardize on `#0A5E63`. On confirmation, patch `TRAVELLYAI_DESIGN.md`, `CLAUDE-TravellyAI-v1.0.md`, and the `travellyai-brand` SKILL together.
**Affects:** design tokens across all pages.

## D-004 · 2026-06-13 · LOCKED
**Decision:** Added modules **T21–T24** (Smart Packing, AI Travel Concierge, Visa & Documentation Autopilot, Hyper-Personalized Discovery Feed) as first-class modules so every headline feature Milan listed is traceable rather than buried. Enriched **T06** (event-collision detection) and **T19** (AR City Navigation cluster).
**Rationale:** Founder asked that all listed features be explicitly present in the module list.
**Affects:** `TravellyAI-Master-Module-List-v1.0.md`.

## D-005 · 2026-06-13 · LOCKED
**Decision:** Added module **T25 — Near Me (Location-Aware Discovery)** as a first-class module, with a **v0 shipping in the v1.0 MVP** (the only headline-feature module to do so).
**Rationale:** Location-aware "what's around me now" (mosques, halal food, malls, shops) is core on-trip behavior, and the mosque half **reuses MosqueFinder.net** data + the existing Workspace map component — low cost, high value.
**Affects:** `TravellyAI-Master-Module-List-v1.0.md §2–§7`.

## D-006 · 2026-06-13 · LOCKED
**Decision:** **Near Me location detection = browser Geolocation API, one-shot only.** No continuous tracking (`watchPosition`). Permission-denied fallback = manual area/city input. HTTPS-only. No precise coordinates in URLs or persisted server-side.
**Rationale:** "Google detects location" is a misconception — the browser prompts and returns coordinates with consent. One-shot honors the T11.6 privacy doctrine and keeps the brand's trust positioning intact.
**Affects:** `CLAUDE-TravellyAI-v1.0.md §8.1`, T25.1/T25.2.

## D-007 · 2026-06-13 · LOCKED (revisit at v1.x)
**Decision:** **Near Me nearby-data source for MVP = free stack:** OSM **Overpass API** + curated halal `/data/cities/*.json` + **MosqueFinder.net** data. **Google Places "Nearby Search" is deferred to v1.x.**
**Rationale:** Google Places gives richer ratings/photos/reliable open-now/popular-times, but it is **paid after the free monthly credit** and would break the zero-cost MVP architecture. Ship free first; enrich later once revenue/usage justifies it.
**Revisit trigger:** post-launch, when usage or revenue supports paid API spend.
**Affects:** T25.4 (MVP) and T25.9 (v1.x enrichment).

## D-008 · 2026-06-13 · LOCKED
**Decision:** **Production AI calls go Anthropic-direct** (`api.anthropic.com`, via the serverless proxy). **OpenRouter is kept for dev-time model experimentation and optional fallback only** — not the default production path.
**Rationale:** Anthropic-direct gives native **prompt caching** on the repeated planner system prompt (meaningful cost saving), lowest latency, and the shortest data path for traveler data (fits the trust brand). OpenRouter matches provider token rates but adds a ~5.5% credit-purchase fee, uses an OpenAI-shaped endpoint that would require rewriting `API-SPEC.md §2`, and inserts an extra hop. Cost difference at MVP volume is pennies, so the decision is made on caching + latency + data path, not price.
**Implementation:** Proxy built with a thin provider abstraction (`PROVIDER=anthropic|openrouter` flag) so it can flip without touching pages; **ships set to `anthropic`**. Founder (Milan) chose the recommended option; no app-setup change required.
**Note:** This is separate from using OpenRouter inside **Claude Code** for dev multi-model work, which continues unchanged.
**Affects:** `API-SPEC.md §2`, the proxy, T02/T03/T06/T21/T22/T25.

---

## D-009 · 2026-06-16 · LOCKED
**Decision:** The theme/session localStorage key is **`islamicinfo-theme`** across every TravellyAI page. The mockup's `travellyai-theme` is a **deviation to correct** when the App Shell partial is built.
**Conflict:** `CLAUDE §6.1`/`§12.13` and `Master Module List §0` mandate `islamicinfo-theme` and forbid renaming it; the mockup (`index.html`, theme script) actually ships `travellyai-theme`.
**Resolution basis:** This does **not** re-open a question — **D-002 already LOCKED `islamicinfo-theme`** as kept from the ecosystem ("shared theme/session across the family"). Governance wins over the mockup (`CLAUDE §0`: this file wins; the mockup is read-only *reference*, not authoritative). D-009 simply **enforces D-002** against the mockup.
**Migration cost:** None. TravellyAI is **pre-launch** (28-day MVP build started 2026-06-15), so no production user has persisted a preference under `travellyai-theme`; the rename is free now and gets more expensive every day after launch.
**Implementation:** In the App Shell theme script, set `var KEY = 'islamicinfo-theme';`. Patch the mockup's `travellyai-theme` → `islamicinfo-theme` via `str_replace` (the one occurrence in `index.html`). Every page inherits the shared key so theme/sign-in carry across IslamicInfo / QuranlyAI / MosqueFinder.
**Rationale:** Cross-family shared theme/session is the whole point of the shared key (D-002); a per-site key would silently break it.
**Affects:** `App-Shell-Spec §6` (resolves §11 item 1), `T01 PRD`/`Tech-Spec` (resolves OQ-T01-1, T01.8 `prefs.theme`), `index.html` theme script, `CLAUDE §6.1/§12.13`. Enforces D-002.

## D-010 · 2026-06-16 · LOCKED (additive-extensible)
**Decision:** Lock the **T01 constraint-vector enum contract** — the fixed string values T02 (planner), T08 (HCS), T09 (scheduler), and T23 (visa) parse. These are the canonical values; pages, prompts, and schemas use them verbatim.
**Enum sets:**
```
budget_tier      : budget | mid | premium | luxury
pace             : relaxed | balanced | packed
halal_strictness : none | flexible | strict | certified_only
modesty          : family_area | gender_facilities                 (multi)
dietary          : halal | gluten_free | vegetarian | vegan | nut_allergy | shellfish_allergy | dairy_free  (multi)
accessibility    : step_free | elder_pace | wheelchair_routing      (multi)
vibes            : beach | adventure | foodie | family | wellness | culture | nightlife | nature  (multi)
nationalities    : ISO 3166-1 alpha-2 codes (e.g. GB, PK)           (multi)  ← resolves OQ-T01-5
languages        : ISO 639-1 codes (e.g. en, ur)                    (multi)
```
**Defaults (least-restrictive, opt-in faith settings):** `halal_strictness:'none'`, `prayer_scheduling:false`, all multi-arrays empty (`CLAUDE §6`, inclusivity — T01 PRD G3/G6).
**Change rule:** **Additive only without a new decision** — appending a value to a multi-select list (e.g. a new `dietary` or `vibes` option) is allowed and non-breaking. **Renaming or removing** any value, or changing a single-select set, **requires a superseding decision** (it breaks the T02/T08/T09 contract).
**Rationale:** Downstream MVP modules can't be written against a moving target; a stable enum contract lets T02/T08/T09 parse confidently and keeps the planner brief clean. ISO codes make `nationalities`/`languages` machine-usable for T23 visa lookups.
**Affects:** `T01 Tech-Spec §4` + `T01 PRD §6.2` (resolves OQ-T01-3, OQ-T01-5), `API-SPEC §2.1` (constraint vector), `validate-vector.mjs` CI gate, T02/T08/T09/T23 parsers.

## D-011 · 2026-06-16 · LOCKED (v1.0 layout — reversible)
**Decision:** The **desktop top nav stays at the 6 mockup items** — **Plan · Discover · My Trips · Marketplace · Insights · Premium** — for v1.0. **Hajj/Umrah and Near Me do NOT get desktop top-nav slots.**
**Detail:**
- **Hajj & Umrah (T15)** is reached via the footer `[Hub]` link, the Discover hub, and contextual entry points — not a 7th nav item.
- **Near Me (T25)** is reached via the **mobile bottom-nav "Map" slot** and the **global "Nearest masjid now" quick action** (`IA map §5/§7`); on desktop it surfaces via contextual controls in Workspace/Discover, not a top-nav slot.
**Rationale:** (1) The mockup nav is balanced at 6 and `.nav-links` is a locked, shipped structure; a 7th item crowds it and pushes the 900px collapse earlier. (2) Hajj/Umrah is already prominently surfaced (footer Hub pill + Discover + contextual). (3) Near Me is on-trip, **mobile-primary** behavior — a desktop top-nav slot is low-value in v1.0.
**Reversibility:** The nav lives in the **App Shell partial**; adding a slot later is a single `str_replace` patch applied across pages (`App-Shell §9`). This is a cheap, reversible v1.0 layout call, not a structural commitment — Milan may supersede.
**Affects:** `IA map §4/§11` (resolves items 2–3), `App-Shell §2.3/§11 item 5`, the shell nav markup, per-page active-state table (`App-Shell §9.3`).

## D-012 · 2026-06-18 · LOCKED (Discover MVP scope)
**Decision:** MVP `discover.html` ships as a **universal destination-discovery hub** — a browseable, filterable grid of destination/collection cards with themed rails and a one-tap **"Plan this"** handoff into the planner (T02). It is **universal-first**: it serves everyone with Halal Mode off, and halal-friendly is just one filter (not the framing).
**Deferred to v1.x (explicitly not MVP):**
- The narrow **Islamic Heritage Circuits** reading of T16 (the original religion-first interpretation).
- The **personalized / AI-curated discovery feed (T24)**.
**Rationale:** A universal hub is the broadest-value, lowest-risk v1.0 surface and keeps Discover honest (no fabricated destinations or prices). Heritage circuits and a personalized feed are richer, later phases that depend on content curation and behavioral data not present at MVP; shipping them as stubs would over-promise. This matches the universal-first stance of D-014.
**Reversibility:** Adding heritage circuits or the T24 feed later is additive — new card types/rails in the same shell, no structural change to `discover.html`.
**Affects:** `T16` PRD / Tech-Spec / Functional (`discover.html`), T02 (handoff target), T24 (deferred). Consistent with D-014 (universal-first) and D-011 (Discover reachable from top nav; Hajj/Umrah contextual *from* Discover, not a forced slot).

## D-013 · 2026-06-20 · LOCKED (auth session default + prayer-time method table)
**Decision:** Resolves the two open questions the specs tagged "log D-013."

**(a) Session length — resolves `T00 OQ-T00-2`.** Sessions use a **7-day rolling refresh**: each active use extends the window; **no persistent "remember me" / indefinite session**. After 7 days of inactivity the user re-authenticates.
**Rationale:** Travel accounts hold itineraries and (later) billing; a bounded rolling window balances convenience against shared-device risk (hotel lobbies, family tablets). Set in Supabase Auth config — no client storage of long-lived tokens.

**(b) Default prayer-time calculation `method` by region — resolves `HalalCore OQ-HC-2`.** Default the aladhan `method` from the user's locale/region, user-overridable in T09 settings:
```
KSA / Haramain (Makkah, Madinah)     → Umm al-Qura
North America (US, CA)               → ISNA
Everywhere else (default fallback)   → Muslim World League (MWL)
```
**Rationale:** These are the most widely recognized regional defaults; a sensible auto-default avoids forcing a config choice on first use, while the override keeps it correct for users who follow a different convention. Asr `school` stays a separate neutral "standard / later" toggle (no madhab labels — per HalalCore OQ-HC-1 / D-013 is method only, not school).

**Guardrail:** Both are **defaults**, not locks on the user — session length is a config value; the prayer method is overridable. Changing either default later is a config edit, not a schema change.
**Affects:** `T00 Tech-Spec/PRD` (Supabase Auth session config), `HalalCore Tech-Spec/PRD §method`, `T09` Prayer & Fasting Scheduler (method default + override UI), `API-SPEC §7` (aladhan `method` param).

## D-014 · 2026-06-17 · LOCKED
> *Renumber note: originally drafted as "D-010"; D-010 was already in use for the T01 enum contract across the spec corpus, so this repositioning decision is logged as D-014. The 3 references that cited it as "D-010" (`POSITIONING.md`, `TASKS.md`) were updated.*

**Decision:** TravellyAI is positioned as a universal AI travel-intelligence platform for all travelers. Halal capabilities (Halal Core → Halal Trust Score, Prayer & Fasting Scheduler, Hajj & Umrah suite) are an **opt-in layer behind Halal Mode, default OFF** — a highlighted capability, not the product identity.
**Rationale:** The original concept inherited a religion-first framing from the IslamicInfo.org ecosystem that narrowed the addressable market. The halal depth is a differentiator, not the positioning; surfacing it by default made the public product read as built only for Muslims.
**Canonical positioning:** see `TravellyAI-POSITIONING-v1_0.md` (frozen). The canonical paragraph is quoted verbatim in all PRD intros, the master rules file, and top-level docs.
**Supersedes:** any prior artifact positioning TravellyAI primarily as a Muslim-focused travel platform.
**Consequences:**
- Triggers the repositioning pass tracked in this session's `TASKS.md` (Phases 1–5).
- T08/T09/T15 reframed as opt-in behind Halal Mode; default product never calls halal/prayer endpoints.
- Landing page + onboarding rebuilt universal-first; halal becomes a capability card, not the hero.
**Relationships:** Pairs with **D-001** (urgency/conversion copy permitted); independent of **D-003** (canonical teal — still open); consistent with **D-008** (AI production calls Anthropic-direct).
**Guardrail:** Changes the *default visibility and framing* of halal features only. It does **not** reduce their depth or quality — that depth remains a core differentiator.
**Affects:** `POSITIONING v1.0`, all PRD intros, `CLAUDE.md`, `Master Module List v1.3`.

## D-015 · 2026-06-18 · LOCKED (design-system look overhaul — reversible per-theme default)
> *Renumber note: originally drafted as "D-012"; D-012 is held by the Discover-scope decision in the spec corpus, so the design-system overhaul is logged as D-015.*

**Decision:** TravellyAI adopts the **QuranlyAI premium look** across all pages, captured in `TRAVELLYAI_DESIGN.md v1.1` (values later made exact by D-016). Three changes:
1. **Dark is the default theme.** Both dark and light remain first-class and ship as **sibling `[data-theme]` blocks, never merged**. First paint sets the theme before render. Persistence key stays **`islamicinfo-theme`** (unchanged — D-002/D-009).
2. **Global atmospheric background system** on every page (`DESIGN §5.0`): fixed `.bg-canvas` (base surface → ambient teal/gold radial glow → theme texture: faint geometric tile in light, generated starfield in dark → optional hero orbs), with all content in a `z-index:1` shell.
3. **Full family token scale + dramatic type scale** (`DESIGN §2, §3`): teal 50–950 / gold 200–700, dark+light sibling blocks, `--elev-*` ladder, `--ease-*` tokens; fluid `clamp()` heroes at weight 500.
**Kept (TravellyAI identity, NOT imported from QuranlyAI):** product name/domain/voice, **JetBrains Mono** numerics (no Amiri/Arabic system), **terracotta + sage** travel accents, shipped CSS class names, the six-item nav (D-011), and the `islamicinfo-theme` key.
**Rationale:** v1.0 rendered light-first and flat, reading as "islamicinfo.org corporate" rather than the intended premium feel. Dark-default + atmospheric canvas + dramatic type are the levers that create the premium look; they are separable from QuranlyAI's brand (name, Bismillah, Arabic, Mushaf), which were deliberately NOT imported.
**Reversibility:** The per-theme **default** (dark vs light) is a one-line call in the first-paint script + `<html data-theme>` and can be flipped without structural change. The background system and token scale are additive and theme-aware.
**Affects / follow-ups:** `TRAVELLYAI_DESIGN.md` → **v1.1** (section numbers preserved); `CLAUDE.md §5.1` design-lock — adds "dark default; atmospheric background on every page"; **`index.html` re-stamp** (flip first-paint default to `dark`, add `.bg-canvas` + `.shell`, confirm both themes pass DoD; surgical `str_replace` only); `App-Shell-Spec` notes dark-default + background layer.
**Supersedes:** the v1.0 "light-first on marketing surfaces" stance only. All other locked rules (3 fonts, teal/gold, 0.5px hairlines, no shimmer, no fatwa) stand.

## D-016 · 2026-06-18 · LOCKED (two-tier source of truth + value-extracted design doc)
> *Renumber note: originally drafted as "D-013" (and referenced by `CLAUDE-md-patch-D013.md`); D-013 is reserved for the HalalCore/Auth open questions, so the two-tier governance decision is logged as D-016. `CLAUDE.md` was patched per this decision.*

**Decision:** TravellyAI's design governance moves to a **two-tier source of truth**:
1. **Visual ground truth = the shipped `index.html`** (TravellyAI's own reference implementation).
2. **`TRAVELLYAI_DESIGN.md` v1.2** governs **tokens, rules, voice, and forbidden patterns**, with values **extracted from the reference** (not prose approximations).

On conflict: **`index.html` wins on look; `TRAVELLYAI_DESIGN.md` wins on rules.** Because the doc is extracted from the page, they should not diverge — if they do, re-extract the doc.
**Problem this fixes:** Builds driven only by a prose design doc filled the doc's unavoidable gaps (spacing rhythm, layering, gestalt) with generic priors, producing the "islamicinfo.org corporate" drift. A complete reference implementation leaves no gaps.
**What was done:**
- `TRAVELLYAI_DESIGN.md` → **v1.2**: every token, glass, type, spacing, and background value replaced with **real values extracted from the verified reference**, plus a `prefers-reduced-motion` guard the reference had omitted (TravellyAI requires it).
- `CLAUDE.md` → patched to the two-tier model, a "source of truth, in order" block, and a reusable **per-page build-prompt template**.
**Kept (TravellyAI identity):** name/domain/voice, **JetBrains Mono** numerics, **terracotta + sage** accents, the `islamicinfo-theme` key, "Halal Trust Score" vocabulary (v1.3), shipped class names.
**Supersedes:** the v1.0/v1.1 "design doc is the sole source of truth" framing and prose-approximated token values. Retire v1.0/v1.1 copies of `TRAVELLYAI_DESIGN.md`. **D-015's** substance (dark default, atmospheric background, dramatic type) stands and is now captured with exact values.
**Affects / follow-ups:** Specs/App-Shell that cite the design doc **by version number** → bump to **v1.2**; `DEFINITION-OF-DONE.md` → include "visually matches `index.html`" alongside both-themes / reduced-motion / zero-console-error gates; no PRD/Tech-Spec **content** rewrite required.

---

> **Numbering reconciliation (2026-06-20):** D-009/D-010/D-011 appended verbatim from the staged fragments (match the spec corpus). D-012 and D-013 were kept on their spec-cited numbers to preserve existing citations (`T16` Discover scope; `T00`/`HalalCore` open questions) and have since been ratified (D-012 records the in-force Discover scope; D-013 resolves the auth-session + prayer-method questions). The three staged decisions that had drafted-but-colliding numbers were logged at the next free numbers — **D-014** (was "D-010" repositioning), **D-015** (was "D-012" design overhaul), **D-016** (was "D-013" two-tier). Stray references updated: `POSITIONING.md`, `TASKS.md`. Note: the `T04` placeholder "log D-014" (price v0 scope) is now stale — its decision should take the next free number (`D-017+`) when ratified.

*Append new decisions below as `D-017…`. Supersede, don't delete.*
