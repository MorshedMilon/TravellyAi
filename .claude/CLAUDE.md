# CLAUDE.md — TravellyAI

**Auto-loaded by Claude Code at the start of every session in this repo.** This is the operating contract. If any instruction elsewhere conflicts with this file, **this file wins** — except `DECISIONS.md`, which records intentional overrides.

**Owner:** Milan (solo founder · IslamicInfo.org network) · **Status:** LOCKED
**Companion docs (attach the relevant one per task; this file references, never restates them):**
`TRAVELLYAI_DESIGN.md` · `TravellyAI-Master-Module-List-v1.0.md` · `API-SPEC.md` · `DECISIONS.md` · `DEFINITION-OF-DONE.md` · `SKILL.md` (travellyai-brand)

**Source of truth, in order (D-016):**
1. **`index.html`** — what the product *looks like*. Match it visually. It is the reference implementation; every new page inherits its look.
2. **`TRAVELLYAI_DESIGN.md` v1.2** — the *rules*: tokens, type/spacing/glass values (extracted from `index.html`), voice, and the forbidden-pattern list.
3. **`DECISIONS.md`** — intentional overrides only.
If `index.html` and the design doc ever disagree, the **page wins on appearance** and the **doc wins on rules** — and because the doc is extracted from the page, re-extract the doc rather than letting them drift.

---

## 1. What TravellyAI is

A global AI travel copilot under the IslamicInfo.org network. Plain-language prompt → day-by-day itinerary with restaurants, activities, hotels, and bookings. Premium, modern, confident, useful — accessible to everyone, with deep halal/faith-aware intelligence and a flagship Hajj & Umrah journey. AI partner: **Claude**.

TravellyAI runs on its **own** ruleset (§5). It does **not** inherit the IslamicInfo ecosystem copy restrictions: it keeps the design system and trust/verification primitives; it drops the "no urgency copy" rule.

---

## 2. Tech stack — LOCKED (zero-cost, ecosystem-matched)

| Layer | Choice |
|---|---|
| Markup/style/logic | Vanilla HTML5 + CSS + JS — no framework, no bundler, no build step. Single-file pages. |
| Hosting | GitHub Pages — custom domain `travellyai.com`. |
| Auth + data | Supabase (Week 3): email + Google auth, `trips` table, RLS. |
| AI engine | Claude API — JSON itinerary output. **Key via serverless proxy, never client-side.** |
| Maps | Leaflet + OpenStreetMap (free). AR maps deferred to T19. |
| Prayer/Qibla | aladhan.com API (T09). |
| Currency | exchangerate API (T13). |
| Mobile | Capacitor wrap later — same codebase, no rewrite. |

**YOU MUST NOT introduce** React, Vue, Tailwind, shadcn, Next.js, a bundler, or npm build tooling. If a task seems to need one, stop and log the question in `DECISIONS.md`.

---

## 3. Repository structure

```
travellyai/
├── CLAUDE.md                 ← this file (auto-loaded)
├── index.html  onboarding.html  planner.html  workspace.html
├── compare.html  umrah.html  discover.html  settings.html  trust-center.html (+ /trust/)
├── /assets/ (css/ js/ img/ — fonts are CDN)
├── /data/   (cities/*.json — halal seed, schema-bound)
├── /docs/   (prd/ tech-specs/ functional/ architecture/ brand/)
├── /prompts/ (01-landing.md … 09-trust-center.md)
├── /mockups/ (READ-ONLY reference — copy patterns out, never edit)
└── .claude/  (Claude Code config)
```

Each page ships its own inline `<style>`/`<script>` unless a shared `/assets` file already exists. Shared tokens live in one place and are referenced, never re-declared per page.

**Naming:** pages = kebab-case `.html`; PRDs = `T<NN>-<Name>-PRD-v1.0.md`; data = `/data/cities/<slug>.json`; CSS = lowercase-hyphenated, prefixed by component family (`trip-card`, `ws-timeline`, `hajj-step`, `m-bottom`) — **match the mockup's existing names, never rename a shipped class**; JS = camelCase, no globals beyond one namespaced object per page; IDs = modules `T01–T24`, submodules `TXX.N`, requirements `FR-T02-01`.

---

## 4. EDIT METHOD — the cardinal rule

**IMPORTANT: Surgical `str_replace` patches only. NEVER regenerate a whole page.**

1. Locate the exact block; replace just that block. `old_str` must be unique and copied verbatim.
2. **No full-page rewrites** — regenerating a working page silently drops locked classes, theme blocks, or content. If a change feels like a rewrite, it's too big — split it.
3. **Re-view before editing.** After any successful edit, earlier views are stale.
4. **One concern per patch** — don't fold color + copy + layout into one replacement.
5. **Preserve the locked structure** every edit: the 3 fonts, the design tokens, the `[data-theme="dark"]` sibling blocks, the `ft-` footer system, and nav order — untouched unless the task is explicitly to change them.
6. The mockup in `/mockups/` is **read-only** — never edit it.

---

## 5. House rules — copy, voice & trust (supersedes ecosystem rules)

### 5.1 KEPT (powers features / protects the brand)
- **Design system LOCKED** (see `TRAVELLYAI_DESIGN.md`): three fonts only (Cormorant Garamond / Inter / JetBrains Mono); teal `#00696E` + gold `#C5A059` + terracotta `#C77F4E` / sage `#7DA08A` accents; `0.5px` hairlines; dark + light via `[data-theme]`. **No shimmer sweep, ever.**
- **Design — two-tier source of truth (D-016).** **Visual ground truth = the shipped `index.html`** (TravellyAI's reference implementation). **`TRAVELLYAI_DESIGN.md` v1.2 governs tokens, rules, voice, and forbidden patterns**, with values **extracted from `index.html`** (not prose approximations). On conflict: **`index.html` wins on look; `TRAVELLYAI_DESIGN.md` wins on rules.** Locked look (D-015): **dark default; atmospheric background (`.bg-canvas`) on every page; `prefers-reduced-motion` guarded.**
- **`islamicinfo-theme` localStorage key** — shared across the family. Never rename.
- **AI badging with confidence + provenance** — every AI prediction/recommendation shows a confidence value and its data basis (e.g. "92% · 2 yrs ANA pricing history").
- **Source-grounded halal data** — HCS scores and Umrah content cite sources. Never invent venue facts, certifications, distances, or ritual details. HCS comes from `hcs.js` only; unverified venues show a neutral chip with no number.
- **Opinion-tagged fiqh + scholar routing** — ritual/fiqh guidance is presented as recognized scholarly positions with "consult your local scholar." **No fatwa language.** Umrah/Hajj ritual content is curated and scholar-reviewed, not AI-generated.
- **Transparent affiliates + privacy** — affiliate links are labeled; a permanent "show all options incl. non-affiliate" toggle exists; data minimization by default.

### 5.2 RELAXED / REMOVED (the AI is the expert)
- **Urgency, scarcity, and persuasion copy are ALLOWED and AI-driven** — "Book now," "prices rising," "X rooms left," countdowns, conversion CTAs. The model decides when urgency genuinely helps.
- **No blanket "informational framing only" rule.** Product/marketing copy can be confident and conversion-minded.
- **Only guardrail:** displayed urgency/scarcity must reflect **real signals** from the data layer — honest urgency, not fabricated.

---

## 6. AI behavior rules (Claude API engine)

- **Structured output:** planner returns itinerary **JSON** matching `API-SPEC.md`; the page renders from JSON. Prompt for JSON only (no prose, no fences); parse defensively.
- **Refinement = JSON patch:** follow-ups patch the existing itinerary (swap/add/remove/reorder a stop) and report the cost delta — they do not regenerate the trip.
- **Badging:** wrap AI content with the AI badge; predictions carry confidence + provenance (§5.1).
- **Constraints in, always:** every planning call includes the T01 constraint vector (halal strictness, prayer, dietary, accessibility, budget). T08 (HCS) and T09 (prayer) pass as hard constraints where the user enabled them.
- **Graceful states:** loading/streaming indicator, retry, and a clear error fallback on every AI call. Never leave a dead spinner.
- **YOU MUST NOT put the key in the client** — pages call the serverless proxy, never `api.anthropic.com` directly.

---

## 7. Data & API rules

- **`API-SPEC.md` is authoritative** for every integration (Claude, aladhan, Leaflet/OSM, exchangerate, affiliate URL patterns, Supabase schema).
- **Never scrape** OTA/airline sites — official affiliate programs (and later MCP endpoints) only. Log access questions in `DECISIONS.md`.
- **Affiliate URLs** follow the documented Travelpayouts/Skyscanner/Booking deep-link patterns; tag transparently.
- **Halal data** conforms to the `/data/cities/*.json` schema (T08 PRD); each venue carries source provenance.
- **Secrets:** nothing sensitive in repo or client. Supabase anon key on client only; service role server-side only.
- **Freshness:** prices/hours/prayer times show a freshness timestamp where displayed.

### 7.1 Geolocation (Near Me / T25)
- **One-shot, not continuous:** `getCurrentPosition` on user tap. Never `watchPosition`.
- **Browser owns the permission.** Always provide a permission-denied fallback (manual "enter your city" input).
- **HTTPS required** (GitHub Pages provides it).
- **Nearby data (MVP, free):** OSM Overpass API + curated `/data/cities/*.json` + MosqueFinder.net. **Do not** call Google Places in v1.0 (paid; deferred to v1.x).
- **No location in URLs/logs** — never put lat/lng in query strings or persist precise coordinates; pass to the proxy only for the immediate query.

---

## 8. PRD structure — the 11 required sections

Every module PRD has exactly these, in order: 1) Overview & Purpose · 2) Goals & Success Metrics · 3) User Stories & Personas · 4) Functional Requirements (`FR-T<NN>-NN`, testable) · 5) UX & UI Spec (bound to `TRAVELLYAI_DESIGN.md`) · 6) Data Model & API Integration (ref `API-SPEC.md`) · 7) AI Behavior & Prompts · 8) Edge Cases & Error States · 9) Dependencies & Cross-Module Links · 10) Definition of Done (ref `DEFINITION-OF-DONE.md`) · 11) Open Questions & Decisions Log (mirror to `DECISIONS.md`).

Each PRD ends with a bash self-review that greps for the 11 headers, forbidden patterns (§10), and FR numbering. **One PRD per session; never two in one sitting.**

**v1.0 MVP pages:** index, onboarding, planner, workspace, compare (v0), umrah (v0), discover, settings, trust-center. Module IDs governed by `TravellyAI-Master-Module-List-v1.0.md` (T01–T24).

---

## 9. Definition of Done & QA gates

A page/module is done only when (ref `DEFINITION-OF-DONE.md` + `QA-CHECKLIST.md`):

- [ ] Renders on `localhost:3000` (`npx serve . -p 3000`) with **zero console errors**.
- [ ] Passes in **both** dark and light themes.
- [ ] Responsive at mobile / tablet / desktop.
- [ ] Only the 3 fonts + locked tokens; **no shimmer**; `0.5px` hairlines intact.
- [ ] AI content carries the AI badge + confidence/provenance.
- [ ] All links resolve; nav order matches the Navigation Map.
- [ ] No forbidden patterns (§10).
- [ ] Lighthouse ≥ 90 on landing, planner, workspace.
- [ ] Edited via `str_replace`, not regenerated.
- [ ] `prefers-reduced-motion` honored; touch targets ≥ 40px.

Sundays are **gate reviews only** — no new building.

---

## 10. Forbidden patterns (treat as build errors)

1. ✗ Full-page regeneration when a patch will do.
2. ✗ A framework, bundler, or build step.
3. ✗ A fourth font, or replacing teal `#00696E` / gold `#C5A059`.
4. ✗ Terracotta or sage as a primary surface or body text.
5. ✗ Shimmer / sheen sweep animations anywhere.
6. ✗ `1px` borders where the house style is `0.5px` hairlines.
7. ✗ Grey/black box-shadows (shadows are deep teal-ink or teal glow).
8. ✗ Fatwa language or unsourced fiqh rulings.
9. ✗ Inventing halal facts, certifications, distances, prices, or hours.
10. ✗ Fabricated urgency/scarcity not backed by real data (real urgency is fine — §5.2).
11. ✗ API keys, tokens, or service-role secrets in repo or client.
12. ✗ Scraping OTA/airline sites.
13. ✗ Renaming the `islamicinfo-theme` key or shipped CSS classes.
14. ✗ Editing the read-only mockup in `/mockups/`.

> "No urgency copy" is **not** forbidden — urgency and persuasion are allowed (§5.2).

---

## 11. Session protocol

1. **Confirm scope:** state which page/module and submodules you're touching.
2. **Locate, then patch:** view → find exact block → `str_replace`. One concern per patch.
3. **Verify:** re-view; run on `localhost:3000`; check both themes + console.
4. **Log:** deferral/cut/override → `DECISIONS.md`; open question → the PRD's §11.
5. **Commit:** small, single-purpose. Message: `T<NN>: <imperative summary>`. Never commit secrets or `node_modules`. `main` is deployable; experiments on a branch.

**Per-page build prompt (D-016 — use verbatim, swap the page name):**
> "Build `[page].html` to **visually match `index.html`** (TravellyAI's reference implementation). Follow `TRAVELLYAI_DESIGN.md` v1.2 for tokens, type, spacing, glass, voice, and forbidden patterns; **reuse its existing classes**, add no fourth font or new token. Paste the canonical shell partial (header + mobile bottom nav/FAB + footer + first-paint theme script), set `<title>`, mark the active nav item, and build only the page-specific `<main>`. Surgical `str_replace`; never regenerate. Pass the DoD gate in both themes with zero console errors."

---

*End of CLAUDE.md — LOCKED. Overrides recorded only in DECISIONS.md.*
