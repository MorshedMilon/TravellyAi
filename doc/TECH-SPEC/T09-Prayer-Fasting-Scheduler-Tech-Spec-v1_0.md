# T09 · Prayer & Fasting Scheduler — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T09 |
| Companion PRD | `T09-Prayer-Fasting-Scheduler-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 |
| Date | 2026-06-18 |
| Stack | Vanilla JS, Halal Core (prayer/fasting data), T01 prefs |
| Locked sources | CLAUDE.md · HalalCore Tech-Spec · T01/T02/T03 · DECISIONS (OQ-HC-1) · TRAVELLYAI_DESIGN §10 · DEFINITION-OF-DONE.md |

> **How** prayer/fasting timing constrains the itinerary and renders. T09 owns no time math — Halal Core is the source. The **what/why** is in the PRD.

---

## 1. Architecture overview

```
T01 halalMode() + timing prefs (method, asr option)
        │ (inert when Halal Mode off)
        ▼
/assets/js/scheduler.js   (T09)
  ├─ windows(coords,date) ──► Halal Core getTimings/getFastingWindow/isRamadan/getJumuahWindow
  ├─ constrain(skeleton)  ──► soft timing constraints for T02 (avoid prayer/Jumu'ah overlap)
  ├─ prayerStrip(day)     ──► shared widget rendered in T03 timeline
  └─ settingsUI()         ──► method select + neutral Asr toggle ("standard/later")
        │
        └─ all gated on halalMode(); reuses Halal Core (no time math here)
```

## 2. Window fetch (reference shape)

```js
import * as Halal from '/assets/js/halal-core.js';
import { halalMode } from '/assets/js/values.js';

export async function windows(coords, date, method){
  if (!halalMode()) return null;                         // inert when off
  const t = await Halal.getTimings(coords.lat, coords.lng, date, method);
  if (!t.available) return { available:false };          // never guess
  return {
    available:true,
    prayers: t.timings,                                   // Fajr..Isha
    fasting: Halal.getFastingWindow(t.timings),           // Imsak..Maghrib
    ramadan: Halal.isRamadan(t.hijri),
    jumuah:  Halal.getJumuahWindow(date, t.timings)       // Friday Dhuhr or null
  };
}
```

## 3. Itinerary constraint (soft, overridable)

```js
export function constrain(skeleton, w){
  if (!w || !w.available) return skeleton;                // no constraint without data
  return mark(skeleton, slot => {
    if (overlaps(slot, w.jumuah))  return { soft:'jumuah',  note:'Keep free for Jumu\u2019ah?' };
    if (overlaps(slot, w.prayers)) return { soft:'prayer',  note:'Prayer window' };
    if (w.ramadan && within(slot, w.fasting) && slot.type==='food')
                                   return { soft:'fasting', note:'During fasting hours' };
    return null;                                           // soft flags only — never hard-locks
  });
}
```

## 4. Prayer strip + nudge (shared widget)

```js
// reused by T03 (timeline), T25 (near-me), T15 (Haramain)
export function prayerStrip(w){ /* mono times row + "next: Maghrib 18:41" cue */ }
export function nudge(w, now){ return w?.available && minsTo(nextPrayer(w),now) <= 45 ? {...} : null; }
```

## 5. Settings (neutral, no madhab)

```js
// method: Halal Core method ids; asr: neutral 'standard' | 'later' (OQ-HC-1) — NO madhab names
export function settingsUI(prefs){ /* method select + Asr toggle ("standard / later") */ }
// stored in T01 prefs; read by Halal Core on getTimings()
```

## 6. Data store & schema

- No own time store. Persists only timing prefs in the T01 vector (`method`, `asr`). Halal Core caches timings per day.

## 7. Consumption contract (T02/T03)

```js
import { windows, constrain, prayerStrip } from '/assets/js/scheduler.js';
const w = await windows(coords, date, prefs.method);
const planned = constrain(skeleton, w);   // T02
// T03 renders prayerStrip(w) in the day; nudge() drives the gentle reminder
```

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md)

Prayer strip = slim row, mono times, teal accents; fasting band = quiet Imsak→Maghrib band (Ramadan); nudge = calm, overridable; settings = plain-language method + Asr toggle. All gated on Halal Mode. No shimmer; reduced-motion; non-preachy.

## 9. Performance & resilience

- Timings cached by Halal Core; constraint pass is O(slots).
- Unavailable timings → skip constraints + "prayer times unavailable"; never guess.

## 10. Security & integrity

- Client-safe (Halal Core keyless). No secrets.
- Honesty: never a guessed time; soft/overridable constraints; no fatwa/madhab; data source (aladhan via Halal Core) evident.

## 11. Open technical questions

- Asr neutral mapping to Halal Core `school` param without exposing madhab (OQ-HC-1); method defaults (OQ-HC-2); nudge lead time + constraint hardness (OQ-T09-1); fasting-stop strictness (OQ-T09-2).

---

### Self-review
```bash
FILE="docs/tech-specs/T09-Prayer-Fasting-Scheduler-Tech-Spec-v1.0.md"
grep -qi "halalMode" "$FILE" && echo "ok: gated"
grep -qi "never guess\|never a guessed" "$FILE" && echo "ok: no-guess"
grep -qi "halal-core\|getTimings" "$FILE" && echo "ok: reads Halal Core"
grep -niE "madhab|fatwa" "$FILE"   # only forbidding/neutral rule
```
