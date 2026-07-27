# Halal Core (shared service) — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | HC |
| Companion PRD | `HalalCore-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Stack | Vanilla JS module, aladhan (keyless, client), Overpass (keyless), MosqueFinder + `/data/cities/*.json` (owned), Supabase anon (T01 vector) |
| Locked sources | CLAUDE.md · API-SPEC.md §3/§4/§7 · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md · DECISIONS.md |

> Covers **how** the shared Islamic-logic service is structured and served. The **what/why** is in the PRD. References locked docs; does not restate them.

---

## 1. Architecture overview

One module, `/assets/js/halal-core.js`, is the **only** place prayer math, fasting derivation, Qibla, mosque/halal data access, and curated fiqh content access live. Everything is deterministic — **no AI, no server compute**.

```
T01 vector (Halal Mode, strictness)
        │
        ▼
/assets/js/halal-core.js
  ├─ prayer:   getTimings(lat,lng,date,method) ──► aladhan §3  (cache /day)
  ├─ qibla:    getQibla(lat,lng)               ──► aladhan §3
  ├─ fasting:  getFastingWindow() · isRamadan() ──► derived from timings + hijri
  ├─ jumuah:   getJumuahWindow(date,timings)
  ├─ places:   getMosques(lat,lng,r) ──► merge(MosqueFinder + /data + Overpass §4)
  ├─ halal:    SIGNAL_DEFS · loadCity(slug) · venueProximity()   // PRIMITIVES only
  └─ guidance: getGuidance(topicId) ──► curated static, opinion-tagged (no AI)
        │
        └─ consumed by: T08 (composes score) · T09 · T15 · T16 · T25  (import, never reimplement)
```

- **Halal Core emits primitives, not a score.** `SIGNAL_DEFS`, `loadCity()`, `venueProximity()` migrate **out of** `hcs.js` into here; T08's `hcs.js` is revised to import them and keep only `computeHCS()` (the composite formula). Single implementation each (DoD reuse rule).

## 2. Public API (stable contract)

```js
// /assets/js/halal-core.js — shape, not full impl
export async function getTimings(lat, lng, date, method)   // → { available, timings:{Fajr..Isha,Imsak,Maghrib,...}, hijri } | { available:false }
export async function getQibla(lat, lng)                    // → { available, direction } | { available:false }
export function   getFastingWindow(timings)                 // → { imsak, maghrib } | null
export function   isRamadan(hijri)                          // → boolean
export function   getJumuahWindow(date, timings)            // → { start, end } | null   (Friday Dhuhr)
export async function getMosques(lat, lng, radius)          // → [{ id, name, lat, lng, source, distance_m }]
export const      SIGNAL_DEFS                                // halal signal enums + weight defaults (primitives for T08)
export async function loadCity(slug)                         // → city venue data (for T08/T25)
export function   venueProximity(venue, coords)             // → meters (Near Me match helper)
export async function getGuidance(topicId)                  // → { id, body, opinionTag, source } (curated, never generated)
export function   halalMode()                                // → reads T01 vector; false ⇒ faith outputs inert
```

## 3. Prayer / fasting / Qibla (reference shape)

```js
const ALADHAN = 'https://api.aladhan.com/v1';
const memo = new Map();   // key: `${kind}:${lat}:${lng}:${date}:${method}`

export async function getTimings(lat, lng, date, method) {
  if (!halalMode()) return { available:false, reason:'halal-mode-off' };
  const key = `t:${round(lat)}:${round(lng)}:${date}:${method}`;
  if (memo.has(key)) return memo.get(key);
  try {
    const r = await fetchWithTimeout(`${ALADHAN}/timings/${date}?latitude=${lat}&longitude=${lng}&method=${method}`);
    const j = await r.json();
    const out = { available:true, timings:j.data.timings, hijri:j.data.date.hijri };
    memo.set(key, out); return out;
  } catch { return { available:false, reason:'aladhan-unavailable' }; }   // never guess a time
}
```
- `getFastingWindow` = `{ imsak: timings.Imsak, maghrib: timings.Maghrib }`. `isRamadan` reads `hijri.month.number === 9`.
- Cache per (lat,lng,date) for the day (API-SPEC §3).

## 4. Mosque / halal place data (merge + provenance)

```js
export async function getMosques(lat, lng, radius) {
  const owned   = await mosqueFinderNear(lat, lng, radius);   // source:'mosquefinder'
  const curated = await fromCityData(lat, lng, radius);       // source:'owned'
  let osm = [];
  try { osm = await overpassMosques(lat, lng, radius); }       // source:'osm'
  catch { /* degrade: owned + curated still returned */ }
  return dedupeByProximity([...owned, ...curated, ...osm]);    // each record keeps its source
}
```
- Overpass tag map per API-SPEC §4 (`amenity=place_of_worship`+`religion=muslim`). Cache per (lat,lng,category,radius), short TTL; degrade to owned data if Overpass is down.
- **Provenance required** on every record (PRD FR-HC-05).

## 5. Halal scoring primitives (boundary with T08)

```js
// MOVED here from hcs.js — Halal Core owns the definitions + loaders:
export const SIGNAL_DEFS = { food_cert:{...}, alcohol:{...}, prayer:{...}, modesty:{...}, community:{...} };
export async function loadCity(slug) { /* fetch /data/cities/{slug}.json, cache */ }
export function venueProximity(venue, coords) { /* meters */ }
// T08 (hcs.js, revised) imports these and keeps ONLY the composite:
//   import { SIGNAL_DEFS, loadCity, venueProximity } from '/assets/js/halal-core.js';
//   export function computeHCS(signals) { /* weighting + banding — stays in T08 */ }
```
Halal Core never returns a Halal Trust Score — that composition belongs to T08 (PRD §9 boundary).

## 6. Curated guidance access (no AI)

```js
export async function getGuidance(topicId) {
  const item = GUIDANCE[topicId];                 // static, scholar-reviewed content
  return item ? { ...item, opinionTag:item.opinionTag, source:item.source } : null;
}
```
- Content is authored, reviewed, and shipped as static data; `getGuidance` returns it verbatim with its opinion/source tag. **No runtime generation, summarization, or rephrasing.** A `scripts/validate-guidance.mjs` asserts every guidance item has an `opinionTag` + `source` and contains no fatwa/madhab tokens (CI honesty gate, mirrors T08's validator).

## 7. Consumption contract (T08/T09/T15/T16/T25)

```js
import * as Halal from '/assets/js/halal-core.js';
const t = await Halal.getTimings(lat, lng, ddmmyyyy, method);   // T09 scheduler, T25 nudges
const q = await Halal.getQibla(lat, lng);                       // T09.1 / T25.8 compass
const m = await Halal.getMosques(lat, lng, 1500);               // T25 near-me, T15
const city = await Halal.loadCity('istanbul');                  // T08 score / T25
// T08: import SIGNAL_DEFS + loadCity, then computeHCS() locally
```
No consumer calls aladhan/Overpass directly or redefines signal/prayer logic (DoD reuse rule).

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md)

Halal Core renders nothing. Consumers must: numerics in **mono**; mosque pins **teal**, halal-food **terracotta**; show the **aladhan source** for prayer times; render guidance with its **opinion/source tag** visible and never as a ruling; devotional/Arabic styling **Hajj/Umrah only**. No shimmer; `prefers-reduced-motion` honored.

## 9. Performance & resilience

- Prayer times cached per day; Qibla effectively static per location; POI cached short-TTL with map-pan debounce.
- aladhan/Overpass: timeout 8–10s, ≤2 retries w/ backoff (API-SPEC §6), then typed `available:false`.
- Aggregate degradation: Near Me falls back to owned data; scheduler shows "times unavailable" rather than guessing.
- All functions O(n) over small lists — negligible.

## 10. Security & integrity

- Keyless, client-safe calls only (aladhan, Overpass); Supabase **anon** key for the T01 vector (RLS-protected). No service-role in client.
- **Honesty gates (the faith-layer moat):** never emit a guessed prayer time; never fabricate mosque/halal records (absence ≠ none); never generate fiqh content; validator enforces opinion/source tags + no fatwa/madhab tokens before deploy (DoD L3).

## 11. Open technical questions

- Asr `school` exposure without madhab labels (PRD OQ-HC-1) → neutral toggle; log D-012.
- Region→`method` default table (OQ-HC-2) → finalize; log D-013.
- High-latitude timing strategy (which aladhan `latitudeAdjustmentMethod`) → pick a default + surface "approximate" note.
- Guidance content store: inline JS const vs `/data/guidance/*.json` → prefer `/data` for reviewability.

---

### Self-review
```bash
FILE="docs/tech-specs/HalalCore-Tech-Spec-v1.0.md"
grep -niE "shimmer|lorem|service[_-]?role.*client" "$FILE"   # should be clean
grep -qi "getTimings" "$FILE"   && echo "ok: prayer API present"
grep -qi "SIGNAL_DEFS" "$FILE"  && echo "ok: primitives boundary present"
grep -qi "never generate" "$FILE" && echo "ok: no-AI guidance gate present"
grep -qi "provenance\|source" "$FILE" && echo "ok: provenance present"
```
