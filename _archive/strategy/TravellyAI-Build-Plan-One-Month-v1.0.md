# TravellyAI — One-Month Claude Code Build Plan
## Complete Document Inventory · Deadlines · Master Todo List

**Document:** TravellyAI-Build-Plan-One-Month-v1.0.md
**Date:** June 12, 2026
**Build window:** Monday June 15 → Sunday July 12, 2026 (28 days)
**Builder:** Milan (solo, Claude Code CLI + Claude.ai for documentation)
**Method:** Same proven pipeline as IslamicInfo.org / QuranlyAI — docs first, locked design system, surgical str_replace edits, bash self-review checklists, no full-page regeneration.

---

## 0. Honest Scope Calibration (read this first)

The 2030 Gap Analysis describes a 5-phase, 4-year vision. **One month ships TravellyAI v1.0 MVP** — the complete Phase 1 plus a deliberate slice of Phase 2. That is genuinely enough to launch something no competitor has.

**IN scope for the 28 days (v1.0 MVP):**
- T01 Begin Your Journey (onboarding + travel profile + values/constraints setup)
- T02 AI Trip Planner (conversational itinerary engine — Claude API)
- T03 Trip Workspace (3-pane: chat / timeline / map+budget)
- T05 Compare Engine v0 (affiliate deep-links, transparent labeling — no live fare API yet)
- T08 Halal Confidence Score v0 (curated, hand-verified data for 5 launch cities)
- T09 Faith-Aware Scheduler v0 (prayer times as scheduling constraints — aladhan.com API)
- T15 Umrah Planner v0 (the 14-step guided timeline from the mockup, informational + checklist, no live booking)
- T20 Settings & Trust Center (theme, language, affiliate disclosure, AI badging policy)

**OUT of scope (documented now, built later):** Deals Graph live pricing, Guardian Agent autonomous booking, Language/Negotiation Copilot, Safety Radar, Offline Capsule, Disruption Guardian, AR layer. Each gets a stub section in the Master Module List so nothing is lost.

**Stack (locked, zero-cost, matching ecosystem):** vanilla HTML5/CSS/JS, no framework, no bundler · GitHub Pages hosting · Supabase (auth + saved trips) added Week 3 · Claude API for the planning engine · Capacitor wrap later, no rewrite.

---

## 1. Complete Document Inventory (24 documents)

Every document Claude Code or Claude.ai will need, in creation order. Format and conventions mirror the QuranlyAI pipeline exactly.

### Tier A — Foundation & Governance (create first, Days 1–2)

| # | Document | Purpose | Deadline |
| --- | --- | --- | --- |
| A1 | **CLAUDE-TravellyAI-v1.0.md** | Master rules file for Claude Code: stack, file naming, edit method (str_replace only), critical rules (no shimmer, no fatwa language, no urgency copy, AI content always badged, 3 fonts only, islamicinfo-theme localStorage key, terracotta accent token), PRD 11-section structure reference | Mon Jun 15 |
| A2 | **TRAVELLYAI_DESIGN.md** | Locked design system: extracted from travellyai_design_v2.html — color tokens (teal #0A5E63/#26A9A1, gold, terracotta accent), typography (Cormorant Garamond/Inter/Amiri), spacing, card styles, badge system (HCS badges, AI badges, confidence chips), component inventory | Mon Jun 15 |
| A3 | **TravellyAI-Master-Module-List-v1.0.md** | All 20 modules T01–T20 with submodules; v1.0-MVP flag on the 8 in-scope modules; stub descriptions for the rest | Tue Jun 16 |
| A4 | **DECISIONS.md** | Architecture decision record: MVP scope cut, affiliate-links-before-APIs, Supabase timing, 5 launch cities list, Umrah-before-Hajj | Tue Jun 16 (then living) |
| A5 | **DEFINITION-OF-DONE.md** | Per-page and per-module done criteria: passes bash checklist, responsive, dark/light themes, no console errors, AI badging present, localhost:3000 QA pass | Tue Jun 16 |
| A6 | **SKILL.md (travellyai-brand v1.0)** | Claude Code skill: brand voice, copy rules (no urgency, informational framing), component snippets, fork of islamicinfo-brand skill | Tue Jun 16 |

### Tier B — Specification Documents (Days 2–9)

| # | Document | Purpose | Deadline |
| --- | --- | --- | --- |
| B1 | **API-SPEC.md** | Every external integration: Claude API (planner engine, system prompts, JSON output schemas), aladhan.com (prayer times/Qibla), OpenStreetMap/Leaflet (maps, free tier), exchangerate API (currency), affiliate deep-link URL patterns (Travelpayouts/Skyscanner/Booking), Supabase schema | Wed Jun 17 |
| B2 | **PRD: T01-Begin-Your-Journey-PRD-v1.0.md** | Onboarding, travel profile, values & constraints (halal strictness, prayer scheduling on/off, budget style, dietary, accessibility) — 11 sections, FRs, bash self-review | Wed Jun 17 |
| B3 | **PRD: T02-AI-Trip-Planner-PRD-v1.0.md** | Conversational planner: prompt→itinerary JSON→render pipeline, quick-prompt chips, refinement loop, cost estimation, AI badging | Thu Jun 18 |
| B4 | **PRD: T03-Trip-Workspace-PRD-v1.0.md** | 3-pane workspace: chat edits, timeline rendering, map pins, budget tracker, save/load trips | Fri Jun 19 |
| B5 | **PRD: T20-Settings-Trust-Center-PRD-v1.0.md** | Theme toggle, units/currency, affiliate disclosure page, AI policy page, privacy controls | Sat Jun 20 |
| B6 | **PRD: T05-Compare-Engine-PRD-v1.0.md** | Multi-provider comparison cards, transparent affiliate labeling, "all options" toggle, total-cost X-ray panel (static v0) | Mon Jun 22 |
| B7 | **PRD: T08-Halal-Confidence-PRD-v1.0.md** | HCS methodology (4 components: food/prayer/modesty/community), badge + breakdown popover UI, curated data schema, verification sources doctrine | Tue Jun 23 |
| B8 | **PRD: T09-Faith-Aware-Scheduler-PRD-v1.0.md** | Prayer times as itinerary constraints, masjid stop insertion, Jumu'ah handling, Ramadan mode flag (v0 = display + warnings, not full solver) | Tue Jun 23 |
| B9 | **PRD: T15-Umrah-Planner-PRD-v1.0.md** | 14-step guided journey, checklists, before-you-go essentials, budget template, ritual guidance framing rules (opinion-tagged, never fatwa) | Wed Jun 24 |
| B10 | **TravellyAI-User-Flow-Maps-v1.0** (React artifact or .md) | Flows for: Auth/onboarding, T02 plan-a-trip, T03 workspace edit loop, T15 Umrah journey | Thu Jun 25 |
| B11 | **TravellyAI-Navigation-Map-v1.0** | Site map: page inventory, nav order (locked), URL slugs, footer structure | Thu Jun 25 |

### Tier C — Build & Data Documents (Days 9–13)

| # | Document | Purpose | Deadline |
| --- | --- | --- | --- |
| C1 | **Page prompt files 01–09** (one .md per page) | Split master build prompt: 01-landing, 02-onboarding, 03-planner, 04-workspace, 05-compare, 06-umrah, 07-discover, 08-settings, 09-trust-center. Each references @CLAUDE-TravellyAI, @TRAVELLYAI_DESIGN, relevant @PRD | Fri Jun 26 |
| C2 | **HALAL-DATA-SEED.md + /data/*.json** | Curated HCS dataset: 5 launch cities (suggest: Istanbul, Kuala Lumpur, Dubai, London, Toronto) × ~30 venues each, hand-verified sources, JSON schema from B7 | Sat Jun 27 (schema) → Jul 8 (data complete) |
| C3 | **UMRAH-CONTENT.md** | All 14 ritual steps content, essentials panel content, checklist items — source-verified (sunnah.com doctrine), reviewed before build | Sat Jun 27 |
| C4 | **QA-CHECKLIST.md** | 10-step per-page QA: localhost:3000, both themes, mobile breakpoints, console clean, links resolve, AI badges present, no forbidden patterns (shimmer/urgency/fatwa), Lighthouse ≥90 | Sun Jun 28 |
| C5 | **DEPLOYMENT.md** | GitHub Pages setup, custom domain (travellyai.com DNS), Supabase env config, Claude API key handling (serverless proxy note), launch steps | Sun Jun 28 |

### Tier D — Launch Documents (Week 4)

| # | Document | Purpose | Deadline |
| --- | --- | --- | --- |
| D1 | **TEST-PLAN.md + bash test scripts** | End-to-end test matrix: 10 planner prompts × expected behaviors, prayer-time accuracy spot checks, HCS rendering, save/load | Tue Jul 7 |
| D2 | **LAUNCH-CHECKLIST.md** | Pre-flight: DNS live, SSL, OG/meta tags, sitemap, analytics (privacy-respecting), Trust Center pages live, affiliate links tagged | Fri Jul 10 |

**Total: 24 documents** (6 foundation + 11 specification + 5 build/data + 2 launch). All Tier A–B docs are created in Claude.ai (this workflow); Tier C–D partly via Claude Code in-repo.

---

## 2. Four-Week Deadline Schedule

### WEEK 1 — Foundation & Sprint 1 PRDs (Mon Jun 15 – Sun Jun 21)
**Theme: nothing gets built before the rules exist.**

| Day | Deliverables |
| --- | --- |
| Mon 15 | A1 CLAUDE-TravellyAI-v1.0.md + A2 TRAVELLYAI_DESIGN.md (extract tokens from mockup) |
| Tue 16 | A3 Master Module List + A4 DECISIONS.md + A5 DEFINITION-OF-DONE.md + A6 brand SKILL.md |
| Wed 17 | B1 API-SPEC.md + B2 T01 PRD |
| Thu 18 | B3 T02 PRD (the planner — biggest PRD, full day) |
| Fri 19 | B4 T03 PRD (workspace) |
| Sat 20 | B5 T20 PRD + week review: run self-review checklists on all docs |
| Sun 21 | Buffer / rest. **Gate 1: all foundation docs + 4 PRDs approved.** |

### WEEK 2 — Sprint 2 PRDs, Flows & Build Start (Mon Jun 22 – Sun Jun 28)
**Theme: finish paper, break ground.**

| Day | Deliverables |
| --- | --- |
| Mon 22 | B6 T05 Compare PRD |
| Tue 23 | B7 T08 HCS PRD + B8 T09 Scheduler PRD |
| Wed 24 | B9 T15 Umrah PRD |
| Thu 25 | B10 User Flow Maps + B11 Navigation Map |
| Fri 26 | C1 all 9 page prompt files · **Claude Code: repo init, CLAUDE.md in place, build index.html (landing) from prompt 01** |
| Sat 27 | C2 halal data schema + C3 Umrah content doc · **Build: 02-onboarding + 08-settings** |
| Sun 28 | C4 QA checklist + C5 DEPLOYMENT.md · QA pass on 3 built pages. **Gate 2: all PRDs done, 3 pages live on localhost.** |

### WEEK 3 — Core Build & Integration (Mon Jun 29 – Sun Jul 5)
**Theme: the product becomes real.**

| Day | Deliverables |
| --- | --- |
| Mon 29 | Build 03-planner UI shell + Claude API integration (itinerary JSON pipeline) |
| Tue 30 | Planner refinement loop + AI badging + error states |
| Wed Jul 1 | Build 04-workspace: 3-pane layout, timeline render from itinerary JSON |
| Thu 2 | Workspace: chat-edit loop (swap/add/remove stops), budget tracker, Leaflet map pins |
| Fri 3 | aladhan.com integration: prayer times in workspace + scheduler warnings (T09 v0) |
| Sat 4 | Supabase: auth + save/load trips · Build 05-compare with affiliate links + total-cost X-ray |
| Sun 5 | Mid-build QA sweep, fix list. **Gate 3: plan→edit→save loop works end-to-end.** |

### WEEK 4 — Umrah, Data, QA & Launch (Mon Jul 6 – Sun Jul 12)
**Theme: polish, verify, ship.**

| Day | Deliverables |
| --- | --- |
| Mon 6 | Build 06-umrah (14-step timeline from C3 content) + 07-discover cards |
| Tue 7 | D1 TEST-PLAN.md + run full test matrix · HCS badges wired to seed data |
| Wed 8 | C2 halal data complete (5 cities) · 09-trust-center pages live |
| Thu 9 | Full QA: every page × both themes × 3 breakpoints × checklist C4 |
| Fri 10 | D2 LAUNCH-CHECKLIST.md executed: GitHub Pages + travellyai.com DNS + SSL + meta/OG/sitemap |
| Sat 11 | Soft launch: share with 10–20 testers, log issues, surgical fixes only |
| Sun 12 | **LAUNCH: TravellyAI v1.0 MVP live.** Retro + v1.1 backlog drafted. |

**Hard rules for staying on deadline:** one PRD never exceeds one day · build uses str_replace patches only · any feature fighting the deadline gets cut to a stub and logged in DECISIONS.md · daily 15-minute end-of-day review against this table.

---

## 3. Master Todo List — Start to Finish (62 items)

### Phase 0 · Setup (Jun 15)
- [ ] 1. Create GitHub repo `travellyai` (private), enable Pages
- [ ] 2. Create local antigravity project folder; copy travellyai_design_v2.html in as reference (read-only)
- [ ] 3. Verify Claude Code CLI session works in repo; confirm @-reference attachments
- [ ] 4. Create /docs, /data, /prompts, /pages folder structure

### Phase 1 · Foundation Docs (Jun 15–16)
- [ ] 5. Write CLAUDE-TravellyAI-v1.0.md (fork CLAUDE.md v3.0 conventions; add terracotta token + travel-specific rules)
- [ ] 6. Extract design tokens from mockup → TRAVELLYAI_DESIGN.md; mark LOCKED
- [ ] 7. Write Master Module List T01–T20 with v1.0-MVP flags
- [ ] 8. Initialize DECISIONS.md with the 6 scope decisions from §0
- [ ] 9. Write DEFINITION-OF-DONE.md
- [ ] 10. Fork islamicinfo-brand skill → travellyai-brand SKILL.md
- [ ] 11. Bash self-review: all 6 foundation docs pass

### Phase 2 · Specification (Jun 17–25)
- [ ] 12. Write API-SPEC.md (Claude API schemas, aladhan, Leaflet/OSM, currency, affiliate URL patterns, Supabase tables)
- [ ] 13. PRD T01 (11 sections) + checklist pass
- [ ] 14. PRD T02 + checklist pass — include the planner JSON schema as appendix
- [ ] 15. PRD T03 + checklist pass
- [ ] 16. PRD T20 + checklist pass
- [ ] 17. Gate 1 review (Jun 21): re-read all docs as a set; fix contradictions
- [ ] 18. PRD T05 + checklist pass
- [ ] 19. PRD T08 + checklist pass — HCS methodology table is the heart
- [ ] 20. PRD T09 + checklist pass
- [ ] 21. PRD T15 + checklist pass — confirm zero fatwa-language violations
- [ ] 22. User Flow Maps (4 flows)
- [ ] 23. Navigation Map (page inventory + locked nav order)

### Phase 3 · Build Prep (Jun 26–28)
- [ ] 24. Write 9 page prompt files (01–09), each referencing its PRD + design system
- [ ] 25. Define halal-data JSON schema; create empty /data/cities/*.json
- [ ] 26. Write UMRAH-CONTENT.md; verify every claim against trusted sources
- [ ] 27. Write QA-CHECKLIST.md (10 steps)
- [ ] 28. Write DEPLOYMENT.md
- [ ] 29. Claude Code: build index.html (landing) from prompt 01
- [ ] 30. Build onboarding.html from prompt 02
- [ ] 31. Build settings.html from prompt 08
- [ ] 32. QA pass on the 3 pages; Gate 2 review (Jun 28)

### Phase 4 · Core Build (Jun 29 – Jul 5)
- [ ] 33. Build planner.html UI shell from prompt 03
- [ ] 34. Implement Claude API call → itinerary JSON → render pipeline
- [ ] 35. Implement refinement loop (follow-up messages patch the JSON)
- [ ] 36. Add AI badges + graceful error/loading states
- [ ] 37. Build workspace.html 3-pane layout from prompt 04
- [ ] 38. Timeline renderer (day tabs, color-coded stops, costs, ratings)
- [ ] 39. Chat-edit loop: swap/add/remove stop via str_replace-style JSON patches
- [ ] 40. Budget tracker panel (category bars, on-track indicator)
- [ ] 41. Leaflet map with day-route pins
- [ ] 42. Integrate aladhan.com: prayer times strip + conflict warnings (T09 v0)
- [ ] 43. Supabase project: auth (email + Google), trips table, RLS policies
- [ ] 44. Save/load/list trips wired into workspace
- [ ] 45. Build compare.html: provider cards, affiliate deep-links, transparent labels, total-cost X-ray
- [ ] 46. Gate 3 review (Jul 5): full loop demo — describe trip → itinerary → edit → save → reload

### Phase 5 · Differentiators & Data (Jul 6–8)
- [ ] 47. Build umrah.html: 14-step timeline, checklists, essentials panel
- [ ] 48. Build discover.html: Heritage/Islamic Travel Discover cards
- [ ] 49. Build trust-center pages: affiliate disclosure, AI policy, privacy
- [ ] 50. Complete halal seed data: 5 cities × ~30 venues, sources logged
- [ ] 51. Wire HCS badges + breakdown popovers into planner/workspace/compare cards
- [ ] 52. Write TEST-PLAN.md; run 10-prompt planner test matrix; log failures

### Phase 6 · QA & Launch (Jul 9–12)
- [ ] 53. Full QA: 9 pages × dark/light × mobile/tablet/desktop × QA-CHECKLIST
- [ ] 54. Fix sweep (surgical patches only); re-run failed checks
- [ ] 55. Lighthouse ≥90 on landing, planner, workspace
- [ ] 56. Execute DEPLOYMENT.md: Pages live, travellyai.com DNS + SSL
- [ ] 57. Meta/OG tags, favicon, sitemap.xml, robots.txt
- [ ] 58. Execute LAUNCH-CHECKLIST.md end to end
- [ ] 59. Soft launch to 10–20 testers (Jul 11); triage feedback same day
- [ ] 60. Critical fixes only; everything else → v1.1 backlog
- [ ] 61. **Jul 12: public launch v1.0**
- [ ] 62. Retro: write v1.1 backlog (Deals Graph API, Language Copilot prototype, city expansion) into DECISIONS.md

---

## 4. Daily Operating Rhythm (how a solo founder hits this)

- **Morning block (docs/build):** one primary deliverable from the day's row. Never two PRDs in one sitting.
- **Afternoon block (Claude Code):** build/integration tasks; always start the session by attaching @CLAUDE-TravellyAI-v1.0.md + @TRAVELLYAI_DESIGN.md + the relevant @PRD.
- **End of day (15 min):** check the schedule table, tick todos, log any cut/deferral in DECISIONS.md.
- **Sundays:** gate reviews only — no new building. Gates are the deadline-protection mechanism.

---

*End of document — TravellyAI-Build-Plan-One-Month-v1.0.md*
