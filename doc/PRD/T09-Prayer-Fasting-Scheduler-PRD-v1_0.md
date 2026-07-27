# T09 · Prayer & Fasting Scheduler — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | T09 |
| Surfaces into | `workspace.html` (prayer strip), `onboarding.html`/`settings.html` (timing settings), `near-me.html`/`umrah.html` (widgets) — no own page |
| Companion Tech Spec | `T09-Prayer-Fasting-Scheduler-Tech-Spec-v1.0.md` |
| Companion Functional | `T09-Prayer-Fasting-Scheduler-Functional-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 → 🔵 |
| Date | 2026-06-18 |
| Layer | Layer 4 · Halal Core (consumer) |
| Locked sources | CLAUDE.md · POSITIONING v1.0 · DECISIONS (D-009 theme · OQ-HC-1 Asr) · HalalCore · T01/T02/T03 · TRAVELLYAI_DESIGN §10 · DEFINITION-OF-DONE.md |

> *Canonical positioning (quote verbatim, POSITIONING v1.0):*
> **TravellyAI is an AI travel-intelligence platform that helps anyone plan, price, predict, and book better trips from one intelligent workspace. Users set their preferences, describe a dream journey in plain language, and TravellyAI compares live travel data across providers in real time — surfacing true total cost, price trends, and when to book, all grounded in real market data. For travelers who want it, an optional Halal Mode adds halal-aware scoring, prayer-friendly scheduling, and a dedicated Hajj & Umrah suite — off by default, and never required to get full value from the platform.**

> T09 is the **"prayer-friendly scheduling"** in the canonical paragraph — optional, tied to **Halal Mode**, off by default. It constrains itinerary *timing*; it reads all prayer/fasting data from **Halal Core** (no reimplementation).

---

## 1. Overview & Purpose

When **Halal Mode is on**, T09 makes the itinerary prayer- and fasting-aware: it reads prayer windows, fasting windows, and Jumu'ah handling from **Halal Core** and uses them to constrain **T02** structure (avoid scheduling over prayer/Jumu'ah where possible) and the **T03** timeline (show a prayer strip; nudge before windows). It also owns the **timing settings** UI: calculation method and the neutral Asr-timing option (OQ-HC-1).

T09 is **off by default** for general users; nothing prayer-related activates until Halal Mode is enabled. It computes nothing itself — Halal Core is the single source of prayer truth.

## 2. Goals & Success Metrics

| Goal | Metric | Target |
|---|---|---|
| Optional by default | Prayer scheduling active with Halal Mode off | 0 |
| Honest timing | Guessed prayer/fasting times shown | 0 (Halal Core only) |
| Helpful constraints | Itinerary timing respects prayer/Jumu'ah when on | yes |
| No madhab framing | Asr-timing option exposed without madhab labels | 100% (OQ-HC-1) |
| Reuse | Distinct prayer-time implementations | 0 (Halal Core is the source) |

## 3. User Stories & Personas

- **Observant traveler (Bilal):** "Don't schedule a 2-hour tour right over Maghrib — and warn me before prayer."
- **Ramadan traveler (Aisha):** "Show my fasting window and avoid lunch stops during the fast."
- **Friday traveler (Omar):** "Keep Friday midday free for Jumu'ah."
- **General user:** never sees any of this unless Halal Mode is on.

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-T09-01 | T09 MUST activate **only when Halal Mode is on** (T01 `halalMode()`); off by default for all users. |
| FR-T09-02 | T09 MUST read prayer windows, fasting windows, and Jumu'ah handling from **Halal Core** — it MUST NOT compute or guess any time. |
| FR-T09-03 | When active, T09 MUST constrain **T02** generation to avoid scheduling over prayer/Jumu'ah windows where feasible (soft constraint, explained). |
| FR-T09-04 | When active, T09 MUST render a **prayer strip** in the **T03** timeline showing the day's prayer windows (mono) and an upcoming-prayer nudge. |
| FR-T09-05 | During Ramadan/fasting (Halal Core `isRamadan`/fasting window), T09 MUST surface the **fasting window** and avoid scheduling food stops within it (explained, overridable). |
| FR-T09-06 | T09 MUST handle **Jumu'ah** (Friday Dhuhr) as a protected midday window when active. |
| FR-T09-07 | T09 MUST own the **timing settings** UI: calculation method (Halal Core methods) and a **neutral Asr-timing option** ("standard / later") — **no madhab labels** (OQ-HC-1). |
| FR-T09-08 | All times MUST render in **JetBrains Mono**; the data source (aladhan via Halal Core) MUST be evident, never presented as the app's own claim. |
| FR-T09-09 | T09 MUST degrade gracefully: if Halal Core timings are unavailable, show "prayer times unavailable" — **never a guessed time** — and skip timing constraints. |
| FR-T09-10 | T09 MUST be a soft, **overridable** layer — the user can ignore a nudge or schedule anyway; T09 informs, it doesn't lock. |
| FR-T09-11 | T09 MUST reuse a shared prayer widget (the strip/compass also used by T25/T15); no duplicate prayer UI logic. |
| FR-T09-12 | T09 MUST NOT use fatwa or madhab framing anywhere. |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN.md)

- **Prayer strip** (in the T03 day) — a slim row of the five windows with mono times and a subtle "next: Maghrib 18:41" cue; teal accents.
- **Nudge** — calm, non-intrusive ("Maghrib in 40m — want to leave this slot free?"), overridable.
- **Fasting band** — during Ramadan, a quiet Imsak→Maghrib band on the timeline.
- **Settings** — calculation method select + neutral Asr-timing toggle ("standard / later"), plain-language, no madhab names.
- All only when Halal Mode on. Mono times; no shimmer; reduced-motion honored; non-preachy tone.

## 6. Data Model & API Integration

- **Source:** Halal Core `getTimings()`, `getFastingWindow()`, `isRamadan()`, `getJumuahWindow()`, `getQibla()`.
- **Settings:** calculation `method` + Asr option stored in the T01 vector / prefs (per-user); read by Halal Core.
- **No own time store** — T09 holds only the user's timing preferences.

## 7. AI Behavior & Prompts

No AI. T09 is deterministic over Halal Core data. It never generates or estimates a prayer/fasting time; below-availability → it withholds. (Honesty inherited from Halal Core.)

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| Halal Mode off | Inert; no strip, no constraints, no settings shown. |
| Timings unavailable | "prayer times unavailable"; skip constraints; never guess. |
| High-latitude/polar | Pass Halal Core's handling; note when approximate. |
| User overrides a nudge | Allow; T09 informs, never blocks. |
| Asr option unset | Use region default; flag it's a default. |
| Not Ramadan | No fasting band. |

## 9. Dependencies & Cross-Module Links

- **Depends on:** Halal Core (all prayer/fasting data), T01 (`halalMode()` + timing prefs), T02 (timing constraints), T03 (prayer strip surface).
- **Consumed by:** T03 (strip), T02 (constraints), reused widget in T25/T15.
- **Boundary:** T09 schedules/surfaces; it never computes prayer times (Halal Core does).

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0:** 11 sections; FRs testable; canonical paragraph; off-by-default + no-guess + no-madhab rules; neutral Asr option; open questions mirrored.
- **L1:** activates only with Halal Mode; reads Halal Core (no own time math); prayer strip + nudge + fasting band; soft/overridable constraints in T02/T03; neutral calc/Asr settings; graceful degrade; design + a11y + reduced-motion gates.

## 11. Open Questions & Decisions Log

| ID | Question | Status |
|---|---|---|
| OQ-HC-1 | Neutral **Asr-timing** exposure (no madhab labels) — owned by T09 settings. | Open → propose "standard / later." |
| OQ-HC-2 | Region→calculation-`method` defaults. | Open. |
| OQ-T09-1 | Nudge timing (how early before a window) + how "hard" the T02 constraint is. | Open — propose 45m, soft. |
| OQ-T09-2 | Fasting-stop avoidance strictness (avoid vs warn). | Open — propose warn + avoid by default, overridable. |

> Locked inheritances: off-by-default (Halal Mode), Halal Core as the single prayer source, no fatwa/madhab framing.

---

### Self-review
```bash
FILE="docs/prd/T09-Prayer-Fasting-Scheduler-PRD-v1.0.md"
grep -qi "plan, price, predict, and book" "$FILE" && echo "ok: canonical para"
grep -qi "only when Halal Mode\|off by default" "$FILE" && echo "ok: off-by-default"
grep -qi "never.*guess\|never a guessed" "$FILE" && echo "ok: no-guess"
grep -qi "no madhab\|neutral Asr" "$FILE" && echo "ok: neutral Asr"
grep -cE "FR-T09-[0-9]{2}" "$FILE"  # expect 12
```
