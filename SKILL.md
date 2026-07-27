---
name: travellyai-brand
description: >
  Use this skill whenever you create, edit, or review any TravellyAI.com page,
  component, mockup, or marketing surface. TravellyAI is the global AI travel
  copilot in the IslamicInfo.org family. The skill enforces the locked design
  system (teal + gold, three fonts, glassmorphism tiers, no shimmer), the Islamic
  values layer (halal/trust/ethics + Hajj/Umrah), and the product voice
  (confident, clear, warm, trustworthy). Trigger on any mention of TravellyAI,
  travellyai_design_v2.html, trip planner UI, Hajj/Umrah travel surfaces, or
  TRAVELLYAI_DESIGN.md.
version: 1.0
---

# TravellyAI Brand Skill

Single enforcement layer for building TravellyAI.com. The full spec lives in
**`TRAVELLYAI_DESIGN.md`** — read it first when details are missing. This file is
the fast, do-not-violate checklist.

## Brand in one paragraph

TravellyAI is a premium, modern, confident, useful AI travel copilot under
IslamicInfo.org. It plans trips from a plain-language prompt. It is Muslim-friendly
and ethics-driven, but accessible to everyone — Islamic values appear as **trust,
transparency, halal awareness, and a dedicated Hajj/Umrah hub**, not as heavy
religious wording. The AI partner is **Claude**. It shares the teal + gold core with
IslamicInfo, QuranlyAI, and MosqueFinder.

---

## STEP 0 — Before any edit (required)

1. Read `TRAVELLYAI_DESIGN.md` for the relevant section.
2. If editing an existing file, **patch with `str_replace`** — never regenerate a whole page.
3. Confirm the tokens you're about to use match §1–§3 below. If a value isn't in the system, stop and ask.

---

## 1. LOCKED TOKENS — never substitute

```css
/* Teal — primary (shared family spine) */
--teal-900:#0F2A2C; --teal-800:#003F44; --teal-700:#00696E; /* PRIMARY */
--teal-500:#2CA4AB; --teal-300:#6AD7DE; --teal-50:#EAF5F5;
/* Gold — accent / premium / emphasis */
--gold-700:#9A7C3F; --gold-500:#C5A059; /* ACCENT */
--gold-300:#E2C896; --gold-50:#FBF6EA;
/* Travel accents — one category each, never primary */
--terracotta:#C77F4E;  /* food + adventure */
--sage:#7DA08A;        /* nature + wellness */
/* Ink ramp */
--ink-900:#0F2A2C; --ink-700:#243738; --ink-500:#3D494A;
--ink-400:#6D797A; --ink-300:#9DA8A9; --ink-200:#D4DCDC; --ink-100:#EEF2F2;
/* Surfaces */
--bg:#F4F7F7; --bg-card:#FAFBFB; --white:#FFFFFF;
--map-bg:#E8EEEE; --map-water:#D4E0E2; --map-park:#DCE5DD;
/* Radii */
--r-sm:8px; --r-md:12px; --r-lg:18px; --r-xl:24px; --r-pill:999px;
/* Shadows (deep teal-ink, never grey/black) */
--shadow-sm:0 1px 2px rgba(0,42,44,.04),0 1px 3px rgba(0,42,44,.04);
--shadow-md:0 4px 16px rgba(0,42,44,.06),0 1px 3px rgba(0,42,44,.04);
--shadow-lg:0 12px 40px rgba(0,42,44,.08),0 4px 12px rgba(0,42,44,.05);
--shadow-glow:0 8px 32px rgba(0,105,110,.18);
```

## 2. FONTS — three only

```css
--font-serif:'Cormorant Garamond',Georgia,serif;  /* headings, names, display */
--font-sans:'Inter',-apple-system,sans-serif;      /* all UI + body */
--font-mono:'JetBrains Mono',monospace;            /* prices, times, durations, coords, confidence */
```
- Emphasis word in serif headings = **gold + italic** (`color:var(--gold-500);font-style:italic;font-weight:500`).
- Wordmark: `Travelly<em>Ai</em>` (the "Ai" gold italic).
- **Every numeric (price/time/duration/cost/coord/confidence) is mono.** No exceptions.

## 3. SIGNATURE GRADIENTS

```css
/* primary button / brand mark */ linear-gradient(135deg,var(--teal-700),var(--teal-500))
/* gold / premium button */       linear-gradient(135deg,var(--gold-500),var(--gold-700))
/* AI orb / avatar (tri-stop) */   linear-gradient(135deg,var(--teal-700),var(--teal-500),var(--gold-500))
/* hero gradient text (italic) */  linear-gradient(90deg,var(--teal-700),var(--teal-500) 50%,var(--gold-500))
/* timeline spine */               linear-gradient(180deg,var(--teal-500),var(--gold-500))
```

## 4. GLASSMORPHISM — intensity by zone, not preference

| Zone | Class | Blur / Saturate |
|---|---|---|
| Status, AI controls, dashboards, map controls, nav | `.glass` | `blur(24px) saturate(1.5)` |
| Hero overlays, AI chat preview, main panels | `.glass-deep` | `blur(36–40px) saturate(1.7)` |
| Itinerary/reading surfaces | `.glass-light` | `blur(12px) saturate(1.2)` |
| Live booking/companion overlays | custom | `blur(40px) saturate(1.8)` |

- Always give glass a solid `background` fallback.
- Glass hover = lift + shadow + border warm-up **only**.

---

## 5. HARD BANS (treat as build errors)

1. ✗ **Any shimmer / sheen sweep** — no `::after` animated gradient across cards. Banned everywhere.
2. ✗ New fonts, or replacing family teal `#00696E` / gold `#C5A059`.
3. ✗ Terracotta or sage as a primary surface or body text.
4. ✗ `1px` borders where the house style is `0.5px` hairlines.
5. ✗ Grey / black box-shadows — shadows are deep teal-ink `rgba(0,42,44,…)` or teal glow.
6. ✗ Forcing Bismillah / religious copy on general (non-Hajj) pages.
7. ✗ Fatwa-style or ruling language; guilt / fear / urgency framing.
8. ✗ Full-page regeneration when a `str_replace` patch will do.
9. ✗ Photographic stock imagery for destinations — use CSS gradient + inline-SVG silhouettes (see §7).
10. ✗ Removing the AI signal — AI orbs stay tri-stop teal→gold with teal glow.

---

## 6. ISLAMIC VALUES LAYER — features, not sermons

- Halal awareness = **filters and badges** ("halal-checked by locals," halal-friendly, alcohol-free, prayer space). Food markers use terracotta.
- Trust = **verified hotels / reviewers**, visible AI **confidence badges** (mono, teal-50), transparent honest pricing, clear "why suggested." Gold badge = featured/premium; teal pill = verified.
- **Bismillah / Arabic terms are contextual and optional — mainly on Hajj/Umrah.** Render Arabic/transliteration in gold italic serif; the Prophet's name takes ﷺ; reference holy sites respectfully.

### Hajj & Umrah hub (the one devotional-friendly zone)
- Night-sky hero: `teal-900→teal-800→teal-700`, gold star field, Kaaba+mosque SVG silhouette, gold gradient-italic headline.
- Countdown / plan pills (gold pill gets a `pulse` dot), Haramain stats strip (mono), 14-step ritual timeline with `complete` (filled gold) + `current` (`@keyframes pulse-gold`) states, "things to know" + budget stays/food near the Haram.
- Tone here: calm and guiding ("planned with care"), still never preachy.

---

## 7. COMPONENT QUICK SPECS

- **Buttons:** pill, Inter 500, `transition:all .2s`. `btn-primary` (teal gradient + `0 2px 8px rgba(0,105,110,.25)`), `btn-gold` (premium only), `btn-outline`, `btn-ghost`. Forward actions carry a 13px trailing arrow.
- **Trip card:** white, `--r-lg`, hairline; gradient+SVG-silhouette image header with bottom scrim `linear-gradient(180deg,transparent 50%,rgba(15,42,44,.55))`; tag row, serif title overlay, byline, price (serif/teal) + pill CTA. Hover `translateY(-2px)`+`shadow-md`.
- **Insight card:** white, radial-glow corner `::before` (teal/gold/terra), icon tile + uppercase label + mono confidence + serif title + actions.
- **Itinerary timeline:** spine `teal-500→gold-500`; node = white circle/2px teal border/halo; `.food`→terracotta, `.hotel`→gold. Stop card: mono time + tag + serif name + meta + mono cost.
- **Map:** flat `--map-bg`, teardrop pins (`border-radius:50% 50% 50% 0;rotate(-45deg)`, white ring, numbered serif), recolor by type; white control stack + day pill.
- **Budget bar:** segmented flights(teal-700)/hotels(teal-500)/food(terracotta)/activities(gold-500) + 2-col legend with mono values.
- **AI surfaces:** orb/avatar = tri-stop gradient rounded-square + `shadow-glow` + gold online dot; search prompt = glass bar, orb, serif-italic placeholder, blinking teal cursor, `btn-primary`; quick-prompt chips = emoji + label.

## 8. NAV / SHELL

- Desktop: `Plan · Discover · My Trips · Marketplace · Insights · Premium`. Active = teal-700 + gold underline. Ghost "Sign in" + primary "Start free". Collapses < 900px.
- Mobile bottom nav (glass): `Discover · Trips · [FAB] · Map · Profile`. Active = teal-700 + teal-50 icon pill. Center FAB = raised tri-stop AI orb.

## 9. ICONS

Lucide-style line icons (`stroke:currentColor;stroke-width:2;fill:none;viewBox 0 0 24 24`). Icon tiles 28–36px tinted (`teal-50` default, `gold-50`, `rgba(199,127,78,.10)`). Color by category: teal default, gold premium, terracotta food/adventure, sage nature. Filled glyphs only for tiny status icons.

## 10. ANIMATION

Allowed: hover lift + shadow/border warm-up, `0.2s` button transitions, search-prompt cursor blink, status "online" pulse, Hajj `pulse-gold`. Everything else (especially shimmer) is banned. Honor `prefers-reduced-motion`.

---

## 11. PRODUCT VOICE

**Confident · clear · warm · trustworthy.** Action-first, plain language, concrete honest numbers (30 sec, 40% lower, 200+ cities). Not soft, not devotional, not salesy, no urgency.

- CTAs are verb-first: "Plan trip," "Start free," "See all →".
- Headlines: serif, aspirational, one gold-italic emphasis.
- Trust copy states the fact and stops: "Verified hotels · halal-checked by locals," "Powered by Claude."
- Emoji ok in quick-prompt chips; never in trust/booking/Hajj copy.

---

## 12. PRE-SHIP CHECKLIST

- [ ] Only the three fonts; every numeric in JetBrains Mono.
- [ ] Family teal `#00696E` + gold `#C5A059` intact; terracotta/sage as accents only.
- [ ] `0.5px` hairlines; correct radii ladder; teal-ink shadows / teal glow.
- [ ] Glass tier matches the zone; solid fallback present.
- [ ] **No shimmer / sheen sweep anywhere.**
- [ ] AI orbs tri-stop teal→gold with glow.
- [ ] Islamic values shown as halal/trust/verified features; devotional language only on Hajj/Umrah.
- [ ] Voice: confident/clear/warm/trustworthy; no urgency or fatwa language.
- [ ] Destination imagery is CSS gradient + inline SVG, with bottom scrim.
- [ ] Edited via `str_replace`, not regenerated.
- [ ] WCAG AA contrast; `prefers-reduced-motion` honored; touch targets ≥ 40px.

*travellyai-brand v1.0 · enforces TRAVELLYAI_DESIGN.md · IslamicInfo.org family*
