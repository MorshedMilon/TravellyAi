# TravellyAI — Spec Backlog & Sequential To-Do v1.0

| Field | Value |
|---|---|
| Date | 2026-06-18 |
| Basis | Master Module List **v1.3** (T-codes locked) · CLAUDE §8 (11-section PRD) · DoD L0 · `/docs/` structure |
| Purpose | Convert "we need PRD + Tech Spec + Functional Doc for everything" into a **finite, ordered** list — not 25 docs, a known count in dependency order. |
| Rule | One PRD per session, dependency order, never invent structure (CLAUDE §11). |

> This is a planning doc, not a module spec. It does **not** add scope. It maps the v1.3 restructure to the three-doc model and orders the real work.

---

## 1. The three-doc model (now standard per session)

Every MVP module gets a set of three docs, each in its own `/docs/` subfolder (the folders already exist in CLAUDE §2):

| Doc | Folder | Answers | Format source |
|---|---|---|---|
| **PRD** | `/docs/prd/` | *What & why* — 11 locked sections, testable `FR-T<NN>-NN` | CLAUDE §8 |
| **Tech Spec** | `/docs/tech-specs/` | *How* — architecture, data, code shape, error handling, open Qs | T08 Tech Spec |
| **Functional Doc** | `/docs/functional/` | *Behaviour* — screen/state-by-state, every interaction, acceptance criteria mapped back to FRs | defined in T00 set (this sprint) |

**Honest note on the Functional Doc:** the `/docs/functional/` folder is currently **empty for every module** — no module has one yet. So "add Functional Docs" is real new work even for modules whose PRD + Tech Spec are done. To keep this finite and not mechanically 3× everything:

- **Required** Functional Doc — user-facing / interactive modules: **T00, T01, T02, T03, T05, T08, T09, T15, T20, T25**.
- **Light / folded** — pure backend services where the Tech Spec already carries behaviour: **Halal Core, T04**. (A 1-page functional contract, not a full screen walkthrough.)

---

## 2. The finite grid (MVP scope only)

Status legend: ✅ exists · ✍️ NEW (write from scratch) · 🔧 REVISE (drift fix, not rewrite) · 💡 LIGHT (1-page) · ⏸ defer.

> Caveat: only **T08** and **T15 Tech Specs** are currently in project knowledge. The other "✅" statuses are from the completed spec sprint that lives in `/outputs` and **has not been saved back to project knowledge yet** (see §5, item S0). Treat ✅ as "exists, confirm it's saved."

| # | Module (v1.3 name) | Phase | PRD | Tech Spec | Functional | Why action |
|---|---|---|---|---|---|---|
| 1 | **T00 · Account & Auth** | 🟢 MVP | ✍️ | ✍️ | ✍️ | New foundation layer — never existed pre-v1.3. Everything assumes `user_id`. |
| 2 | **Halal Core** (shared service) | 🟢 MVP | ✍️ | ✍️ | 💡 | New shared service — halal/prayer/fiqh logic pulled out of T08/T09/T15. |
| 3 | **T04 · Price Intelligence Engine v0** | 🟢 MVP | ✍️ | ✍️ | 💡 | New; T05/T08/T25 can't show real totals without it. |
| 4 | **T01 · Values Engine** | 🟢 MVP | 🔧 | 🔧 | ✍️ | Rename "halal strictness"→**Halal Mode**; auth split out to T00; resolves OQ-T01-1 via D-009. |
| 5 | **T08 · Halal Score (Halal Trust Score)** | 🟢 MVP | 🔧 | 🔧 | ✍️ | Rename HCS/"Confidence"→**Halal Trust Score**; now *consumes* Halal Core (no longer owns logic). |
| 6 | **T09 · Prayer & Fasting Scheduler** | 🟢 MVP | 🔧 | 🔧 | ✍️ | Now reads prayer/fasting windows from Halal Core; tie to Halal Mode toggle. |
| 7 | **T15 · Hajj & Umrah Suite** | 🟢 MVP | 🔧 | 🔧 | ✍️ | Now consumes Halal Core fiqh primitives; dependency edge fix. |
| 8 | **T05 · Live Compare** | 🟢 MVP | 🔧 | 🔧 | ✍️ | Renamed from "Compare Engine"; reads off T04 normalized model. |
| 9 | **T25 · Near Me v0** | 🟢 MVP | 🔧 | 🔧 | ✍️ | Now scores via T08 + normalizes via T04 + reads Halal Core. |
| 10 | **T02 · Dream Journey Planner** | 🟢 MVP | 🔧 | 🔧 | ✍️ | Light: add Halal Core dep when Halal Mode on; otherwise stable. |
| 11 | **T03 · Trip Workspace** | 🟢 MVP | 🔧 | 🔧 | ✍️ | Light: dependency edges to T04/T05/T06; otherwise stable. |
| 12 | **T20 · Trust Center** | 🟢 MVP | 🔧 | 🔧 | ✍️ | Light: sits on T00 now; plan/feature matrix open (OQ-T20-2). |

**Counts:** 3 brand-new modules (T00, Halal Core, T04) · 9 revisions (mostly find/replace + edge fixes) · ~10 new Functional Docs · 2 light functional contracts.

---

## 3. Sequential to-do list (do in this order)

### Stage 1 — New foundation specs *(blocking; build-order dependency)*
1. **T00 · Account & Auth** — PRD → Tech Spec → Functional. *(started this session)*
2. **Halal Core** — PRD → Tech Spec → light Functional contract.
3. **T04 · Price Intelligence Engine v0** — PRD → Tech Spec → light Functional contract.

### Stage 2 — Revision pass on drifted specs *(find/replace + dependency edges, ~1hr each, not rebuilds)*
4. **T01** — Halal Mode rename; remove auth (now T00); apply D-009 theme key.
5. **T08** — HCS → Halal Trust Score everywhere; rewire to consume Halal Core; resolve OQ-T08-1/2/4.
6. **T09** — read windows from Halal Core; tie to Halal Mode.
7. **T15** — consume Halal Core fiqh primitives; resolve OQ-T15-1.
8. **T05** — Compare Engine → Live Compare; read off T04 model.
9. **T25** — wire to T08 + T04 + Halal Core.
10. **T02 / T03 / T20** — light dependency-edge fixes only.

### Stage 3 — New Functional Docs *(the empty `/docs/functional/` folder)*
11. Write Functional Docs for the **Required** list (§1): T00 ✓(stage 1), T01, T02, T03, T05, T08, T09, T15, T20, T25.
    *(Most are quick once the PRD exists — the Functional Doc reorganizes PRD §4+§5 into a behaviour walkthrough.)*

### Stage 4 — Decisions to lock *(unblock the build, log to DECISIONS.md as D-012+)*
12. **D-003** — brand teal `#00696E` vs `#0A5E63` (still OPEN).
13. **OQ-T08-1/2** — HCS signal weights + band thresholds.
14. **OQ-T08-4** — 5-city launch dataset list.
15. **OQ-T15-1** — scholar source set for Umrah ritual content.
16. **OQ-T03-1** — workspace share-token schema.
17. **OQ-T20-2** — plan pricing + feature matrix.
18. **OQ-T05-2** — Travelpayouts marker + program IDs.

---

## 4. Deferred — do NOT spec now

These get specs **when their phase arrives**, not before. Logging them here so nothing feels "lost":

🔵 v1.x: T06 Live Pricing Dashboard · T07 Trip Autopilot · T12 Trip Wallet · T13 Budget Ledger · T21 Smart Packing · T23 Visa Autopilot.
🟣 Future: T10 Local Copilot · T11 Safety Radar · T14 Offline Capsule · T16 Heritage Circuits · T17 Marketplace · T18 Disruption Guardian · T19 Ambient Layer · T22 AI Concierge · T24 Discovery Feed.

---

## 5. Two housekeeping items (cheap, high-leverage)

- **S0 — Save the completed spec sprint into project knowledge.** Outputs don't auto-sync. Only T08 + T15 Tech Specs are currently in the project. The rest of the done PRDs/Tech Specs need saving so future sessions read from ground truth, not memory.
- **S1 — The one-month Build Plan predates v1.3.** It still says "Begin Your Journey" (T01), "Compare Engine" (T05), HCS, and lists no T00 / Halal Core / T04. It needs a v1.1 pass to match v1.3's MVP spine. Low priority, but flag so it doesn't mislead the build week.

---

## 6. One sequencing call to make

The strict dependency order says spec T00 → Halal Core → T04 **before** building data-dependent pages. But `discover.html` is the lightest-data page (a browse/hub surface) and your stated next step was locking the v1.1 shell partial.

**Recommended path:** build `discover.html` now as the **shell-template page with mocked data** — it establishes the canonical bottom-nav/FAB partial (App Shell Spec) without depending on un-specced foundations — then run the Stage 1 foundation sprint before the data-heavy pages (workspace, compare, near-me). You keep moving without building on unspecified ground.

---

*TravellyAI-Spec-Backlog-and-Todo-v1.0 · derived from Master Module List v1.3 · no scope change.*
