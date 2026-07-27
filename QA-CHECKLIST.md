# QA-CHECKLIST.md
### TravellyAI.com — Per-Page Quality Gate v1.0

**Date:** June 16, 2026 · **Stage:** C4 — Build prep
**Source docs:** `DEFINITION-OF-DONE.md` · `CLAUDE-TravellyAI-v1.0.md §11/§12` · `TRAVELLYAI_DESIGN.md` · the per-page PRDs.
**Purpose:** The repeatable checklist every page passes before it's "done." Run on every page, every build session. Sundays are gate-review only.

---

## A. Universal 10-step gate (every page)

1. **Renders clean** — `npx serve . -p 3000`; page loads with **zero console errors/warnings**.
2. **Both themes** — toggle dark/light; tokens, contrast, and map/overlay colors hold in both; no flash on load (`islamicinfo-theme` pre-paint).
3. **Responsive** — mobile ≤480 / tablet 768 / desktop ≥1024; the 900px nav swap (top-nav → bottom-nav+FAB) works; 3-pane→tabs where applicable.
4. **Design tokens** — only the **3 fonts** (Cormorant Garamond / Inter / JetBrains Mono); teal `#00696e` + gold `#C5A059`; numerics in mono; **`0.5px` hairlines**; teal-ink shadows (never grey/black).
5. **No forbidden patterns** (`CLAUDE §12`) — **no shimmer/sheen**; no 4th font; no `1px` borders; **no fatwa language**; no invented halal facts/prices; no fabricated urgency; no API keys/secrets in client; no renamed shipped classes; mockup untouched.
6. **AI content badged** — every AI-generated element carries the AI badge + **confidence + provenance**; predictions show their data basis.
7. **Links resolve** — nav order matches the IA map; footer Legal → `/trust/*`; "upgrade" → `settings.html#plans`; no dead anchors; no lorem/dead buttons.
8. **Accessibility** (`DoD §8`) — keyboard reachable/operable; labelled controls; AA contrast; visible focus; `prefers-reduced-motion` honored; touch targets ≥ 40px.
9. **Performance** — **Lighthouse ≥ 90** on landing/planner/workspace (others comfortably high); no layout shift on load.
10. **Edit discipline** — changes made via `str_replace`, not full-page regeneration; locked structure (fonts/tokens/`[data-theme]`/`ft-`/nav order) intact.

## B. Per-page extra gates

- **onboarding (T01):** vector serializes to the exact T01 shape; guest→account merge; no location collected.
- **planner (T02):** key **proxy-only**; HCS **never synthesized**; loading/retry/error on every AI call; "Save as trip" hands off correctly.
- **workspace (T03):** `.ws-*` classes reused (not renamed); **OSM attribution always visible**; RLS own-row on `trips`; only touched day re-renders; map-fail fallback keeps timeline+budget usable.
- **compare (T05):** every affiliate link **labeled**; **"show all options" toggle** works; token API proxy-only; **no scraping**; sort uses true total; no faked live rates.
- **umrah (T15):** **authenticity validator green**; **no fatwa**; **no AI-generated ritual content**; Arabic RTL; du'a sourced; progress persists.
- **settings/trust (T20):** theme pre-paint (no flash); prices **not invented**; affiliate + AI + privacy pages match real behavior; one-shot geolocation, no coords in URLs.

## C. Data & integrity gates (where data is involved)

- HCS: `node scripts/validate-hcs.mjs data/cities/*.json` passes (no numeric score without sourced coverage ≥ 0.60).
- Umrah: `node scripts/validate-hajj.mjs data/hajj/*.json` passes (every guidance block opinion-tagged + consult_note + source).

## D. Per-page bash sweep

```bash
PAGE="$1"   # e.g. workspace.html
echo "== forbidden patterns =="; grep -niE "shimmer|sheen|fatwa|lorem|TODO|api[_-]?key|sk-ant" "$PAGE" || echo "clean"
echo "== fonts (expect only the 3) =="; grep -oE "family=[A-Za-z+]+" "$PAGE" | sort -u
echo "== theme key (must be islamicinfo-theme) =="; grep -oE "[a-z-]+-theme" "$PAGE" | sort -u
echo "== hairline 1px misuse =="; grep -niE "border[^;]*1px solid" "$PAGE" || echo "ok: no stray 1px borders"
echo "== OSM attribution (map pages) =="; grep -qi "OpenStreetMap" "$PAGE" && echo "ok: attribution present"
echo "== AI badge presence (AI pages) =="; grep -qiE "ai-badge|confidence|provenance" "$PAGE" && echo "ok: AI badge"
```

## E. Sign-off

A page is **done** only when A (all 10) + its B row + any C gate pass, in both themes, at all breakpoints, with the bash sweep clean. Log any accepted deviation in `DECISIONS.md`.
