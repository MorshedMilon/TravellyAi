## D-013 · 2026-06-18 · LOCKED (two-tier source of truth + value-extracted design doc)

**Decision:** TravellyAI's design governance moves to a **two-tier source of truth**:
1. **Visual ground truth = the shipped `index.html`** (TravellyAI's own reference implementation).
2. **`TRAVELLYAI_DESIGN.md` v1.2** governs **tokens, rules, voice, and forbidden patterns**, and its values are **extracted from the reference** (not prose approximations).

On conflict: **`index.html` wins on look; `TRAVELLYAI_DESIGN.md` wins on rules.** Because the doc is extracted from the page, they should not diverge — if they do, re-extract the doc.

**Problem this fixes:** Builds driven only by a prose design doc filled the doc's unavoidable gaps (spacing rhythm, layering, gestalt) with generic priors, producing the "islamicinfo.org corporate" drift. A complete reference implementation leaves no gaps. The fix is structural, not "use a different file."

**What was done:**
- `TRAVELLYAI_DESIGN.md` → **v1.2**: every token, glass, type, spacing, and background value replaced with the **real values extracted from the verified reference** (`quranlyai_v5_final.html`, the source that produced the correct TravellyAI `index.html` result). Includes a `prefers-reduced-motion` guard the reference HTML had **omitted** — TravellyAI requires it.
- `CLAUDE.md` → patched to the two-tier model, a "source of truth, in order" block, and a reusable **per-page build-prompt template** ("build `[page].html` to visually match `index.html`; follow the design doc for rules").
- Reusable build prompt makes future pages **product-independent**: they match TravellyAI's own `index.html`, not QuranlyAI's files. No standing external dependency on QuranlyAI.

**Kept (TravellyAI identity, NOT imported from QuranlyAI):** name/domain/voice, **JetBrains Mono** numerics (QuranlyAI's `--font-arabic`/Amiri intentionally dropped from core; Arabic for Umrah dua surfaces is a separate deferred decision), **terracotta + sage** travel accents, the `islamicinfo-theme` key, "Halal Trust Score" vocabulary (per v1.3 module list), and shipped class names.

**Supersedes:** the v1.0/v1.1 "design doc is the sole source of truth" framing and the prose-approximated token values. Retire v1.0/v1.1 copies of `TRAVELLYAI_DESIGN.md`. D-012's substance (dark default, atmospheric background, dramatic type) stands and is now captured with exact values.

**Affects / follow-ups:**
- Specs/App-Shell that cite the design doc **by version number** → bump to **v1.2** (search-and-replace; most reference it without a number and need no change).
- `DEFINITION-OF-DONE.md` → ensure it includes "visually matches `index.html`" alongside the existing both-themes / reduced-motion / zero-console-error gates.
- No PRD/Tech Spec **content** rewrite required — they reference the design doc, so the change propagates.

---

*(Append after D-012. Update the closing footer reference to `D-014…`.)*
