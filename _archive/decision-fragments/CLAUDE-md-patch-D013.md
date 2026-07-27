# CLAUDE.md — patch for two-tier source of truth (apply with D-013)

Drop these blocks into your `CLAUDE.md`. They replace the old "follow `TRAVELLYAI_DESIGN.md` as the single source of truth" framing with the two-tier model.

---

## 1) Replace the design-lock line (§5.1 "KEPT") with:

> - **Design system — two-tier source of truth (D-013).** **Visual ground truth = the shipped `index.html`** (TravellyAI's own reference implementation). **`TRAVELLYAI_DESIGN.md` v1.2 governs tokens, rules, voice, and forbidden patterns**, with values **extracted from `index.html`** (not prose approximations). On conflict: **`index.html` wins on look; `TRAVELLYAI_DESIGN.md` wins on rules.** Locked look: **dark default; atmospheric background (`.bg-canvas`) on every page; `prefers-reduced-motion` guarded.** `islamicinfo-theme` key unchanged.

## 2) Add this short block near the top of the doc (right after the companion-docs list):

> **Source of truth, in order:**
> 1. **`index.html`** — what the product *looks like*. Match it visually. It is the reference implementation; every new page inherits its look.
> 2. **`TRAVELLYAI_DESIGN.md` v1.2** — the *rules*: tokens, type/spacing/glass values (extracted from `index.html`), voice, and the forbidden-pattern list.
> 3. **`DECISIONS.md`** — intentional overrides only.
> If `index.html` and the design doc ever disagree, the **page wins on appearance** and the **doc wins on rules** — and because the doc is extracted from the page, re-extract the doc rather than letting them drift.

## 3) Add to §11 (Session protocol) — the build-prompt template:

> **Per-page build prompt (use verbatim, swap the page name):**
> "Build `[page].html` to **visually match `index.html`** (TravellyAI's reference implementation). Follow `TRAVELLYAI_DESIGN.md` v1.2 for tokens, type, spacing, glass, voice, and forbidden patterns; **reuse its existing classes**, add no fourth font or new token. Paste the canonical shell partial (header + mobile bottom nav/FAB + footer + first-paint theme script), set `<title>`, mark the active nav item, and build only the page-specific `<main>`. Surgical `str_replace`; never regenerate. Pass the DoD gate in both themes with zero console errors."

---

## Other files to align (flagged)

- **`TRAVELLYAI_DESIGN.md`** → replaced by **v1.2** (value-extracted). Retire v1.0/v1.1 copies.
- **Any PRD/Tech Spec or App-Shell-Spec** that cites the design doc **by version** ("v1.0"/"v1.1") → bump the reference to **v1.2**. (Search the specs for `TRAVELLYAI_DESIGN` + a version number; most reference it without a number and need no change.)
- **`DEFINITION-OF-DONE.md`** → confirm it already says "match `index.html`; both themes; `prefers-reduced-motion`; zero console errors." Add the `index.html`-visual-match line if absent.
- **`DECISIONS.md`** → append **D-013** (separate file).
- No PRD/Tech Spec *content* needs rewriting for this change — they reference the design doc, so the two-tier model propagates automatically.
