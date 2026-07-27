# T25 · Near Me — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T25 |
| Companion PRD | `T25-Near-Me-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 |
| Date | 2026-06-18 |
| Stack | Vanilla JS, geolocation, OSM/Leaflet, Halal Core / T08 / T04 |
| Locked sources | CLAUDE.md · DECISIONS D-011 · HalalCore Tech-Spec · T08 · T04 · TRAVELLYAI_DESIGN §10 · DEFINITION-OF-DONE.md |

> **How** nearby discovery is assembled and drawn. T25 reads shared modules; it owns no prayer/halal/pricing logic. The **what/why** is in the PRD.

---

## 1. Architecture overview

```
device location (or chosen city)
        │
        ▼
/assets/js/near-me.js   (T25)
  ├─ getNearby(coords) ──► Halal Core getMosques() + accessible/general POIs
  ├─ score(venues)     ──► T08 getVenueHCS() (gated halalMode())
  ├─ price(venues)     ──► T04 totalCost()/normalize (display ccy)
  ├─ prayerNudge()     ──► Halal Core getTimings() (gated; Maghrib soon?)
  └─ render()          ──► Leaflet map (OSM attribution) + cards + list
        │
        └─ "Nearest masjid now" (D-011) → getMosques() nearest, works regardless of halalMode()
```

## 2. Nearby assembly (reference shape)

```js
import * as Halal from '/assets/js/halal-core.js';
import { getVenueHCS } from '/assets/js/hcs.js';
import { toDisplay } from '/assets/js/pricing.js';
import { halalMode } from '/assets/js/values.js';

export async function getNearby(coords, radius=1500){
  const mosques = await Halal.getMosques(coords.lat, coords.lng, radius);  // provenance per record
  const venues  = await fetchVenues(coords, radius);                        // accessible/general + halal food
  return venues.map(v => ({
    ...v,
    distance_m: Halal.venueProximity(v, coords),
    hcs: (halalMode() && v.category==='food') ? getVenueHCS(v.cityData, {venue_id:v.id}) : null,
    price: v.priceItem ? null /* normalized at render via toDisplay */ : null
  })).concat(mosques);
}
```

## 3. "Nearest masjid now" (D-011, ungated)

```js
export async function nearestMasjid(coords){
  const m = await Halal.getMosques(coords.lat, coords.lng, 5000);
  return m.sort((a,b)=>a.distance_m-b.distance_m)[0] || null;  // null → "no nearby data"
}
// discrete opt-in request — works even with Halal Mode off (PRD FR-05).
```

## 4. Prayer-aware nudge (gated)

```js
export async function prayerNudge(coords){
  if (!halalMode()) return null;
  const t = await Halal.getTimings(coords.lat, coords.lng, today(), method());
  if (!t.available) return null;                 // never a guessed time
  return minsUntil(t.timings.Maghrib) <= 45 ? { type:'maghrib', mins:minsUntil(t.timings.Maghrib) } : null;
}
```

## 5. Honesty & provenance

- Mosque/venue records keep `source` (Halal Core provenance); empty results render "no nearby data," never fabricated (PRD FR-03/12).
- Halal Score chips only when Halal Mode on; unverified venues show T08's neutral chip.
- Prices normalized via T04 (provenance-tagged); none invented.

## 6. Data store & schema

- No own store (v0). Optional saved-place prefs later. Caching via Halal Core (POI/timings) + T04 (rates).

## 7. Consumption contract (T03)

```js
import { getNearby } from '/assets/js/near-me.js';
const nearby = await getNearby(coords);
// workspace embeds nearby pins/cards into its map pane.
```

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md §10)

Leaflet/OSM map; teardrop pins (mosque teal, halal-food terracotta, accessible/general teal); **OSM attribution always visible**. Cards: name, distance (mono), type, Halal Score chip (gated), accessibility tags, brief safety/area note (calm, non-alarmist). Maghrib nudge strip gated. Mobile-primary (≥40px), no shimmer, reduced-motion.

## 9. Performance & resilience

- POI + timings cached by Halal Core; geolocation requested once per session.
- Overpass down → owned mosque data (degrade); location denied → city prompt; map fail → list fallback.

## 10. Security & integrity

- Client-safe keyless calls (Halal Core); Supabase anon if saving prefs. No secrets.
- Honesty: never fabricate a venue/mosque/price/prayer time; absence shown honestly; non-alarmist safety copy.

## 11. Open technical questions

- v0 safety signal source (OQ-T25-1); radius/categories (OQ-T25-2); nudge threshold (OQ-T25-3); venue/POI source for accessible/general beyond mosques.

---

### Self-review
```bash
FILE="docs/tech-specs/T25-Near-Me-Tech-Spec-v1.0.md"
grep -qi "nearestMasjid\|Nearest masjid" "$FILE" && echo "ok: D-011 action"
grep -qi "never a guessed\|never fabricate\|no nearby data" "$FILE" && echo "ok: honesty"
grep -qi "OSM attribution" "$FILE" && echo "ok: OSM"
grep -qi "halalMode" "$FILE" && echo "ok: halal gate"
```
