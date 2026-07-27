# T09 · Faith-Aware Scheduler — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T09 |
| Companion PRD | `T09-Faith-Aware-Scheduler-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 → 2 / 🔵 |
| Date | 2026-06-16 |
| Stack | Vanilla JS (`scheduler.js`, shared widget), aladhan.com (keyless, client-safe), browser Geolocation (one-shot), reused by T03/T15/T25 |
| Locked sources | `CLAUDE §7/§8.1/§12.8` · `API-SPEC §3` (aladhan + Qibla) / `§9` (caching) · `TRAVELLYAI_DESIGN.md` · `DEFINITION-OF-DONE.md` · `T02 Tech-Spec` (constraint vector) · `T03 §10` (warnings) · `DECISIONS (D-006)` |

> Covers **how** prayer times/Qibla are fetched, how windows become constraints + warnings, and how the widget is shared. **What/why** in the PRD. v0 **warns, never auto-reschedules**.

**Provenance tags:** **[live]** = built from families; shared widget reused by T15.

---

## 1. Architecture overview
```
geolocation (one-shot) | manual city ─► (lat,lng)
        │  no coords in URLs / not persisted (D-006)
        ▼
aladhan ─► getTimings(lat,lng,date,method) ─► cache (lat,lng,date)  ─► windows[]
aladhan ─► getQibla(lat,lng) ─► degrees ─► Qibla compass
        │
windows ─► serializeForVector() ─► T02 constraint vector (planner respects enabled windows)
windows ─► detectConflicts(itinerary) ─► T03 renders inline warnings (FR-T03-15)  [display + warn only]
shared widget: prayer strip (next + mono countdown) + Qibla — reused by T03 / T15 (Umm al-Qura) / T25
```

## 2. aladhan fetch & cache (`API-SPEC §3`)
```js
async function getTimings(lat, lng, date, method) {                 // date = DD-MM-YYYY
  const key = `${round(lat)},${round(lng)},${date},${method}`;
  if (cache[key]) return cache[key];
  const r = await fetch(`https://api.aladhan.com/v1/timings/${date}?latitude=${lat}&longitude=${lng}&method=${method}`);
  const data = (await r.json()).data.timings;                       // keyless, client-safe, free
  return (cache[key] = data);                                       // cache per (lat,lng,date) for the day
}
async function getQibla(lat, lng) {
  const r = await fetch(`https://api.aladhan.com/v1/qibla/${lat}/${lng}`);
  return (await r.json()).data.direction;                           // degrees clockwise from true north
}
```
- Failure → return last cached/known times, label **stale**; never block (FR-T09-11).

## 3. Prayer windows & Jumu'ah
```js
function toWindows(timings) { /* {Fajr..Isha} → [{name, start, end}] with a duration buffer */ }
function isJummah(date) { return new Date(date).getDay() === 5; } // flag a midday block on Fridays (FR-T09-06)
```
- **Method:** default per OQ-T09-1; **Umm al-Qura forced** for Makkah/Madinah coordinates (shared with T15).

## 4. Constraint hand-off to T02
```js
function serializeForVector(windows, on) {
  return on ? { prayer_scheduling: true, prayer_windows: windows } : { prayer_scheduling: false };
}
```
- Merged into the **existing** constraint vector the planner gets every call; the planner system prompt already says to respect enabled windows (no no-exit activity spanning a full window, FR-T09-04). T09 computes; T02 consumes.

## 5. Conflict detection → T03 warnings (v0)
```js
function detectConflicts(itinerary, windows) {
  // for each stop, flag if it fully spans a prayer window (sensitivity per OQ-T09-4)
  return conflicts; // [{ day, stop_id, prayer }]
}
```
- T03 renders these inline (calm caution cue) — **display + warn only**. v0 **does not move stops** (FR-T09-13); the auto-solver is v1.x.

## 6. Masjid auto-insert (T09.3, v0 = suggest)
- Surfaces a masjid **suggestion** on a route (candidate source OSM/Overpass + MosqueFinder, shared with T25 — OQ-T09-2). v0 suggests; it does not force an edit.

## 7. Shared widget rendering
- `renderPrayerStrip(timings)` (next prayer + mono countdown), `renderQibla(deg)` (compass). Reused by T03 (workspace), T15 (Haramain, Umm al-Qura), T25 (Near Me "time before Maghrib"). Both themes; pulse disabled under reduced-motion.

## 8. Errors & edge cases
| Case | Handling |
|---|---|
| aladhan down | Cached/known; stale label; no block. |
| Location denied | Manual city entry (D-006). |
| High-latitude no-time | Show the convention's guidance; never fabricate a time. |
| Scheduling off | No windows passed; no warnings. |

## 9. Performance & resilience
- One cached fetch per (lat,lng,date); window math is O(prayers); conflict scan is O(stops). No blocking.

## 10. Security & privacy
- **One-shot geolocation only** (no `watchPosition`); **no coords in URLs or persisted** — used for the immediate query only (D-006, `CLAUDE §8.1`). aladhan is keyless/client-safe; no secrets.

## 11. v1.x extensions (seams)
- **T09.6 solver:** `autoReschedule(itinerary, windows)` — moves/splits stops to clear windows. · **T09.7 Ramadan mode:** re-architect the day around suhoor/iftar + iftar venue suggestions.

## 12. Open technical questions
- Default method (OQ-T09-1) · masjid data source (OQ-T09-2) · enforcement depth (OQ-T09-3, warn-now/solve-v1.x) · conflict sensitivity (OQ-T09-4) · Ramadan scope (OQ-T09-5).

---

### Self-review
```bash
FILE="docs/tech-specs/T09-Faith-Aware-Scheduler-Tech-Spec-v1.0.md"
echo "== mechanisms =="; for k in "getTimings" "getQibla" "toWindows" "isJummah\|Jum" "serializeForVector" "detectConflicts" "Umm al-Qura"; do grep -qiE "$k" "$FILE" && echo "ok: $k" || echo "MISSING: $k"; done
echo "== doctrine =="; grep -qiE "display \+ warn|warn only|does not move" "$FILE" && echo "ok: v0 warn-not-solve"; grep -qiE "watchPosition|one-shot|no coords in URLs" "$FILE" && echo "ok: D-006"; grep -qi "aladhan" "$FILE" && echo "ok: aladhan"
echo "== forbidden (should be empty) =="; grep -niE "shimmer|fatwa| TODO|lorem" "$FILE"
```
