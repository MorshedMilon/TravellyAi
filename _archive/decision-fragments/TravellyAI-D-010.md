# D-010 — TravellyAI repositioned universal-first, halal opt-in

> Drop-in entry for `DECISIONS.md`. Append under the existing decision list.

**D-010 — TravellyAI repositioned universal-first, halal opt-in** *(2026-06-17)*

**Decision:** TravellyAI is positioned as a universal AI travel-intelligence platform for all travelers. Halal capabilities (Halal Core → Halal Trust Score, Prayer & Fasting Scheduler, Hajj & Umrah suite) are an **opt-in layer behind Halal Mode, default OFF** — a highlighted capability, not the product identity.

**Rationale:** The original concept inherited a religion-first framing from the IslamicInfo.org ecosystem that narrowed the addressable market. The halal depth is a differentiator, not the positioning; surfacing it by default made the public product read as built only for Muslims.

**Canonical positioning:** see `TravellyAI-POSITIONING-v1_0.md` (frozen). The canonical paragraph is quoted verbatim in all PRD intros, the master rules file, and top-level docs.

**Supersedes:** any prior artifact positioning TravellyAI primarily as a Muslim-focused travel platform.

**Consequences:**
- Triggers the repositioning pass tracked in this session's `TASKS.md` (Phases 1–5).
- T08/T09/T15 reframed as opt-in behind Halal Mode; default product never calls halal/prayer endpoints.
- Landing page + onboarding rebuilt universal-first; halal becomes a capability card, not the hero.

**Relationships:**
- Pairs with **D-001** (urgency/conversion copy permitted for TravellyAI).
- Independent of **D-003** (canonical teal — still open; blocks design/mockup tasks).
- Consistent with **D-008** (AI production calls Anthropic-direct).

**Guardrail:** This decision changes the *default visibility and framing* of halal features only. It does **not** reduce their depth or quality — that depth remains a core differentiator.
