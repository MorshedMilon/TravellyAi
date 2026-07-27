## D-012 · 2026-06-18 · LOCKED (design-system look overhaul — reversible per-theme default)

**Decision:** TravellyAI adopts the **QuranlyAI premium look** across all pages, captured in `TRAVELLYAI_DESIGN.md v1.1`. Three changes:
1. **Dark is the default theme.** Both dark and light remain first-class and ship as **sibling `[data-theme]` blocks, never merged**. First paint sets the theme before render. Persistence key stays **`islamicinfo-theme`** (unchanged; already matches the family — see D-002).
2. **Global atmospheric background system** on every page (`DESIGN §5.0`): fixed `.bg-canvas` (base surface → ambient teal/gold radial glow → theme texture: faint geometric tile in light, generated starfield in dark → optional hero orbs), with all content in a `z-index:1` shell.
3. **Full family token scale + dramatic type scale** (`DESIGN §2, §3`): teal 50–950 / gold 200–700, dark+light sibling blocks, `--elev-*` ladder, `--ease-*` tokens; fluid `clamp()` heroes at weight 500.

**Kept (TravellyAI identity, NOT imported from QuranlyAI):** product name/domain/voice, **JetBrains Mono** numerics (no Amiri/Arabic system), **terracotta + sage** travel accents, shipped CSS class names, the six-item nav (D-011), and the `islamicinfo-theme` key.

**Rationale:** v1.0 rendered light-first and flat, reading as "islamicinfo.org corporate" rather than the intended premium QuranlyAI feel. The dark-default + atmospheric canvas + dramatic type are the specific levers that create the QuranlyAI look; they are separable from QuranlyAI's brand (name, Bismillah, Arabic, Mushaf) and Qur'an-specific systems, which were deliberately NOT imported. Grounded in `QURANLYAI_DESIGN.md` and the family reference page `habits.html`.

**Reversibility:** The per-theme **default** (dark vs light) is a one-line call in the first-paint script + `<html data-theme>` and can be flipped without structural change. The background system and token scale are additive and theme-aware.

**Affects / follow-ups:**
- `TRAVELLYAI_DESIGN.md` → **v1.1** (this overhaul). Existing section numbers preserved (§5 = background+glass, §6 shadows, §7 buttons, §13 nav, §16 a11y) so `App-Shell` and `CLAUDE` cross-refs still resolve.
- `CLAUDE.md §5.1` design-lock line — add "dark default; atmospheric background on every page" to the locked design summary (and confirm the companion-doc reference points at `TRAVELLYAI_DESIGN.md v1.1`).
- **`index.html` (shipped, light-first) must be re-stamped (open build task):** flip the first-paint default to `dark`, add the `.bg-canvas` + `.shell` background layer, and confirm both themes pass the DoD. Surgical `str_replace` only — do not regenerate (`CLAUDE §5`).
- `App-Shell-Spec` — header/nav glass already aligns; note dark-default and the new background layer as shell-adjacent (the canvas lives outside the shell, behind it).
- DoD unchanged: both themes still required to pass with zero console errors; the canvas is `aria-hidden`, `pointer-events:none`, reduced-motion-safe.

**Supersedes:** the v1.0 "light-first on marketing surfaces" stance only. All other locked rules (3 fonts, teal/gold, 0.5px hairlines, no shimmer, no fatwa) stand.

---

*(Append after D-011. Update the closing footer reference to `D-013…`.)*
