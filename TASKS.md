# TASKS.md — TravellyAI Repositioning Session

**Session goal:** Re-align all TravellyAI artifacts to the new positioning — a universal AI travel-intelligence platform for everyone, with halal as an opt-in layer (Halal Mode, default OFF). Remove the religion-first framing inherited from the IslamicInfo.org ecosystem without losing the depth of the halal features.

**Source of truth (read before any task):**
- `TravellyAI-Master-Module-List-v1_3.md` — locked module architecture + naming.
- The canonical positioning paragraph (Phase 0 output — does not exist yet; T0.1 produces it).
- The decisions log (D-001, D-003 open, D-008; repositioning logged as D-014).

**Session rules:**
- Surgical `str_replace` patches only — never regenerate a whole doc to change a few lines.
- Every doc edit is versioned (bump the doc version + add a one-line changelog entry).
- Do not invent answers to 🧠 DECISION items. Stop and surface them to Milan.
- Apply the audit test to every artifact: **"Would a non-Muslim user feel this product was built for them?"**

---

## Legend
- `[ ]` todo · `[x]` done
- 🧠 **DECISION (Milan)** — human input required; agent must not auto-resolve
- ✍️ **DOC** — create or edit a document
- 🔁 **SWEEP** — mechanical consistency / propagation
- 🔒 **GATE** — blocks downstream tasks until complete

---

## Phase 0 — Lock repositioning decisions (🔒 GATE for everything below)

- [ ] **T0.1** ✍️ Draft the canonical positioning paragraph (universal-first, halal opt-in). One paragraph, frozen, quoted verbatim everywhere. *Done when: paragraph approved by Milan and saved as the reference snippet.*
- [ ] **T0.2** 🧠 Confirm Halal Mode default = OFF, and where it appears (one value among many in onboarding **vs** a separate later prompt). *Recommended: one value among many.*
- [ ] **T0.3** 🧠 Decide landing-page hero stance: universal value prop as headline; halal as a named capability card, not the hero. Lock max prominence.
- [ ] **T0.4** 🧠 Resolve **D-003** — canonical brand teal `#00696E` vs `#0A5E63`. Blocks all design-system / mockup work.
- [ ] **T0.5** 🧠 Decide TravellyAI's brand independence from IslamicInfo.org (separate footer, separate/again "family of products" treatment or none, separate visual identity).

---

## Phase 1 — Foundational governance

- [ ] **T1.1** ✍️ Update master rules file (`CLAUDE.md`) with new positioning, Halal Mode default, and the full v1.3 naming set as locked rules. *Done when: a fresh agent reading only CLAUDE.md would position the product correctly.*
- [x] **T1.2** ✍️ Add **D-014** to the decisions log: "TravellyAI repositioned universal-first, halal opt-in," dated, with rationale. *(Logged as D-014 — D-010 was already the T01 enum contract.)*
- [ ] **T1.3** ✍️ Create one-page **Naming & Terminology glossary** as single source of truth: Halal Core · Price Intelligence Engine · Live Pricing Dashboard · Trip Autopilot · Halal Score Engine / Halal Trust Score (UI: "Halal Score") · Halal Mode.
- [ ] **T1.4** Confirm `Master Module List v1.3` already reflects the repositioning (it does) and mark it the reference. *No rewrite — confirmation only.*

---

## Phase 2 — Audit + re-tier the nine MVP PRDs

- [ ] **T2.1** Enumerate the nine MVP PRDs and triage each into one bucket: **full rewrite** / **light reframe** / **naming-only**. Record the triage table before editing anything.
- [ ] **T2.2** ✍️ Full rewrite — **T08** (Halal Score Engine / Halal Trust Score): reframe as opt-in behind Halal Mode; describe public/default behavior first.
- [ ] **T2.3** ✍️ Full rewrite — **T09** (Prayer & Fasting Scheduler): opt-in, tied to Halal Mode; off by default.
- [ ] **T2.4** ✍️ Full rewrite — **T15** (Hajj & Umrah Suite): opt-in specialty; not surfaced to default users.
- [ ] **T2.5** ✍️ Light reframe — **T01** (Values Engine): halal is one value among diet/accessibility/budget/safety, not the centerpiece.
- [ ] **T2.6** ✍️ Light reframe — **T02** (Dream Journey Planner): scrub Muslim-user assumptions; halal constraints applied only when Halal Mode on.
- [ ] **T2.7** ✍️ Light reframe — **T03** (Trip Workspace): halal overlays render only when Halal Mode on.
- [ ] **T2.8** ✍️ Light reframe — **T04** (Price Intelligence Engine): universal; no faith framing.
- [ ] **T2.9** ✍️ Light reframe — **T05** (Live Compare): universal; halal-scored options conditional.
- [ ] **T2.10** ✍️ Light reframe — **T20** (Trust Center): plans/settings universal; Halal Mode listed as a toggle.
- [ ] **T2.11** 🔁 Rewrite every MVP PRD intro to quote the T0.1 canonical positioning paragraph verbatim.

---

## Phase 3 — Technical specifications

- [ ] **T3.1** ✍️ Split the old Halal Confidence Engine tech spec into **(a) Halal Core service spec** (shared prayer/halal/Hajj logic consumed by T08/T09/T15/T16/T25).
- [ ] **T3.2** ✍️ …and **(b) Halal Score Engine spec** that consumes Halal Core and emits the Halal Trust Score.
- [ ] **T3.3** ✍️ Update the API spec to v1.3 names; mark all halal/prayer endpoints as conditional on Halal Mode so the default product never calls them.

---

## Phase 4 — UX artifacts (flows, wireframes, mockups)

- [ ] **T4.1** ✍️ Rewrite the **onboarding user flow** (highest impact): default path requires no religious choice; Halal Mode is an optional, skippable value.
- [ ] **T4.2** ✍️ Rebuild **landing-page wireframe** around the universal hero; halal as a capability card. *Blocked by T0.3, T0.4.*
- [ ] **T4.3** ✍️ Update **landing-page mockup** to match T4.2 + resolved teal. *Blocked by T0.4.*
- [ ] **T4.4** ✍️ Update **Trip Workspace / Near Me / compare mockups**: show default (Halal Mode OFF) as the primary state; halal overlays only in the toggled-on variant.
- [ ] **T4.5** 🔁 Re-audit remaining wireframes for IslamicInfo visual DNA that signals religion-first; flag or fix.

---

## Phase 5 — Consistency sweep (last)

- [ ] **T5.1** 🔁 Propagate v1.3 names across every artifact; check each against the T1.3 glossary. Zero orphaned old names (Faith Core, Deals Graph, Market View, Guardian Agent, Halal Confidence).
- [ ] **T5.2** 🔁 Cross-reference pass: every doc points to `Master Module List v1.3` + the canonical positioning paragraph.
- [ ] **T5.3** 🔁 Final read-through against the audit test on each top-level artifact; log any survivors.

---

## Definition of done
- All 🧠 decisions resolved and recorded in the decisions log.
- All MVP PRDs, tech specs, and UX artifacts reflect universal-first + Halal Mode opt-in.
- No old v1.2/pre-v1.3 names remain anywhere.
- A first-time non-Muslim reader of the landing page + onboarding would not perceive a religion-first product.

## Guardrails (do NOT)
- Do not auto-resolve 🧠 DECISION items.
- Do not regenerate whole docs for small edits.
- Do not remove or weaken the *depth* of halal features — only change their default visibility and framing.
- Do not start Phase 4 design tasks before D-003 (teal) is resolved.

---

*Session TASKS.md · references Master Module List v1.3 · surgical edits only.*
