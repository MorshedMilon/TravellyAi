# T05 · Compare Engine — PRD v1.0

| Field | Value |
|---|---|
| Module ID | T05 |
| Companion spec | `T05-Compare-Engine-Tech-Spec-v1.0.md` |
| Route | `compare.html` (`IA-Map §2`) |
| Pillar / Phase / Status | P1 (total-cost) / Phase 1 / 🟢 **v0** → 🔵 v1.x |
| Date | 2026-06-16 |
| Locked sources | `CLAUDE §6.1/§8` · `API-SPEC §6` (affiliate deep-links) / `§5` (currency) / `§9` (caching) · `TRAVELLYAI_DESIGN.md §10` · `DEFINITION-OF-DONE.md` · `Master Module List §T05` (T05.1–T05.7) · `T08 Tech-Spec §7/§8` (HCS overlay) · `T20 PRD` (affiliate doctrine page) · `DECISIONS (D-002)` · `index.html` (`#compare` markup) |

> **What/why** here; **how** in the companion Tech Spec. T05 is the **total-cost truth** surface: compare providers honestly, label every affiliate link, always offer non-affiliate options, and show the *real* total — not the advertised headline price.

**Provenance tags:** **[mockup]** = shipped in `index.html` (`#compare`); **[live]** = built from component families; **[resolve]** = §11.

---

## 1. Overview & Purpose

The **Compare Engine** lets a traveler weigh flights / hotels / activities side by side and click through to book. **v0 is affiliate-deep-link + static total-cost X-ray** — no live fare API yet (`Build-Plan §0`). It monetizes through **transparently labeled** Travelpayouts deep-links while keeping a permanent escape hatch to non-affiliate options, and it overlays the **T08 HCS badge** on hotel/restaurant cards so the halal-aware traveler compares on trust, not just price.

It is **🟢 v0**: cards, labeling, the show-all toggle, a static X-ray, sort-by-total, and the HCS overlay ship now; **live rate APIs (T05.5) and a live X-ray are v1.x**.

**Submodules** (`Master Module List §T05`): T05.1 Provider comparison cards · T05.2 Affiliate deep-links (labeled) · T05.3 "Show all options incl. non-affiliate" toggle · T05.4 Total-cost X-ray (static v0) · T05.5 Live fare/rate APIs (**v1.x**) · T05.6 Sort by true total cost · T05.7 HCS overlay (from T08).

---

## 2. Goals & Success Metrics

| # | Goal | Metric | Target |
|---|---|---|---|
| G1 | Honest monetization | every affiliate link **labeled**; non-affiliate options always reachable | 100% |
| G2 | True total, not headline | X-ray itemizes fees/taxes/extras into a total; sort uses total | 100% |
| G3 | Trust overlay | hotel/restaurant cards carry the **T08 HCS badge** (sourced, never faked) | 100% |
| G4 | Clean handoff | a compare CTA opens the correct `tp.media/r` deep-link with the right params | 100% |
| G5 | Works everywhere | cards + X-ray pass both themes, responsive | both pass |

---

## 3. User Stories & Personas

Personas carry over (Aisha, Marcus, the Khan family, Riya) + **the values-driven traveler**.

- *As Marcus,* I sort hotels by the **real total** including resort fees, not the teaser nightly rate.
- *As the values-driven traveler,* I see the HCS badge on each hotel and flip on "show all options" to confirm I'm not only seeing paid placements.
- *As Aisha,* I compare three hotels near the Haram by walking distance + HCS, then deep-link to book the one I trust.
- *As any traveler,* every "Book on …" link is clearly labeled as affiliate, and I can always reach a non-affiliate route.

---

## 4. Functional Requirements

Testable, numbered `FR-T05-NN`.

| FR | Requirement (observable outcome) | Sub |
|---|---|---|
| FR-T05-01 | `compare.html` renders **comparison cards** for flights / hotels / activities (provider, price, key facts, CTA) **[live]** from `#compare` patterns **[mockup]**. | T05.1 |
| FR-T05-02 | Every affiliate CTA is **visibly labeled** as an affiliate link (e.g. a small "affiliate" tag), never disguised. | T05.2 |
| FR-T05-03 | Affiliate CTAs build the **`tp.media/r?marker=…&p=…&u=…&sub_id=…`** deep-link with a **full** URL-encoded brand link (`API-SPEC §6`). | T05.2 |
| FR-T05-04 | A **permanent "show all options incl. non-affiliate" toggle** is present and functional (D-002, `CLAUDE §6.1`). | T05.3 |
| FR-T05-05 | The **total-cost X-ray** panel itemizes base + fees/taxes/extras into a **true total** (static v0 data). | T05.4 |
| FR-T05-06 | Results can **sort by true total cost**, not the advertised price (FR-T05-05 total drives the sort). | T05.6 |
| FR-T05-07 | Hotel/restaurant cards render the **T08 HCS badge + breakdown** via `hcs.js`; unverified venues show a neutral chip, **never a fabricated score**. | T05.7 |
| FR-T05-08 | All prices show a **currency** (from the T20 preference) and a **freshness note** (static-data caveat in v0). | T05.4 |
| FR-T05-09 | No **live fare API** calls in v1.0; live rates (T05.5) are clearly a v1.x capability, not faked as live. | T05.5 |
| FR-T05-10 | Urgency/scarcity badges, if shown, reflect **real signals** only (honest urgency, D-001) — no fabricated "2 left". | T05.1 |
| FR-T05-11 | A compare card may **link back to the workspace** hotel context (v1.x deeper); v0 at least deep-links out correctly. | T05.1 |
| FR-T05-12 | Affiliate `marker`/`sub_id` are **client-safe**; the partner-links **token** API (if used) is **proxy-only** (`API-SPEC §0/§6`). | T05.2 |
| FR-T05-13 | No **scraping** of OTA/airline sites — affiliate programs + (later) inventory APIs only (`CLAUDE §8`, `§12.12`). | all |
| FR-T05-14 | Cards/X-ray pass **both themes**, keep the `ft-` footer, 3 fonts, mono numerics, `0.5px` hairlines, **no shimmer**. | all |
| FR-T05-15 | Empty/zero-results and provider-unavailable states render gracefully (no dead UI). | T05.1 |

---

## 5. UX & UI Specification

Binds to `TRAVELLYAI_DESIGN.md §10`; reuse `#compare` patterns from the mockup, build the rest from card/badge families.

- **Compare cards:** provider logo/name, headline price (mono), key facts, **affiliate tag**, CTA button; HCS badge on stay/eat cards (`hcs.js`).
- **Controls:** category switch (flights/hotels/activities), **sort by total cost**, and the persistent **"show all options"** toggle.
- **Total-cost X-ray:** an expandable panel itemizing base + fees/taxes/extras → bold **true total** (mono); v0 uses static example data, labeled as such.
- **Trust surfaces:** affiliate tag on every paid link; HCS sourced from T08 (FR-T05-07); urgency only on real signals (FR-T05-10). Link to `trust/affiliates.html` ("how ranking works").
- **States:** loading skeleton; empty results; provider unavailable → graceful card. Both themes, no shimmer, `prefers-reduced-motion`, touch targets ≥ 40px.

---

## 6. Data Model & API Integration

### 6.1 Affiliate deep-links (`API-SPEC §6`)
- Redirect pattern `https://tp.media/r?marker={MARKER}&p={PROGRAM_ID}&u={URL_ENCODED_BRAND_DEEP_LINK}&sub_id={SUBID}` (Travelpayouts → Booking/Skyscanner/Kiwi/GetYourGuide/Rentalcars). Use **full** brand deep links, URL-encoded. `marker`/`sub_id` are client-safe; the bulk partner-links **token** API is **proxy-only**.

### 6.2 Compare data (v0)
- v0 cards + X-ray render from **static/example datasets** (curated), clearly caveated; **no live rates**. Live fare/rate APIs (Amadeus/Duffel/Kiwi/Travelpayouts) are the **v1.x** upgrade (T05.5) with a defined adapter seam.

### 6.3 HCS & currency
- HCS via `getVenueHCS()` from `hcs.js` (T08 §7) — never synthesized. Currency from the T20 preference; conversion display via exchangerate (T13) where shown.

---

## 7. AI Behavior & Prompts

T05 v0 has **no generative AI** — it ranks and links curated/affiliate data. (A future "explain the cheapest honest option" assist is v1.x.) Any HCS shown is sourced from T08, not modeled. Urgency copy is allowed but must be real-signal-backed (D-001).

---

## 8. Edge Cases & Error States

| Case | Behavior |
|---|---|
| No results for query | Friendly empty state + suggestion to adjust filters. |
| Provider/link unavailable | Card shows "unavailable", other providers still compare. |
| Deep-link malformed | Fall back to the plain brand URL; never a broken redirect. |
| HCS venue not in dataset | Neutral chip, no number (FR-T05-07). |
| Currency unset | Locale default; never block. |
| "Show all options" off by user | Still re-toggleable; affiliate-only is never a locked state (D-002). |

---

## 9. Dependencies & Cross-Module Links

**Upstream:** **T08** (`hcs.js` badge); T20 (currency pref + affiliate-doctrine page); `API-SPEC §6/§5`; design card/badge families. **Downstream / linked:** workspace (T03) hotels may link into compare (v1.x); the **affiliate doctrine** is documented on `trust/affiliates.html` (T20.3); live rates (T05.5) plug in at v1.x. **Route & nav:** `compare.html`, public.

---

## 10. Definition of Done & Acceptance Criteria

Inherits `DEFINITION-OF-DONE.md`. T05 v0 is done when all FRs pass and:

- [ ] **L1 universal:** localhost:3000 zero console errors; both themes; responsive; `str_replace` edits; links resolve; no lorem/dead buttons.
- [ ] **House rules:** affiliate links **labeled**; **"show all options" toggle present & working**; urgency only on real signals; HCS sourced from T08, never faked; **no scraping**.
- [ ] **Data:** `tp.media/r` links built correctly; `marker`/`sub_id` client-safe, token API proxy-only; currency + freshness shown.
- [ ] **Design:** card/badge families reused; 3 fonts; mono numerics; teal/gold; `0.5px` hairlines; **no shimmer**.
- [ ] **Accessibility:** keyboard on controls/cards; labelled toggles; AA contrast; reduced-motion; targets ≥ 40px.
- [ ] **Performance:** Lighthouse ≥ 90 (static cards).
- [ ] Cross-module: HCS badge matches dataset; affiliate page documents the model; sort uses the true total.

---

## 11. Open Questions & Decisions Log (mirror to DECISIONS.md)

- **OQ-T05-1 — v0 dataset source [resolve].** Where do v0 compare cards/X-ray values come from (curated examples vs a small static seed)? Must be **labeled non-live** and **never scraped** (`CLAUDE §12.12`). → confirm source.
- **OQ-T05-2 — Travelpayouts marker/program IDs.** Need the real `marker` + per-program `p` IDs to build live deep-links. → provide at build (kept out of the repo as config).
- **OQ-T05-3 — Live rate provider for v1.x (T05.5).** Amadeus / Duffel / Kiwi / Travelpayouts — pick the first adapter. → revisit trigger.
- **OQ-T05-4 — X-ray fee model.** Which fees/taxes/extras the static X-ray itemizes (resort fee, baggage, cleaning, taxes) — confirm the canonical list.
- **OQ-T05-5 — Urgency signals in v0.** With no live data, which "real signals" (if any) justify urgency badges in v0? Recommend **none in v0** (no live availability) to stay honest. → confirm.

---

### Self-review
```bash
FILE="docs/prd/T05-Compare-Engine-PRD-v1.0.md"
echo "== 11 sections =="; for s in "Overview" "Goals" "User Stories" "Functional Requirements" "UX" "Data Model" "AI Behavior" "Edge Cases" "Dependencies" "Definition of Done" "Open Questions"; do grep -qi "$s" "$FILE" && echo "ok: $s" || echo "MISSING: $s"; done
echo "== FR count =="; grep -oE "FR-T05-[0-9]+" "$FILE" | sort -u | wc -l
echo "== doctrine =="; grep -qi "show all options" "$FILE" && echo "ok: D-002 toggle"; grep -qi "tp.media" "$FILE" && echo "ok: deep-link pattern"; grep -qiE "never synthes|never a fabricated|never faked" "$FILE" && echo "ok: HCS honesty"; grep -qi "no scraping\|not.*scrap\|never scrap" "$FILE" && echo "ok: no-scrape"
echo "== forbidden (should be empty) =="; grep -niE "shimmer|fatwa| TODO|lorem" "$FILE"
```
