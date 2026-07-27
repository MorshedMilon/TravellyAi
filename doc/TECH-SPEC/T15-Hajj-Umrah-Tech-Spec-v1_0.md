# T15 · Hajj & Umrah Suite — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T15 |
| Companion PRD | `T15-Hajj-Umrah-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 v0 |
| Date | 2026-06-18 |
| Refreshes | the prior "Hajj-Umrah-Flagship" tech spec (now consumes Halal Core; opt-in framing) |
| Stack | Vanilla JS, curated JSON content, Halal Core (prayer/Qibla), Supabase (progress), T04 (pricing) |
| Locked sources | CLAUDE.md · HalalCore Tech-Spec · T04 · T09 · API-SPEC §7/§8 · TRAVELLYAI_DESIGN §11.3 · DEFINITION-OF-DONE.md |

> **How** the suite is built and served. v0 is content-driven, static-first; **no AI generates ritual content**. The **what/why** is in the PRD.

---

## 1. Architecture overview

```
/data/hajj/steps.json (curated, scholar-reviewed)
        │ loadSteps()
        ▼
/assets/js/hajj.js   (T15)
  ├─ renderHero()        // night-sky, countdown/plan/nights pills
  ├─ renderTimeline(steps, progress)   // gold→teal spine; complete/current/pending
  ├─ renderStepCard(step)              // serif+Arabic, checklist, guidance(tag:opinion+sources)
  ├─ Haramain widget  ──► Halal Core getTimings(Umm al-Qura) + getQibla()   (reuse T09)
  ├─ progress         ──► Supabase hajj_progress (RLS) | guest localStorage
  └─ package price    ──► T04 (display ccy, provenance)
```
- All ritual content is curated JSON; Halal Core supplies prayer/Qibla; T04 supplies price. T15 reimplements none of them.

## 2. Ritual-step content model (`/data/hajj/steps.json` — canonical)

```json
{
  "hijri_year": 1446,
  "steps": [
    { "id":"ihram", "title_en":"Enter the state of Ihram", "title_ar":"الإحرام",
      "checklist":["Ghusl","Ihram garments","Intention (niyyah)","Begin Talbiyah"],
      "guidance": { "tag":"opinion", "consult_note":"Confirm with your scholar",
                    "body":"…", "sources":["…"] } }
    /* … 14 steps total (PRD OQ-T15-2) */
  ]
}
```
- **Integrity rule:** every `guidance` block MUST carry `tag:"opinion"` + `consult_note` + ≥1 `source`; every du'a a source. No `ruling`/`fatwa`/madhab tokens.

## 3. Progress tracking

```sql
hajj_progress ( user_id uuid, journey text, step_states jsonb, updated_at )  -- RLS auth.uid()
```
- `current` = first non-complete step (drives the pulsing node). Guest progress in localStorage; offer sign-in to sync.

## 4. Haramain prayer / Qibla (reuse Halal Core + T09)

```js
import * as Halal from '/assets/js/halal-core.js';
const t = await Halal.getTimings(MAKKAH.lat, MAKKAH.lng, today(), 4); // 4 = Umm al-Qura
const q = await Halal.getQibla(coords.lat, coords.lng);
// mono countdown to next prayer; never a guessed time (t.available checked)
```

## 5. Package pricing (T04)

```js
import { totalCost } from '/assets/js/pricing.js';
const pkg = await totalCost(packageItems, displayCcy); // provenance-tagged; "unavailable" if missing
```

## 6. Authenticity gate (the moat)

- `validate-hajj.mjs` (CI) blocks: any guidance lacking `tag:"opinion"` + consult_note + source; any du'a lacking a source; any fatwa/madhab token. No ritual content may be AI-generated or edited at runtime (DoD §12 / L3).

## 7. Consumption / entry points

- Reached via Halal Mode, Discover, footer Hub (D-011) — no desktop top-nav slot. Surrounding trip can come from T02; price from T04.

## 8. UI rendering (bind to TRAVELLYAI_DESIGN §11.3)

Night-sky hero (teal-900→teal-700 + gold star field + Kaaba/mosque SVG + gold gradient-italic headline); gold→teal timeline; `pulse-gold` for the current node (disabled under reduced-motion); step cards with serif + Arabic (gold italic), checklist, guidance tag + sources; mono countdown/prices. Devotional zone — contextual Arabic + ﷺ allowed.

## 9. Performance & resilience

- Static JSON loads fast; Haramain timings cached per day (Halal Core).
- Missing content/timings/price → honest empty states; never invented.

## 10. Security & integrity

- Supabase anon + RLS (progress). No secrets. T04 affiliate/inventory stays proxy-side.
- Authenticity gate enforced in CI; no fatwa/madhab; no AI ritual content.

## 11. Open technical questions

- Scholar source set (OQ-T15-1); canonical 14-step list (OQ-T15-2); v1.x order group vs Nusuk (OQ-T15-3); Nusuk/Rawdah + HSR data sources (v1.x, API-SPEC §8 pattern).

---

### Self-review
```bash
FILE="docs/tech-specs/T15-Hajj-Umrah-Tech-Spec-v1.0.md"
grep -qi "validate-hajj" "$FILE" && echo "ok: authenticity gate"
grep -qi "never.*AI\|curated" "$FILE" && echo "ok: no AI ritual content"
grep -qi "halal-core\|getTimings" "$FILE" && echo "ok: consumes Halal Core"
grep -niE "fatwa|madhab" "$FILE"   # only forbidding rule
```
