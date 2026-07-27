# TravellyAI — App Shell Specification
### TravellyAI.com · Header, Mobile Bottom Nav, Footer & Theme System · v1.0

**Document:** TravellyAI-App-Shell-Spec-v1.0.md
**Date:** June 16, 2026
**Owner:** Milan (solo founder · IslamicInfo.org network)
**Stage:** A — Foundations (second of two; implements `TravellyAI-IA-Navigation-Map-v1.0.md`)
**Source docs:** `TravellyAI-IA-Navigation-Map-v1.0.md` (route set + nav systems), `TRAVELLYAI_DESIGN.md` (§4 spacing/radii, §5 glass, §6 shadows, §7 buttons, §13 nav & shell, §16 accessibility), `CLAUDE-TravellyAI-v1.0.md` (§3 repo, §5 edit method, §6 house rules, §12 forbidden patterns), `index.html` (real header/footer markup + theme JS), `DECISIONS.md`.
**Purpose:** The build contract for the **persistent chrome** that wraps every page — the header, the mobile bottom nav + FAB, the footer, and the theme engine. It turns the IA map's nav systems into exact markup, tokens, states, and behavior so any page from T01 onward drops into a consistent shell. Where the spec departs from the mockup (net-new components, conflicts), it says so explicitly.

---

## 0. How to read this doc & its relationship to the IA map

The IA map answers *where can a user go and how is it organized*. This spec answers *what the chrome that carries them is made of and how it behaves*. The two are paired: any route or nav-label change in the IA map propagates here.

Provenance tags used below:
- **[mockup]** — extracted verbatim from `index.html`; reuse the class names, never rename (`CLAUDE §5.5`).
- **[design]** — specified in `TRAVELLYAI_DESIGN.md` but **not yet built in the mockup**; this spec defines the build.
- **[resolve]** — a conflict between locked docs; flagged in §11 for ratification.

---

## 1. What the shell is

Three persistent regions repeated on every one of the nine MVP pages (`IA map §2`):

```
┌─────────────────────────────────────────────┐
│  HEADER  (.nav-outer > .wrap > .nav)         │  ← desktop top nav, ≥900px
├─────────────────────────────────────────────┤
│                                              │
│  PAGE CONTENT  (per-page <main>)             │  ← the one job of this route
│                                              │
├─────────────────────────────────────────────┤
│  FOOTER  (.footer > .wrap)                   │  ← 4 columns + brand + bottom
└─────────────────────────────────────────────┘
   MOBILE BOTTOM NAV  (fixed, <900px only)        ← 5 slots + raised FAB
```

Because the stack is **vanilla single-file HTML** with no framework or include system (`CLAUDE §2`), the shell is a **copy-paste partial**: identical header/footer/bottom-nav markup pasted into each page's `<body>`, differing only by (a) which nav item carries `.active`/`aria-current`, and (b) the page's `<title>`. §10 defines the discipline that keeps the copies in sync.

The shell never owns page logic. It owns: brand, navigation, theme, and the one global contextual control ("Nearest masjid now" lives in the bottom-nav Map slot, `IA map §5/§7`).

---

## 2. Header — desktop top nav

### 2.1 Structure [mockup]

`index.html` lines 969–998. Reuse exactly:

```
.nav-outer            (full-bleed glass bar, Glass Heavy / light context)
  └ .wrap             (max-width 1280px, centered)
      └ nav.nav       (flex: logo · links · actions; padding 18px 36px)
          ├ .logo            → .logo-mark (icon tile) + .logo-text "Travelly<em>Ai</em>"
          ├ .nav-links       → 6 anchors (Plan · Discover · My Trips · Marketplace · Insights · Premium)
          └ .nav-actions     → .theme-toggle + .btn-ghost "Sign in" + .btn-primary "Start free"
```

### 2.2 Logo mark [mockup]

32px tile, `9px` radius, teal-gradient (`135deg, teal-700→teal-500`), white route-arrow icon (`M5 12h14M13 6l6 6-6 6`), `box-shadow: 0 2px 8px rgba(0,105,110,0.25)`, and a `::after` gold dot (8px, top-right, bordered by `--surface`). Wordmark is serif 19px with the gold-italic `Ai` (`§3.3` italic-emphasis rule). The logo always links to `index.html`. `aria-hidden="true"` on the decorative SVG; the link itself carries an accessible name ("TravellyAi — home").

### 2.3 Nav links — labels, order, targets [mockup labels + IA map targets]

Order is locked (`IA map §4.1`): **Plan · Discover · My Trips · Marketplace · Insights · Premium**. Styling [mockup]: 13px, `gap: 26px`, `--ink-500`, hover → `--ink-900`.

Canonical targets differ by context (the reconciliation from `IA map §4.1`): on `index.html` each label scrolls to its in-page section anchor; on every other page the same label loads the dedicated route.

| Label | Landing anchor | App route | Module | Phase |
|---|---|---|---|---|
| Plan | `#hero` | `planner.html` | T02 | 🟢 |
| Discover | `#featured` | `discover.html` | T16 | 🟢 |
| My Trips | `#workspace` | `workspace.html` | T03 | 🟢 |
| Marketplace | `#stories` | `marketplace.html` | T17 | 🟣 placeholder |
| Insights | `#insights` | `insights.html` | T06 | 🔵 placeholder |
| Premium | `#pricing` | `settings.html#plans` | T20.6 | 🟢 |

### 2.4 Active state [mockup]

```css
.nav-links a.active        { color: var(--accent-teal); font-weight: 500; }
.nav-links a.active::after { content:''; position:absolute; bottom:0; left:0; right:0;
                             height:1.5px; background: var(--gold-500); }
```

Exactly one link is `.active` per page; that link also gets `aria-current="page"` (colour is never the sole signal — `§9`). Per-page mapping is in §10.3.

### 2.5 Actions [mockup]

- **Theme toggle** — 34px pill, `--glass-pill` bg, `0.5px --hairline-teal` border, sun/moon icons swapped by `[data-theme]`. Behavior in §6.
- **"Sign in"** — `.btn .btn-ghost` → auth flow (T01.2).
- **"Start free"** — `.btn .btn-primary` with trailing arrow → `onboarding.html` (T01). Primary CTA of the shell.

### 2.6 Bar surface [mockup]

`.nav` uses Glass Heavy in light context: `background: rgba(255,255,255,0.85); backdrop-filter: blur(10px); border-bottom: 0.5px solid rgba(0,105,110,0.10)` (`§5`). Dark theme swaps to the `--glass-bg` token. The bar is sticky at the top; it must keep a solid `background` fallback where `backdrop-filter` is unsupported (`§16`).

---

## 3. Mobile bottom nav + FAB — **[design] NET-NEW**

> **Build note:** This component is specified in `TRAVELLYAI_DESIGN §13` and required by `IA map §5`, but **it does not exist in the current mockup** (`index.html` ships only the desktop nav and hides `.nav-links` below 900px with no replacement). This section therefore *defines the build* from the design system rather than extracting it. Treat the tokens below as the canonical source; the mockup will gain this component when the shell partial is built.

### 3.1 Behavior

- Appears **only below 900px**; hidden at ≥900px (mirror of the desktop nav's `@media` collapse, `§4.4`).
- `position: fixed; bottom: 0; left: 0; right: 0;` glass + blur surface (Glass Heavy token, `§5`).
- 5 slots, evenly distributed; the center slot is the **raised FAB**.

### 3.2 Slots [design + IA map §5]

| Slot | Label | Icon (Lucide-style, `stroke 2`) | Target | Module |
|---|---|---|---|---|
| 1 | Discover | compass | `discover.html` | T16 |
| 2 | Trips | bookmark / map-pin-list | `workspace.html` | T03 |
| 3 | **[FAB]** | plus / sparkle | `planner.html` | T02 |
| 4 | Map | map | `near-me.html` | T25 |
| 5 | Profile | user | `settings.html` | T20 |

### 3.3 States & FAB styling [design]

- **Active item:** icon + label in `--teal-700`, icon sits in a `--teal-50` rounded pill (`§13`). One active per page; `aria-current="page"`.
- **FAB:** 44px circle, tri-stop AI orb gradient (`teal-700→teal-500→gold-500`), `--shadow-glow`, raised `-20px` above the bar (`§9`, `§13`). It always opens the planner regardless of current page — the mobile equivalent of the desktop hero prompt.
- Touch targets ≥ 40px (`§16`); FAB icon 20px.
- Honors `prefers-reduced-motion` (no orb pulse/transform). **No shimmer** (`§12.5`, hard rule).

### 3.4 Page→active-slot mapping (mobile)

`discover.html`→Discover · `workspace.html`→Trips · `planner.html`→(FAB highlighted) · `near-me.html`→Map · `settings.html`/`trust-center.html`→Profile · `onboarding.html`/`compare.html`/`umrah.html`→(no active slot; reachable, but not a bottom-nav destination in v1.0).

---

## 4. Footer

### 4.1 Structure [mockup]

`index.html` lines 1985–2055. Reuse the `ft-` system exactly:

```
.footer > .wrap
  ├ .ft-brand   (logo + .ft-tagline; spans full width <900px)
  ├ .ft-col ×4  (Product · Travel · Company · Legal) → .ft-col-title + .ft-links > .ft-link
  └ .ft-bottom  (.ft-copy © · .ft-family strip · .ft-social X/IG/LinkedIn)
```

### 4.2 Link columns [mockup labels + IA map §8 targets]

| Column | Links → route |
|---|---|
| **Product** | Plan a trip → `planner.html` · Discover → `discover.html` · The workspace → `workspace.html` · Smart insights → `insights.html` (v1.x) · Premium → `settings.html#plans` |
| **Travel** | Hajj & Umrah `[Hub]` → `umrah.html` · Halal-friendly → `discover.html` · Budget trips → `discover.html` · City guides → `discover.html` · Insights → `insights.html` (v1.x) |
| **Company** | About · IslamicInfo family · Careers · Contact (static, phase as needed) |
| **Legal** | Privacy → `trust/privacy.html` · Terms · Pricing transparency → `trust/affiliates.html` · Trust & safety → `trust-center.html` |

The `[Hub]` pill on Hajj & Umrah uses `.pill-new` — the footer's single emphasis marker. Bottom strip: `© 2026 TravellyAi · All rights reserved.`, IslamicInfo family strip, and X / Instagram / LinkedIn icons (each `aria-label`'d).

### 4.3 Responsive [mockup]

Below 900px the brand column spans full width (`.ft-brand { grid-column: 1 / -1 }`) and columns reflow; the `ft-` background image header is preserved.

---

## 5. Shared tokens the shell consumes (reference)

These live in `TRAVELLYAI_DESIGN.md` and are **referenced, never re-declared per page** (`CLAUDE §3` single-source rule). The shell relies on:

- **Radii** (`§4.1`): `--r-pill` (toggle, buttons, badges), `--r-sm 8/9px` (logo mark).
- **Shadows** (`§6`): `--shadow-glow` (FAB/orb), the logo mark's inline teal shadow.
- **Glass** (`§5`): Glass Heavy for the nav bar and bottom nav; tokens `--glass-bg/-border/-hi` flip by `[data-theme]`.
- **Buttons** (`§7`): `.btn-primary` (Start free), `.btn-ghost` (Sign in); pill radius, Inter 500, `transition: all 0.2s ease`.
- **Type** (`§3`): serif wordmark, Inter nav text, gold-italic emphasis.
- **Colour** (`§2`): teal-700/500 spine, gold-500 accents; `--accent-teal` for active states; shadows are teal-ink, never grey (`§12.7`).

The shell adds **no new tokens**. If a build seems to need one, stop and log it in `DECISIONS.md` (`CLAUDE §2`).

---

## 6. Theme system

### 6.1 Behavior [mockup pattern, key under [resolve]]

First-paint script sets `[data-theme]` from storage, else from `prefers-color-scheme`, to avoid a flash; the toggle flips and persists. The mockup logic (lines 2055–2073):

```js
var root = document.documentElement;
var KEY  = 'islamicinfo-theme';   // ← see §6.2 — mockup currently ships 'travellyai-theme'
try {
  var saved = localStorage.getItem(KEY);
  if (saved === 'dark' || saved === 'light') root.setAttribute('data-theme', saved);
  else if (window.matchMedia && matchMedia('(prefers-color-scheme: dark)').matches)
    root.setAttribute('data-theme', 'dark');
} catch (e) {}
document.getElementById('themeToggle').addEventListener('click', function () {
  var next = root.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
  root.setAttribute('data-theme', next);
  try { localStorage.setItem(KEY, next); } catch (e) {}
});
```

The script must run **before first paint** (inline in `<head>` or as the first body script) so there is no theme flash. It is wrapped in `try/catch` so private-mode storage failures degrade gracefully to system preference.

### 6.2 The localStorage key — **[resolve], conflict flagged**

There is a direct conflict between the locked docs and the mockup:

- `CLAUDE §6.1` and `§12.13`, and `Master Module List §0`, all mandate the key **`islamicinfo-theme`** — "shared theme/session across the family… **do not rename**" — and list renaming it as a *forbidden pattern / build error*.
- The mockup (`index.html`) actually ships **`travellyai-theme`**.

**Resolution applied in this spec:** the governance docs win over the mockup (`CLAUDE §0`: "if any instruction elsewhere conflicts with this file, this file wins — except DECISIONS.md"; the mockup is read-only *reference*, not authoritative). The shell therefore uses **`islamicinfo-theme`**, and the mockup's `travellyai-theme` is treated as a deviation to correct when the shell partial is built. This preserves the stated intent — shared theme/sign-in across IslamicInfo / QuranlyAI / MosqueFinder. **Ratification required** (§11, item 1) before the correction lands, in case any family site already persists under `travellyai-theme`.

### 6.3 Theme coverage

Every shell element ships both `[data-theme="light"]` and `[data-theme="dark"]` treatments (the nav glass, footer, bottom nav, toggle icon swap). Light is the default/first surface (`§0`). The DoD requires both themes pass with zero console errors (`CLAUDE §11`).

---

## 7. Responsive behavior

Single breakpoint governs the nav swap (`§4.4`, `§13`):

| Width | Desktop top nav `.nav-links` | Mobile bottom nav + FAB | Footer columns |
|---|---|---|---|
| **≥ 900px** | visible | hidden | 4 across + brand |
| **< 900px** | hidden (`display:none`) | visible (fixed bottom) | reflow; brand full-width |

The logo, theme toggle, and `.nav-actions` stay in the header at all widths; only `.nav-links` collapse — their destinations move to the bottom nav. Page content gains bottom padding < 900px so the fixed bottom nav never overlaps the footer or last element.

---

## 8. Accessibility (shell-specific, binds to `§16` + DoD)

- Header is a real `<nav aria-label="Primary">`; bottom nav is `<nav aria-label="Mobile primary">`. Footer nav columns are grouped with labelled headings.
- **Active item** uses `aria-current="page"` *and* visible colour+underline (never colour alone).
- Icon-only controls — theme toggle, FAB, social links — carry `aria-label` [mockup already does for the toggle].
- Keyboard: logical tab order header → main → footer; visible focus rings on every interactive element; the FAB is focusable and operable by Enter/Space.
- Touch targets ≥ 40px on the bottom nav, FAB, and toggle.
- `prefers-reduced-motion: reduce` disables the toggle's hover transform, the FAB orb pulse, and any nav transitions.
- Glass surfaces carry a solid `background` fallback (no-`backdrop-filter` browsers).
- Contrast: white on teal-700+, `--ink-900/700` on light surfaces; avoid gold-500 text on white (use gold-700) — wordmark gold-italic is large display type, which is compliant.

---

## 9. Implementation notes (the single-file discipline)

1. **Shell is a paste-in partial.** Keep one canonical copy of the header + bottom-nav + footer markup (in `/prompts` or a snippet) and paste it into each page. Differences allowed per page: the `<title>`, which nav item has `.active`/`aria-current`, and which bottom-nav slot is active.
2. **Surgical edits only** (`CLAUDE §5`). To change the shell, patch the exact block with `str_replace`; never regenerate a page to "update the nav." A shell change touches every page — make it once in the partial, then apply the identical patch per page, re-viewing between edits.
3. **Never rename shipped classes** (`§12.13`): `.nav-outer`, `.wrap`, `.nav`, `.logo`, `.logo-mark`, `.logo-text`, `.nav-links`, `.nav-actions`, `.theme-toggle`, `.btn`, `.ft-*`. New bottom-nav classes (net-new) should follow the family-prefixed convention (`CLAUDE §4`): e.g. `.m-bottom`, `.m-bottom-item`, `.m-fab`.
4. **No flash:** the theme script runs before paint (§6.1).
5. **No new fonts, no 4th colour, no shimmer, no 1px borders** where `0.5px` hairlines are the rule (`§12`). Shell shadows are teal-ink.
6. Tokens referenced from the shared declaration, not re-declared (§5).

### 9.3 Per-page active-state table (the only per-page shell variation)

| Page | Desktop active link | Mobile active slot |
|---|---|---|
| `index.html` | Plan (on scroll, section-synced) | — |
| `onboarding.html` | Start free (CTA, not a link) | — |
| `planner.html` | Plan | FAB |
| `workspace.html` | My Trips | Trips |
| `discover.html` | Discover | Discover |
| `near-me.html` | — (no desktop slot v1.0) | Map |
| `compare.html` | — | — |
| `umrah.html` | — (footer/contextual entry) | — |
| `settings.html` | Premium (when on #plans) | Profile |
| `trust-center.html` | — | Profile |

---

## 10. Edge cases & states

- **Auth-gated routes.** "Sign in" / "Start free" are always present; pages that require auth (e.g. `workspace.html` trips, T03.8) handle the gate in-page, not in the shell. The shell shows the same links signed-in or out in v1.0 (an avatar/menu swap is a v1.x enhancement → §11).
- **Placeholder routes.** Marketplace (T17) and Insights (T06) keep their nav slots but resolve to a "coming 2027" placeholder page; `.active` still highlights correctly so shell logic needs no special-casing later. A shared placeholder template is owned by this shell work (`IA map §11.4`).
- **Offline / capsule (T14, vision).** Out of scope for the v1.0 shell; noted so the bottom nav's Map slot can later degrade to offline maps without restructuring.
- **No-JS:** links and footer still resolve; theme falls back to the light default and the system-preference media query in CSS; the toggle is inert without JS (acceptable — progressive enhancement).
- **`backdrop-filter` unsupported:** glass surfaces fall back to their solid `background` token (§8).

---

## 11. Open questions & decisions (mirror to DECISIONS.md)

1. **Theme key conflict — needs ratification (high priority).** Governance mandates `islamicinfo-theme`; the mockup ships `travellyai-theme` (§6.2). This spec resolves to `islamicinfo-theme` per the doc hierarchy, but Milan should confirm before correcting the mockup — and we should verify no family site already persists under `travellyai-theme`. → *Proposed DECISIONS entry.*
2. **Mobile bottom nav is net-new (§3).** It's design-mandated but unbuilt. Confirm the 5-slot set (Discover · Trips · FAB · Map · Profile) and that building it is in MVP scope (it must be, since 5 of 9 pages are mobile-primary). → *Confirm + log.*
3. **Signed-in header.** v1.0 shows identical links signed-in/out. Do we want an avatar/account menu (replacing "Sign in") in v1.0, or defer to v1.x? → *Open.*
4. **Sticky header behavior.** Confirm the header is sticky (stays on scroll) vs static; affects content offset and the landing's section-sync active states. → *Open.*
5. **Carried from IA map §11:** Umrah has no desktop nav slot, Near Me has no desktop entry beyond contextual links — both still pending Milan's sign-off and both shape the shell's nav set.

---

## 12. Definition of Done for the shell

The App Shell is "done" (and per-page builds may begin) when:

- [x] Header structure, logo, nav links (labels/order/targets), active state, and actions are specified against the real mockup markup (§2).
- [x] The net-new mobile bottom nav + FAB is fully specified from the design system, with slots, states, and page→active mapping (§3) — and flagged as net-new.
- [x] Footer columns, links, bottom strip, and responsive reflow are specified against the mockup (§4).
- [x] The theme engine (first-paint, persistence, both themes) is specified, and the key conflict is resolved-with-recommendation (§6).
- [x] The 900px responsive swap is defined for header/bottom-nav/footer (§7).
- [x] Shell accessibility ties to `§16` and the DoD (§8).
- [x] The single-file paste-in discipline and per-page active-state table are stated so copies stay in sync (§9).
- [ ] Milan ratifies §11 (theme key + bottom-nav scope at minimum), and resolutions are logged to `DECISIONS.md`.
- [ ] Build gate (`CLAUDE §11`): renders on `localhost:3000` with zero console errors, passes both themes, responsive at all breakpoints, 3 fonts + locked tokens only, no shimmer, `0.5px` hairlines, touch targets ≥ 40px, `prefers-reduced-motion` honored.

---

*End of document — TravellyAI-App-Shell-Spec-v1.0.md · Stage A foundation. With the IA map, this completes Stage A; per-module page specs (T01 onward) are built into this shell.*
