# T09 · Faith-Aware Scheduler — PRD v1.0

| Field | Value |
|---|---|
| Module ID | T09 |
| Companion spec | `T09-Faith-Aware-Scheduler-Tech-Spec-v1.0.md` |
| Surfaces on | planner (T02 constraints), workspace (T03 warnings), Near Me (T25), Hajj (T15) |
| Pillar / Phase / Status | Faith-aware intelligence / Phase 1 / 🟢 **v0** → 🔵 v1.x |
| Date | 2026-06-16 |
| Locked sources | `CLAUDE §6.1/§7/§8.1/§12.8` · `API-SPEC §3` (aladhan + Qibla) · `TRAVELLYAI_DESIGN.md` · `DEFINITION-OF-DONE.md` · `Master Module List §T09` (T09.1–T09.7) · `T02` (constraint vector) · `T03` (FR-T03-15 warnings) · `DECISIONS (D-006)` |

> **What/why** here; **how** in the companion Tech Spec. T09 makes the itinerary **respect prayer** — first as soft constraints + honest warnings (v0), later as a full auto-rescheduler (v1.x).

**Provenance tags:** **[live]** = built from families; **[resolve]** = §11.

---

## 1. Overview & Purpose

The **Faith-Aware Scheduler** sources prayer times + Qibla (aladhan.com), turns prayer windows into **planning constraints**, can **insert masjid stops** on routes, handles **Jumu'ah**, and shows **conflict warnings** in the workspace. **v0 = display + warn** (it surfaces conflicts and lets the traveler adjust); the **full constraint solver** that auto-reschedules and **Ramadan mode** are v1.x.

It is **🟢 v0**: prayer/Qibla source, prayer-as-constraint, conflict warnings ship; auto-solve (T09.6) and Ramadan mode (T09.7) are v1.x.

**Submodules** (`Master Module List §T09`): T09.1 Prayer-time source (aladhan) + Qibla · T09.2 Prayer windows as constraints · T09.3 Auto-insert masjid stops · T09.4 Jumu'ah handling · T09.5 Conflict warnings (v0) · T09.6 Full constraint solver (**v1.x**) · T09.7 Ramadan mode (**v1.x**).

---

## 2. Goals & Success Metrics

| # | Goal | Metric | Target |
|---|---|---|---|
| G1 | Accurate times | prayer times match aladhan for the location/date/method | 100% |
| G2 | Honest warnings | stops overlapping a prayer window are flagged in the workspace | 100% |
| G3 | Constraint passed | when prayer scheduling is on, the window data reaches the planner | 100% |
| G4 | Respectful framing | guidance is opinion-tagged, scholar-routed, **never fatwa** | 100% |
| G5 | Works offline-ish | cached times keep the timeline usable if aladhan fails | graceful |

---

## 3. User Stories & Personas

- *As Aisha,* with prayer scheduling on, my plan warns me when a 2-hour activity swallows the whole Asr window, so I can adjust.
- *As Marcus,* I see the next prayer time and Qibla direction for my city without leaving the workspace.
- *As any Muslim traveler,* on Fridays the plan flags the **Jumu'ah** midday block so I keep it free.
- *As a careful traveler,* guidance is framed as a recognized position with "consult your local scholar," not a ruling.

---

## 4. Functional Requirements

Testable, numbered `FR-T09-NN`.

| FR | Requirement (observable outcome) | Sub |
|---|---|---|
| FR-T09-01 | Prayer times come from **aladhan** `GET /v1/timings/{DD-MM-YYYY}?latitude&longitude&method`, cached per `(lat,lng,date)` for the day (`API-SPEC §3`). | T09.1 |
| FR-T09-02 | **Qibla** direction from `GET /v1/qibla/{lat}/{lng}` → degrees clockwise from true north; rendered as a compass. | T09.1 |
| FR-T09-03 | When **prayer scheduling is on** (T01 vector), the prayer windows are passed to the planner as part of the **constraint vector** (`CLAUDE §7`). | T09.2 |
| FR-T09-04 | The planner is instructed that **no no-exit activity should span a full prayer window** when the constraint is enabled. | T09.2 |
| FR-T09-05 | The scheduler can **flag a masjid stop** on a route (auto-insert candidate); v0 surfaces the suggestion, not a forced edit. | T09.3 |
| FR-T09-06 | **Jumu'ah:** on Fridays a midday block is flagged so the day keeps it free. | T09.4 |
| FR-T09-07 | **Conflict warnings (v0):** stops overlapping a prayer window render an inline warning in the **workspace** timeline (feeds `FR-T03-15`). | T09.5 |
| FR-T09-08 | The method (calculation convention) is selectable/defaulted sensibly; **Umm al-Qura** is forced for Makkah/Madinah (reused by T15). | T09.1 |
| FR-T09-09 | Times/Qibla show a **freshness** indicator; stale cache is labeled. | T09.1 |
| FR-T09-10 | Guidance/text is **opinion-tagged + scholar-routed**, **never fatwa** (`CLAUDE §12.8`). | all |
| FR-T09-11 | aladhan failure → **cached/known times**; the timeline is **never blocked**. | T09.1 |
| FR-T09-12 | **No precise coordinates in URLs or persisted server-side** — lat/lng used for the immediate query only (D-006, `CLAUDE §8.1`). | T09.1 |
| FR-T09-13 | **Auto-reschedule (solver)** is explicitly **v1.x** — v0 warns, it does not silently move stops. | T09.6 |
| FR-T09-14 | **Ramadan mode** (suhoor/iftar re-architecture) is **v1.x**, flagged not faked. | T09.7 |
| FR-T09-15 | Prayer strip / Qibla / warnings pass **both themes**, no shimmer, reduced-motion, targets ≥ 40px. | all |

---

## 5. UX & UI Specification

Binds to `TRAVELLYAI_DESIGN.md`. A **prayer strip** (next prayer + mono countdown) and a **Qibla compass** (degrees) render in the workspace/Near Me/Hajj contexts. **Conflict warnings** appear inline on affected timeline stops (a calm caution cue, not alarm-red). Guidance carries the "recognized scholarly position · consult your local scholar" tag. Both themes; no shimmer; reduced-motion disables any pulse; keyboard-reachable.

---

## 6. Data Model & API Integration

### 6.1 aladhan (`API-SPEC §3`)
- Timings: `GET https://api.aladhan.com/v1/timings/{DD-MM-YYYY}?latitude={lat}&longitude={lng}&method={m}` — keyless, client-safe, free; cache per `(lat,lng,date)`.
- Qibla: `GET https://api.aladhan.com/v1/qibla/{lat}/{lng}` → `data.direction`.

### 6.2 Constraint hand-off (T02)
- When enabled, the day's prayer windows are serialized into the **constraint vector** the planner already receives every call; T09 computes windows, T02 consumes them. No precise coords leave the immediate call (D-006).

### 6.3 Warnings (T03)
- The workspace renders T09.5 warnings on overlapping stops; T09 provides the conflict data, T03 only displays (FR-T03-15).

---

## 7. AI Behavior & Prompts

T09 introduces **no new prompt**; it **augments** the planner's constraint input. The planner is told (in its existing system prompt, `API-SPEC §2.4`) to respect enabled prayer windows. T09 itself is deterministic (API + window math). Any guidance copy is opinion-tagged, never fatwa.

---

## 8. Edge Cases & Error States

| Case | Behavior |
|---|---|
| aladhan down | Cached/known times; label stale; never block. |
| Location denied | Manual city entry fallback (D-006); times by city. |
| Method ambiguity | Sensible default; Umm al-Qura forced for Haramain. |
| High latitude / no valid time | Show the convention's guidance; don't fabricate a time. |
| Prayer scheduling off | No windows passed; no warnings; planner unconstrained on prayer. |
| Friday | Jumu'ah block flagged (FR-T09-06). |

---

## 9. Dependencies & Cross-Module Links

**Upstream:** aladhan (`API-SPEC §3`); T01 vector (prayer on/off); browser geolocation (one-shot, D-006). **Downstream:** **T02** (windows as constraints), **T03** (renders warnings, FR-T03-15), **T25** ("time before Maghrib" nudges + Qibla), **T15** (Haramain prayer/Qibla widget reuse). **v1.x:** T09.6 solver, T09.7 Ramadan mode.

---

## 10. Definition of Done & Acceptance Criteria

Inherits `DEFINITION-OF-DONE.md`. T09 v0 is done when all FRs pass and:

- [ ] **Accuracy:** times/Qibla match aladhan for location/date/method; freshness shown.
- [ ] **Honesty:** v0 **warns, never silently reschedules**; guidance opinion-tagged, no fatwa.
- [ ] **Privacy:** no coords in URLs or persisted; one-shot location; denied → manual fallback (D-006).
- [ ] **Resilience:** aladhan failure never blocks the timeline.
- [ ] **Reuse:** the prayer/Qibla widget is shared (T15 reuses it; Umm al-Qura for Haramain).
- [ ] **Design:** both themes; no shimmer; reduced-motion; targets ≥ 40px.

---

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

- **OQ-T09-1 — Default calculation method [resolve].** Pick the default `method` and whether the user can override per trip.
- **OQ-T09-2 — Masjid data for auto-insert.** v0 suggestion source — OSM/Overpass + MosqueFinder (shared with T25)? Confirm so T09.3 isn't fabricated.
- **OQ-T09-3 — Prayer-enforcement depth in v1.0 [resolve].** Recommend **best-effort + warnings now, hard auto-solve at v1.x** (mirrors the T02 open question). Confirm.
- **OQ-T09-4 — Warning sensitivity.** What counts as a "conflict" (full window swallowed vs partial overlap)? Set the rule.
- **OQ-T09-5 — Ramadan mode scope (v1.x).** Define suhoor/iftar re-architecture + iftar venue suggestions for when it lands.

---

### Self-review
```bash
FILE="docs/prd/T09-Faith-Aware-Scheduler-PRD-v1.0.md"
echo "== 11 sections =="; for s in "Overview" "Goals" "User Stories" "Functional Requirements" "UX" "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do grep -qi "$s" "$FILE" && echo "ok: $s" || echo "MISSING: $s"; done
echo "== FR count =="; grep -oE "FR-T09-[0-9]+" "$FILE" | sort -u | wc -l
echo "== doctrine =="; grep -qi "aladhan" "$FILE" && echo "ok: aladhan"; grep -qi "qibla" "$FILE" && echo "ok: qibla"; grep -qiE "never fatwa|no fatwa" "$FILE" && echo "ok: no-fatwa"; grep -qiE "warns, never|never silently reschedul|never block" "$FILE" && echo "ok: v0 warn-not-solve"; grep -qiE "coords in URLs|one-shot|watchPosition" "$FILE" && echo "ok: D-006 privacy"
echo "== forbidden (should be empty) =="; grep -niE "shimmer| TODO|lorem" "$FILE"
```
