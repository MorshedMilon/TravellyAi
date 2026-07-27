# T15 · Hajj & Umrah Flagship — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T15 |
| Companion PRD | T15-Hajj-Umrah-Flagship-PRD-v1.0.md |
| Phase / Status | 1 / 🟢 v0 → 2 / 🔵 |
| Date | 2026-06-13 |
| Stack | Vanilla HTML/CSS/JS, static content JSON (`/data/hajj/*.json`), aladhan, Supabase (progress) |
| Locked sources | CLAUDE-TravellyAI-v1.0.md · API-SPEC.md · TRAVELLYAI_DESIGN.md · DEFINITION-OF-DONE.md · DECISIONS.md |

> **How** the flagship is built and served. The **what/why** is in the PRD. v0 is content-driven and static-first; no AI generates ritual content (CLAUDE §12).

---

## 1. Architecture overview
```
/data/hajj/steps.json     ──► loadSteps()  ──► step model[]  ──► renderTimeline() / renderStepCard()
/data/hajj/essentials.json──► checklists / "before you go"
/data/hajj/duas.json + /assets/audio/* ──► Talbiyah & du'a (text + optional audio)
aladhan (Umm al-Qura)     ──► Haramain prayer + Qibla widget (reuse T09)
Supabase (signed-in)      ──► per-pilgrim step progress   |  guest = localStorage
```
- All ritual/manasik content is **curated, sourced, scholar-reviewed JSON** — never model-generated.
- Reuses the **T09** prayer/Qibla widget and the design system's Hajj-hero/timeline components.

## 2. Ritual-step content model (`/data/hajj/steps.json`) — *canonical*
```jsonc
{
  "journey": "umrah|hajj",
  "hijri_year": 1446,
  "steps": [
    {
      "id": "ihram",
      "order": 2,
      "title_en": "Enter the state of Ihram",
      "title_ar": "الإحرام",
      "summary": "Plain-language what/where/when.",
      "checklist": ["Ghusl", "Ihram garments", "Intention (niyyah)", "Begin Talbiyah"],
      "guidance": {
        "text": "Scholarly explanation in calm, guiding tone.",
        "positions": [ { "view": "…", "attribution": "recognized scholarly position", "source": "https://…" } ],
        "tag": "opinion",                 // never 'ruling'/'fatwa'
        "consult_note": "Consult your local scholar for your situation."
      },
      "location": { "name": "Miqat", "lat": null, "lng": null },
      "duas": ["talbiyah"],               // keys into duas.json
      "state_default": "pending"          // pending|current|complete (runtime)
    }
    // … 14 steps total (PRD OQ-2 finalizes the canonical list)
  ]
}
```
**Integrity rule:** every `guidance` block MUST carry `tag:"opinion"`, a `consult_note`, and ≥1 `source`. A validator (`scripts/validate-hajj.mjs`) fails CI otherwise — this is the authenticity gate, mirroring the HCS integrity gate.

## 3. Du'a & audio model (`/data/hajj/duas.json`)
```jsonc
{ "talbiyah": {
    "ar": "<Arabic text>", "translit": "Labbayk Allāhumma labbayk…",
    "en": "Here I am, O Allah, here I am…",
    "audio": "/assets/audio/talbiyah.mp3", "source": "https://…"
} }
```
- Arabic in Amiri/serif, RTL; transliteration + translation in Inter/serif per design. Audio optional; text always available (fallback). Licensing confirmed before ship (PRD OQ-3).
- **Copyright/authenticity:** religious text is reproduced from properly attributed, licensed sources only; cite per entry.

## 4. Progress state
```jsonc
// Supabase table (signed-in) or localStorage (guest)
hajj_progress { user_id, journey, step_states: { "ihram":"complete", "tawaf":"current", … }, updated_at }
```
- Signed-in: a `hajj_progress` row (RLS own-row, API-SPEC §7). Guest: `localStorage` keyed `tai-hajj-progress`.
- `current` is the first non-complete step; drives the pulsing node.

## 5. Prayer / Qibla integration
- Reuse the **T09** widget; force **Umm al-Qura** method for Makkah/Madinah coordinates.
- Cache Haramain timings per day; show next prayer (mono countdown) + Qibla degrees.

## 6. Rendering (bind to TRAVELLYAI_DESIGN.md — Hajj surfaces)
- `renderHero()` — night-sky gradient, gold star field, Kaaba/mosque SVG, gold gradient-italic headline, countdown/plan/nights pills (gold pill `pulse` dot).
- `renderTimeline(steps, progress)` — gold→teal spine; node states `complete` (filled gold) / `current` (`@keyframes pulse-gold`, disabled under `prefers-reduced-motion`) / `pending`.
- `renderStepCard(step)` — serif title (+ Arabic), checklist, guidance with the "scholarly position · consult your scholar" tag and source links.
- `renderDua(key)` — Arabic (RTL) + translit + translation + optional audio player.
- No shimmer; both themes.

## 7. Performance & resilience
- Static JSON is small; load once, cache. Audio lazy-loaded on demand.
- aladhan failure → cached/known Makkah times; never block the timeline.
- Everything renders without network after first load except live prayer refresh (degrades to cached).

## 8. Security & integrity
- No secrets; static content + Supabase anon (RLS) for progress only.
- **Authenticity gate (the moat):** CI validator (§2) blocks any guidance lacking `tag:"opinion"` + `consult_note` + source, and any du'a lacking a source. No ritual content may be AI-generated or edited at runtime.
- No fatwa language anywhere (grep gate in self-review + DoD §12).

## 9. v1.x extensions (interfaces stubbed now)
- **Nusuk/Rawdah monitoring (T15.6):** poll/notify on slot release — needs a data source; proxy + alerts (API-SPEC §8 pattern).
- **Haramain HSR + transfers (T15.7):** schedule/data integration.
- **Group/family (T15.8):** shared journey, role-aware views, rooming, split-cost → ties to T17.
- **Accessibility routing (T15.9):** elderly-pace/wheelchair Haramain paths.
- **Extensions + heat protocols (T15.10):** Madinah/Taif add-ons; seasonal warnings.

## 10. Open technical questions
- Canonical 14-step list for Umrah vs Hajj (PRD OQ-2) → finalize steps.json.
- Source/scholar reference set (PRD OQ-1) → lock in DECISIONS.md.
- Audio licensing (PRD OQ-3); Hijri date source + moon-sighting policy (PRD OQ-4).

---

### Self-review
```bash
FILE="docs/tech-specs/T15-Hajj-Umrah-Flagship-Tech-Spec-v1.0.md"
grep -niE "shimmer|TODO|lorem|api[_-]?key" "$FILE"          # should be clean
grep -qi "tag:\"opinion\"\|opinion" "$FILE" && echo "ok: opinion-tag integrity gate present"
grep -qi "consult_note\|consult your" "$FILE" && echo "ok: scholar-routing present"
grep -qi "no fatwa\|fatwa" "$FILE" && echo "ok: fatwa rule referenced"
```
