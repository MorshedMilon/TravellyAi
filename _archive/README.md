# _archive — superseded & transient files (nothing deleted)

This folder holds files moved out of the active project during the 2026-06-20 cleanup.
**Nothing here was deleted** — every file can be restored by moving it back. None of these
are referenced by the live `index.html` or required to build/deploy the site.

## prototypes/
| File | Why archived |
|---|---|
| `Images.zip` | Stale backup bundle — contains an **old 147 KB `index.html`** plus duplicate copies of the four landing photos. The live `index.html` (root, ~832 KB) supersedes it; the photos now live in `/assets/img/`. |
| `index-v2.html` | Earlier prototype landing page, superseded by the current root `index.html`. |
| `insights.html` | Draft of the future **T06 Insights** page (`insights.html`, v1.x). Per `doc/PRD/T06-Insights-Prediction-PRD-v1_0.md` this draft mixes in compare/deals content and will be trimmed to trends/prediction only at build time. **Kept as the T06 build reference.** |

> `index-v2.html` and `insights.html` cross-link to each other; they are kept in the same
> folder so those relative links still resolve.

## strategy/
| File | Why archived |
|---|---|
| `TravellyAI-2030-Gap-Analysis-v1.0.md` | Early (2026-06-12) strategy/vision doc. Historical context; not part of the active spec set. |
| `TravellyAI-Build-Plan-One-Month-v1.0.md` | Early one-month build plan (2026-06-12). Superseded by `TravellyAI-Spec-Backlog-and-Todo-v1_0.md` for active sequencing. |

## decision-fragments/
"Apply-me" fragments that were staged at the repo root. **MERGED into the canonical logs on
2026-06-20** and kept here only as historical source. A D-number collision was found and
resolved by preserving the existing spec-corpus citations (D-010 = enum contract,
D-012 = Discover scope) and logging the staged design/repositioning decisions at the next
free numbers. See the "Numbering reconciliation" note at the bottom of `DECISIONS.md`.

| File | Merged into | Logged as |
|---|---|---|
| `DECISIONS-append-D009-D011.md` | `DECISIONS.md` | D-009, D-010, D-011 (verbatim) |
| `DECISIONS-append-D012.md` (design overhaul) | `DECISIONS.md` | **D-015** (was drafted "D-012") |
| `DECISIONS-append-D013.md` (two-tier SoT) | `DECISIONS.md` | **D-016** (was drafted "D-013") |
| `TravellyAI-D-010.md` (repositioning) | `DECISIONS.md` | **D-014** (was drafted "D-010") |
| `CLAUDE-md-patch-D013.md` (two-tier) | `.claude/CLAUDE.md` | applied as D-016 (3 surgical edits) |

## Moved elsewhere (not archived)
- `travellyai_design_v2.html` → **`/mockups/`** — still cited by `TRAVELLYAI_DESIGN.md`,
  `SKILL.md`, and `mockups/wireframes/wf.css` as the read-only design-extraction reference,
  so it lives with the other read-only mockups rather than here.
- `tokyo.jpg`, `bali.jpg`, `lisbon.jpg`, `kaaba.jpg` → **`/assets/img/`**.
