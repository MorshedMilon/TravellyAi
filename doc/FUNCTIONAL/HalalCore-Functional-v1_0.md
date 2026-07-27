# Halal Core (shared service) — Functional Contract v1.0 (light)

| Field | Value |
|---|---|
| Module ID | HC |
| Companion PRD | `HalalCore-PRD-v1.0.md` |
| Companion Tech Spec | `HalalCore-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Doc type | **Functional (light)** — backend service, no UI; this is a behavioural contract, not a screen walkthrough |

> Halal Core has no screens. A *light* Functional Doc defines the **observable behaviour consumers can rely on** — inputs, outputs, gating, and degradation — plus acceptance criteria mapped to the FRs. (Full screen-by-screen Functional Docs are for user-facing modules; this is the agreed "light" shape from the Spec Backlog §1.)

---

## 1. Behavioural guarantees (what a consumer can rely on)

| Capability | Input | Guaranteed output | Guarantee |
|---|---|---|---|
| Prayer times | lat, lng, date, method | full timings or `{available:false}` | never a guessed time |
| Qibla | lat, lng | degrees from true north, or `{available:false}` | from aladhan, not computed locally |
| Fasting window | timings | `{imsak, maghrib}` | derived, not invented |
| Ramadan flag | hijri | boolean | from Hijri month 9 |
| Jumu'ah window | date, timings | Friday Dhuhr window or null | null on non-Fridays |
| Mosques/prayer rooms | lat, lng, radius | records **with source** | absence ≠ "none exist" |
| Halal primitives | — | `SIGNAL_DEFS`, `loadCity`, `venueProximity` | primitives only — **never a score** |
| Guidance | topicId | curated content + opinion/source tag | **never AI-generated** |

## 2. Gating behaviour (Halal Mode)

| Halal Mode (T01) | Behaviour |
|---|---|
| **On** | All faith capabilities active; consumers may render prayer strips, Qibla, mosque nudges, fasting windows. |
| **Off** | Prayer/fasting/Qibla outputs return inert (`available:false, reason:'halal-mode-off'`); consumers render the general (non-faith) experience. Halal scoring primitives remain available (halal data is useful to non-Halal-Mode users too, e.g. dietary filters). |

## 3. Degradation behaviour (what consumers see when sources fail)

| Failure | Halal Core returns | Consumer expectation |
|---|---|---|
| aladhan down | `{available:false, reason:'aladhan-unavailable'}` | show last-cached or "prayer times unavailable" — never a fabricated time |
| Overpass down | mosque list from owned data only | "showing saved mosque data" — still usable |
| Geolocation denied | n/a (no coords passed) | prompt for location/city; no silent default |
| No data for area | empty list (not error) | "no nearby data" — never invented records |
| Method unset | region default used, flagged | may show "using default calculation method" |

## 4. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | `getTimings` returns aladhan timings for known coords/date/method; identical to a direct aladhan call. | FR-HC-01 |
| AC-2 | `getQibla` returns degrees matching aladhan for the location. | FR-HC-02 |
| AC-3 | Fasting window = Imsak→Maghrib; Ramadan flag true only in Hijri month 9. | FR-HC-03 |
| AC-4 | Jumu'ah window returns only on Fridays. | FR-HC-04 |
| AC-5 | Mosque results merge owned + Overpass and every record carries a `source`. | FR-HC-05 |
| AC-6 | Halal Core exposes `SIGNAL_DEFS`/`loadCity`/`venueProximity` and **never** returns a Halal Trust Score. | FR-HC-06 |
| AC-7 | `getGuidance` returns curated content with an opinion/source tag; no runtime generation. | FR-HC-07 |
| AC-8 | With Halal Mode off, prayer/fasting/Qibla outputs are inert. | FR-HC-08 |
| AC-9 | All external calls in-browser are keyless/client-safe; no secrets in bundle. | FR-HC-09 |
| AC-10 | Repeat calls within a day/TTL hit cache, not the network. | FR-HC-10 |
| AC-11 | Source-failure paths return typed `available:false` and consumers don't crash. | FR-HC-11 |
| AC-12 | Grep of Halal Core content/labels finds no fatwa or madhab framing. | FR-HC-12 |

## 5. Out of scope / handoffs

- **Halal Trust Score composition →** T08 (`computeHCS`), using Halal Core primitives.
- **Prayer-strip / Qibla-compass UI →** T09.1 / T25.8 (defined where first used, reused).
- **Calculation-method & Asr-timing settings UI →** T09 settings (Halal Core only reads the chosen values).
- **Curated content authoring →** content sprint (scholar source set, OQ-HC-3 / OQ-T15-1).

## 6. Self-review
```bash
FILE="docs/functional/HalalCore-Functional-v1.0.md"
grep -qi "Acceptance criteria" "$FILE" && echo "ok: AC section"
grep -cE "AC-[0-9]+ " "$FILE"                 # expect 12
grep -cE "FR-HC-[0-9]{2}" "$FILE"             # every AC traces to an FR
grep -niE "shimmer|lorem" "$FILE"             # clean
```
