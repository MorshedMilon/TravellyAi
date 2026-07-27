# Halal Core (shared service) — Product Requirements (PRD) v1.0

| Field | Value |
|---|---|
| Module ID | HC (shared service — no T-code; consumed by T08/T09/T15/T16/T25) |
| Companion Tech Spec | `HalalCore-Tech-Spec-v1.0.md` |
| Companion Functional | `HalalCore-Functional-v1.0.md` (light — backend service) |
| Phase / Status | 1 / 🟢 MVP ⭐ |
| Date | 2026-06-18 |
| Layer | Layer 4 · Halal Core |
| Locked sources | CLAUDE.md · API-SPEC.md §3 (aladhan) §4 (Overpass) §7 (Supabase) · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md · DECISIONS.md · Master Module List v1.3 |

> Halal Core is the **single source of truth for Islamic logic**. Prayer/fasting timing, Qibla, mosque & prayer-room data, halal scoring **primitives**, and fiqh-aware guidance content live here once and are *consumed* by T08/T09/T15/T16/T25. No module reimplements prayer math or halal data access. **No madhab framing** (IslamicInfo inheritance-calculator precedent); **no fatwa language**; ritual/fiqh content is curated and scholar-reviewed, never AI-generated.

---

## 1. Overview & Purpose

Before v1.3, prayer-time math, fasting windows, and halal data access were spread across T08, T09, and T15 — three implementations of the same logic. Halal Core consolidates them into one client-side service module so the logic is written, tested, and corrected **once**.

It **provides** (does not render): prayer-time computation (aladhan-grounded), Qibla direction, Ramadan/fasting windows, Jumu'ah handling, mosque/prayer-room dataset access (MosqueFinder + Overpass + owned data), halal scoring *primitives* (signal definitions, dataset loaders, proximity helpers), and access to curated fiqh-aware guidance content.

**Boundary it does not cross:** Halal Core supplies primitives; **T08 composes** them into the Halal Trust Score (the weighting/banding formula stays in T08). Halal Core has **no UI of its own** and **no AI generation**.

## 2. Goals & Success Metrics

| Goal | Metric | Target (v1.0) |
|---|---|---|
| Zero duplication | Implementations of prayer-time math in the codebase | exactly 1 (Halal Core) |
| Accurate timing | Prayer times match aladhan for (lat,lng,date,method) | 100% (it *is* aladhan) |
| Graceful degradation | Consumers stay usable when aladhan/Overpass fail | no hard failures |
| Honest guidance | AI-generated fiqh/ritual content | 0 (curated only) |
| Correct gating | Prayer/fasting features off when Halal Mode off | 100% |

## 3. User Stories & Personas

- **Consuming module (T09 Scheduler):** "Give me today's prayer windows for these coords so I can constrain the itinerary — I won't compute them myself."
- **Consuming module (T08 Halal Score):** "Give me the halal signal primitives and prayer-room/mosque-proximity data so I can compute the Trust Score."
- **Consuming module (T25 Near Me):** "Tell me the nearest mosque and whether there's still time before Maghrib."
- **Consuming module (T15 Hajj/Umrah):** "Give me Haramain prayer context and the curated, opinion-tagged ritual guidance — never a generated ruling."
- **Muslim end user (indirect):** "Every part of the app agrees on my prayer times and treats halal data consistently."

## 4. Functional Requirements (testable)

| ID | Requirement |
|---|---|
| FR-HC-01 | Halal Core MUST expose prayer-time computation for a (lat, lng, date, method) returning the full timings set (Fajr…Isha, Sunrise, Imsak, Maghrib, Midnight) as `HH:MM`, sourced from aladhan (API-SPEC §3). |
| FR-HC-02 | Halal Core MUST expose Qibla direction (degrees clockwise from true north) for (lat, lng). |
| FR-HC-03 | Halal Core MUST derive fasting windows (Imsak→Maghrib) and a Ramadan flag from the Hijri date in the aladhan response. |
| FR-HC-04 | Halal Core MUST expose Jumu'ah handling (Friday Dhuhr window identification) for scheduler/near-me consumers. |
| FR-HC-05 | Halal Core MUST expose mosque/prayer-room dataset access by merging owned data (MosqueFinder, `/data`) with Overpass results, with provenance per record. |
| FR-HC-06 | Halal Core MUST expose halal scoring **primitives** (signal enums/weights definitions, city-data loader, venue↔location proximity helper) for T08 to compose — Halal Core MUST NOT itself emit a Halal Trust Score. |
| FR-HC-07 | Halal Core MUST expose access to curated fiqh-aware guidance content, returned with an opinion/source tag; it MUST NOT generate or synthesize ritual rulings. |
| FR-HC-08 | Halal Core MUST read Halal Mode + halal strictness from T01; prayer/fasting features MUST be inert when Halal Mode is off. |
| FR-HC-09 | Halal Core MUST use only client-safe, keyless calls in-browser (aladhan, Overpass) per API-SPEC §0; no secrets. |
| FR-HC-10 | Halal Core MUST cache prayer times per (lat,lng,date) for the day and POI lookups per (lat,lng,category,radius) for a short TTL. |
| FR-HC-11 | Halal Core MUST degrade gracefully: aladhan/Overpass failure returns a typed "unavailable" result; consumers fall back (e.g. Near Me → owned data) without crashing. |
| FR-HC-12 | Halal Core MUST contain **no madhab framing** and **no fatwa language** anywhere in its content or labels. |

## 5. UX & UI Spec (bound to TRAVELLYAI_DESIGN.md)

Halal Core has **no UI of its own** — it returns data. It defines the **rendering contract** every consumer must honor:

- Prayer times / Qibla / costs render as **JetBrains Mono** numerics (SKILL §2).
- Mosque pins use **teal**; halal-food markers **terracotta** (SKILL §7, §9).
- Fiqh/ritual guidance is rendered with its **opinion/source tag visible**; never styled as an authoritative ruling.
- Devotional/Arabic styling (gold italic serif) is **contextual** — Hajj/Umrah surfaces (T15) only, not general pages (SKILL §6).
- Consumers MUST display the data source for prayer times (aladhan) where shown — never present computed times as the app's own claim.

Shared UI components that *consume* Halal Core (prayer-time strip, Qibla compass) are defined where first used (T09.1/T25.8) and reused — they are not owned by Halal Core.

## 6. Data Model & API Integration (ref API-SPEC.md)

- **aladhan.com** (§3) — keyless, client-safe: `timings/{DD-MM-YYYY}` (with `method`), `qibla/{lat}/{lng}`. Response carries `data.timings` + `data.date.hijri`.
- **Calculation method** (`method` id: 2=ISNA, 3=MWL, 4=Umm al-Qura) — default per region; user-overridable in T09 settings. Halal Core reads the chosen method; it does not own the setting UI.
- **Overpass** (§4) — mosques (`amenity=place_of_worship`+`religion=muslim`), halal food (`diet:halal`); merged with **MosqueFinder** owned data + `/data/cities/*.json`.
- **Halal scoring primitives** — the signal definitions + city-data loader currently inside `hcs.js` migrate **into** Halal Core; T08's `hcs.js` is revised to import them and keep only the composite formula (see §9 + T08 revision in the backlog).
- **T01 vector** (Supabase `profiles`, §7) — Halal Mode + halal strictness read at call time.

## 7. AI Behavior & Prompts

**No AI in Halal Core.** All outputs are deterministic (aladhan/Overpass/owned data) or curated static content. Fiqh-aware guidance is **curated and scholar-reviewed**, stored as static content with an opinion/source tag, and returned as-is — **never generated, summarized, or rephrased by an AI at runtime**. This is the honesty gate for the faith layer: it parallels the T08 "never synthesize a score" rule.

## 8. Edge Cases & Error States

| Case | Behaviour |
|---|---|
| aladhan unavailable / timeout | Return typed `{ available:false }`; consumer shows last-cached or a neutral "prayer times unavailable" — never a guessed time. |
| Geolocation denied | No coords → prayer/Qibla features prompt for a location or city; no silent default. |
| High-latitude / polar timings | Pass aladhan's high-latitude handling through; surface a note when timings are approximate. |
| No mosque data for area | Merge yields empty → "no nearby mosque data" (absence ≠ none-exist); never fabricate. |
| Method not set | Use region default; flag that it's a default, not a user choice. |
| Halal Mode off | All prayer/fasting outputs inert; consumers render general (non-faith) experience. |
| Asr school difference | See OQ-HC-1 — expose the timing difference without madhab labels. |

## 9. Dependencies & Cross-Module Links

- **Depends on:** T00 (`user_id`/session), T01 (Halal Mode + halal strictness).
- **Consumed by:** T08 (primitives → Trust Score), T09 (prayer/fasting windows), T15 (Haramain context + curated guidance), T16 (heritage, future), T25 (near-me mosque/halal + Maghrib nudges).
- **Module boundary (important):** Halal Core owns **primitives + data access**; T08 owns the **composite Halal Trust Score formula**. The dataset loader + signal definitions move from `hcs.js` into Halal Core (T08 revision item).
- **Shared module:** one `/assets/js/halal-core.js`; no consumer reimplements prayer math or halal data access (DoD reuse rule).

## 10. Definition of Done (ref DEFINITION-OF-DONE.md)

- **L0 (this doc):** 11 sections; FRs testable + numbered; **no madhab / no fatwa** grep clean; open questions mirrored to §11 / DECISIONS.md.
- **L1 (built):** single `halal-core.js`; unit tests for prayer-window parsing, fasting/Ramadan derivation, Jumu'ah identification, proximity helper, and graceful-degradation paths; provenance present on every mosque/halal record; no second prayer-math implementation anywhere (grep gate); client-safe keyless only.
- **AI gate:** N/A — declared (§7); curated content carries opinion/source tags.

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

| ID | Question | Proposed | Status |
|---|---|---|---|
| OQ-HC-1 | How to expose the **Asr timing difference** (aladhan `school` 0/1) without madhab framing? | Neutral "Asr timing: standard / later" toggle in T09 settings, no school names. | Open → log D-012 |
| OQ-HC-2 | Default calculation `method` per region mapping. | Table: Umm al-Qura for KSA/Haramain, ISNA for N. America, MWL elsewhere. | Open → D-013 |
| OQ-HC-3 | Scholar source set for curated fiqh/ritual guidance (shared with OQ-T15-1). | Lock a named, reviewable source list before content authoring. | Open |
| OQ-HC-4 | When community/halal data moves to Supabase, recompute primitives on read vs nightly. | Decide at v1.x (mirrors T08 OQ). | Open |

> Locked inheritance: **no madhab framing**, consistent with the inheritance-calculator precedent (Master Module List v1.3 cross-cutting decisions). Not re-opened.

---

### Self-review
```bash
FILE="docs/prd/HalalCore-PRD-v1.0.md"
for h in "Overview & Purpose" "Goals & Success Metrics" "User Stories" "Functional Requirements" \
         "UX & UI" "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do
  grep -qi "$h" "$FILE" && echo "ok: $h" || echo "MISSING: $h"; done
grep -niE "fatwa|madhab|shimmer|lorem" "$FILE"     # content must not assert these; only rules naming them are ok
grep -cE "FR-HC-[0-9]{2}" "$FILE"                  # expect 12
```
