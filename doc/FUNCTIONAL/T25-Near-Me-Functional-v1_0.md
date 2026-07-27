# T25 · Near Me — Functional Specification v1.0

| Field | Value |
|---|---|
| Module ID | T25 |
| Page | `near-me.html` (+ global "Nearest masjid now") |
| Companion PRD | `T25-Near-Me-PRD-v1.0.md` |
| Companion Tech Spec | `T25-Near-Me-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 |
| Date | 2026-06-18 |
| Doc type | **Functional** — behaviour layer |

> Behaviour for location-aware discovery, the gated halal/prayer layer, and acceptance criteria.

---

## 1. Scope & surfaces

`near-me.html` — map + nearby cards. Plus the global **"Nearest masjid now"** quick action reachable anywhere (D-011). Results also embed into the workspace map (T03).

## 2. Screen behaviour

- **Location** — asks permission; if denied, prompts for a city (no silent default).
- **Map** — teardrop pins (mosque teal, halal-food terracotta, accessible/general teal) with **OSM attribution always visible**; list view alongside.
- **Cards** — name, distance (mono), type, accessibility tags, a brief **safety/area note** (calm, non-alarmist) where signals exist; Halal Score chip **only when Halal Mode on**.
- **"Nearest masjid now"** — one tap → nearest mosque, **works regardless of Halal Mode**.
- **Prayer nudge** — "Maghrib in 40m" strip appears **only when Halal Mode on** and prayer times are available.

## 3. Behaviour rules

- Universal-first: accessible venues, general POIs, and safety context serve everyone with Halal Mode off.
- Halal additive: halal-scored food + prayer nudges appear only with Halal Mode on.
- Honesty: no fabricated venues, mosques, prices, or prayer times; empty → "no nearby data."
- Safety as **context, not alarm** — never fear framing.

## 4. End-to-end flows

**Flow A — General use (Halal Mode off)**
Open near-me → allow location → accessible cafés, POIs, area safety note → no halal chips. "Nearest masjid now" still available if tapped.

**Flow B — Halal-conscious (Halal Mode on)**
Open near-me → halal food with Halal Score chips + nearest mosque + "Maghrib in 35m" nudge.

**Flow C — Nearest masjid, anywhere**
From any page → "Nearest masjid now" → nearest mosque card + directions, regardless of Halal Mode.

**Flow D — No data / denied**
Location denied → city prompt. No nearby data → "No nearby data here," never invented.

## 5. State & transition model

| State | Trigger | Next |
|---|---|---|
| `need-location` | open | permission → `locating` / denied → `city-prompt` |
| `locating` | fix acquired | `results` |
| `results` | Halal Mode on/off | show/hide halal chips + prayer nudge |
| `results` | "Nearest masjid now" | nearest mosque (ungated) |
| any | source down | degrade (owned data / list / no-data) |

## 6. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | Location requested; denial prompts a city, no silent default. | FR-T25-01 |
| AC-2 | Accessible/general venues + safety context show with Halal Mode off. | FR-T25-02 |
| AC-3 | Mosques/prayer rooms show with provenance; absence ≠ none. | FR-T25-03 |
| AC-4 | Halal-scored food + prayer nudges show only with Halal Mode on. | FR-T25-04 |
| AC-5 | "Nearest masjid now" works regardless of Halal Mode. | FR-T25-05 |
| AC-6 | Prices are T04-normalized in mono; none fabricated. | FR-T25-06 |
| AC-7 | Halal Score chips only with Halal Mode on; unverified = neutral chip. | FR-T25-07 |
| AC-8 | Map shows typed pins + OSM attribution; list view available. | FR-T25-08 |
| AC-9 | Safety is non-alarmist context, not fear framing. | FR-T25-09 |
| AC-10 | Prayer/halal/pricing read from shared modules; none reimplemented. | FR-T25-10 |
| AC-11 | Reachable from mobile Map slot; embeds into workspace. | FR-T25-11 |
| AC-12 | No location / no data / source down → honest states, never invented. | FR-T25-12 |

## 7. Empty / error / loading catalogue

| Context | Loading | Error | Empty |
|---|---|---|---|
| Location | "finding you…" | "couldn't get location" → city prompt | city prompt |
| Nearby | card skeletons | "couldn't load nearby" + retry | "no nearby data here" |
| Mosques | from Halal Core | owned-data fallback | "no nearby mosque data" |
| Prayer nudge | — | omit | omit (never guessed) |

## 8. Out of scope / handoffs

- **Prayer time math / mosque data →** Halal Core.
- **Halal scoring →** T08. **Pricing →** T04.
- **Deep safety radar →** T11 (future); v0 uses available signals.
- **Rendering into the trip →** T03.

## 9. Self-review
```bash
FILE="docs/functional/T25-Near-Me-Functional-v1.0.md"
grep -cE "AC-[0-9]+ " "$FILE"   # expect 12
grep -cE "FR-T25-[0-9]{2}" "$FILE"
grep -qi "Nearest masjid now" "$FILE" && echo "ok: D-011 action"
grep -qi "no nearby data\|absence" "$FILE" && echo "ok: honesty"
```
