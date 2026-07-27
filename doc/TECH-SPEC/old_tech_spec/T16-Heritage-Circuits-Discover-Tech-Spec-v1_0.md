# T16 · Heritage Circuits & Discover — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T16 |
| Companion PRD | `T16-Heritage-Circuits-Discover-PRD-v1.0.md` |
| Phase / Status | Module 🟣 Phase 3 · **Discover v0 in v1.0 MVP** |
| Date | 2026-06-16 |
| Stack | Vanilla JS (`discover.html`), curated content JSON, shared `hcs.js` (T08), planner handoff to T02 |
| Locked sources | `CLAUDE §6.1/§8/§10/§12.9` · `API-SPEC §2` (planner) · `TRAVELLYAI_DESIGN.md §10` · `DEFINITION-OF-DONE.md` · `T02 Tech-Spec` (brief intake) · `T08 Tech-Spec §7` · `DECISIONS (D-001, proposed D-009)` |

> Covers **how** Discover v0 renders cards, attaches HCS, and hands a brief to the planner. **What/why** in the PRD. v0 is curated/static-first; circuits/audio/feed are Vision-phase seams.

**Provenance tags:** **[mockup]** = `#featured`/`.trip-*` in `index.html`; **[live]** = built from families.

---

## 1. Architecture overview
```
curated discover content (sourced, labeled non-live) ─► renderCards()
                                                          │  .trips-grid / .trip-card family (reuse, never rename)
                                  getVenueHCS() ◄──────────┤  hcs.js (T08) — halal tag/HCS, NEVER synthesize
                                                          ▼
   favorite ─► toggleFav(id) ─► profile (signed in) | localStorage (guest)
   "Plan this" (.trip-cta) ─► buildBrief(card) ─► planner.html?seed=<brief>  (brief only, no PII/coords)
                                                          │
                                  T02 assembleBrief() + T01 vector → /proxy/plan (generation happens in T02)
```
- **No generation in Discover** — it presents curated cards and hands T02 a brief. HCS imported, not reimplemented. Circuits/audio/feed = Vision seams (§8).

## 2. Card render (T16.1)
- `renderCards(entries, { category })` draws the grid with the shipped family: `.trip-card` → `.trip-image`(+`.trip-image-title`), `.trip-tag-row` (halal-friendly + `.gold`), `.trip-byline`, `.trip-price` (mono estimate/range), `.trip-foot` (rating + `.trip-cta` + `.trip-fav`).
- Prices render as **ranges labeled estimate** — never a live fare. Freshness note where time-sensitive.

## 3. HCS tag attach (T08)
```js
import { getVenueHCS } from '/assets/js/hcs.js';
const hcs = getVenueHCS(cityData, { venue_id });   // halal-friendly tag / chip
// unverified → neutral chip, never a number (FR-T16-04)
```

## 4. Planner handoff (T16.6 → T02)
```js
function buildBrief(card) {
  // deterministic card → planning brief; destination + tags/seasonal context, no PII
  return `${card.destination} trip — ${card.tags.join(', ')}`.trim();
}
function planThis(card) {
  const seed = encodeURIComponent(buildBrief(card));
  location.href = `planner.html?seed=${seed}`;       // brief only in URL; no coords/PII (CLAUDE §8)
}
```
- T02 reads `?seed=` exactly like the hero prefill, attaches the T01 vector, and runs the normal pipeline. Discover never calls the proxy itself.

## 5. Favorites & content shape
```jsonc
// curated entry (v0) — shape anticipates the T24 feed (T16.7) without building it
{ "id":"", "destination":"", "country":"", "blurb":"", "tags":[""],
  "price_estimate": { "min":0, "max":0, "currency":"" }, "rating":null, "image_key":"", "source":"" }
```
- `toggleFav(id)` → profile array (signed in) / `localStorage` (guest), merged on sign-in. Content is **sourced, non-fabricated** (`CLAUDE §12.9`).

## 6. Errors & edge cases
| Case | Handling |
|---|---|
| Empty/category no-results | Empty state + browse hint. |
| Image fails | Tile fallback; card usable. |
| HCS missing | Neutral chip. |
| Thin card → planner | Brief opens planner; planner asks for specifics. |
| Circuit/audio teaser (v0) | "Coming soon"; no fabricated content. |

## 7. Performance & resilience
- Static cards; render O(entries); no network in v0 except optional HCS/image. Lighthouse ≥ 90. Lazy-load images.

## 8. Vision seams (stubbed, not built)
- **T16.2/T16.3 circuits:** `loadCircuit(id)` over sourced, scholar-gated content (same doctrine as T15 for any ritual/scholarly sites). · **T16.4 audio:** narrated context (AR-ready → T19). · **T16.5 seasonal:** Ramadan/Eid intelligence per destination. · **T16.7 feed:** Discover content feeds T24's personalized scroll.

## 9. Security & integrity
- No secrets; curated static data. **No PII/coords in the handoff URL** (brief only). Urgency only on real signals (none fabricated, D-001). Card facts/prices sourced/labeled — never invented.

## 10. Open technical questions
- Scope split → D-009 (OQ-T16-1) · v0 content source (OQ-T16-2) · filtered views (OQ-T16-3) · price display = estimates (OQ-T16-4) · circuits content gate (OQ-T16-5).

---

### Self-review
```bash
FILE="docs/tech-specs/T16-Heritage-Circuits-Discover-Tech-Spec-v1.0.md"
echo "== mechanisms =="; for k in "renderCards" "getVenueHCS" "buildBrief" "planThis" "toggleFav"; do grep -qi "$k" "$FILE" && echo "ok: $k" || echo "MISSING: $k"; done
echo "== doctrine =="; grep -qi "trip-card" "$FILE" && echo "ok: reuse family"; grep -qiE "never synthesize|never invent|sourced" "$FILE" && echo "ok: no-fabrication"; grep -qiE "no PII|brief only" "$FILE" && echo "ok: handoff privacy"; grep -qi "generation happens in T02\|no generation in Discover" "$FILE" && echo "ok: generation in T02"
echo "== forbidden (should be empty) =="; grep -niE "shimmer|fatwa| TODO|lorem" "$FILE"
```
