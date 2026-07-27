# DECISIONS.md — entries to append (D-009 → D-011)

> Paste the block below into `DECISIONS.md`, **above** the closing line `*Append new decisions below as D-009… Supersede, don't delete.*`. Format matches D-001–D-008 exactly: `D-NNN · date · status · decision · rationale · affects`.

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
**Rationale (process):** Recorded now so the App Shell partial can be built against a final nav set rather than blocking on it.
**Affects:** `IA map §4/§11` (resolves items 2–3), `App-Shell §2.3/§11 item 5`, the shell nav markup, per-page active-state table (`App-Shell §9.3`).

---

*(End of append block — three entries. Update the closing footer reference to `D-012…`.)*
