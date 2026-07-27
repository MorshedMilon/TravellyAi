# T20 · Settings & Trust Center — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T20 |
| Companion PRD | `T20-Settings-Trust-Center-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP — full |
| Date | 2026-06-16 |
| Stack | Vanilla JS (`settings.html`, `trust-center.html`, `trust/*.html`), Supabase (profile/auth, RLS), shared `profile.js` (T01), no AI generation |
| Locked sources | `CLAUDE §6.1/§8/§12` · `API-SPEC §7` (profile/auth) · `TRAVELLYAI_DESIGN.md §10/§13` · `DEFINITION-OF-DONE §3/§6` · `T01 Tech-Spec` (`profile.js`, vector, guest→account) · `DECISIONS (D-001, D-002, D-006)` · `index.html` (`.theme-toggle`, `.price-*`, `ft-`) |

> Covers **how** preferences, account, plans, and policy pages are built and persisted. **What/why** in the PRD. No AI generation — T20 is a control + policy surface.

**Provenance tags:** **[mockup]** = shipped `.theme-toggle`/`.price-*`/`ft-` in `index.html`; **[live]** = built from the established component families.

---

## 1. Architecture overview

```
settings.html (auth)                         trust-center.html + /trust/* (public)
  #preferences ─ theme/units/currency/lang      affiliates.html ─ ranking + "show all options" (D-002)
  #account     ─ profile + T01 vector (profile.js)   ai-policy.html  ─ badging/confidence/provenance
  #plans       ─ Free/Premium/Family (static)        privacy.html    ─ minimization + toggles + export/delete
  notifications ─ urgency opt-out (D-001)
  agent perms  ─ RESERVED (T07 not in MVP)

theme ─► islamicinfo-theme (localStorage, shared family key) ─► pre-paint [data-theme]
prefs/vector ─► Supabase profile row (signed in) | localStorage (guest) ─► merge on sign-in
```
- **No new render engine** — pages compose `.section`/card/toggle/badge families. The constraint editor is the **same `profile.js`** T01 uses (single implementation).
- **No payment provider** in MVP (billing is v1.x); plan CTAs route to `#plans`.

## 2. Theme & preferences persistence (T20.1)
```js
// pre-paint (inline <head> script, before CSS) — avoids a flash (FR-T20-02)
(function () { try { var t = localStorage.getItem('islamicinfo-theme');
  if (t) document.documentElement.setAttribute('data-theme', t); } catch (e) {} })();

function setTheme(next) {                       // 'light' | 'dark'
  document.documentElement.setAttribute('data-theme', next);
  localStorage.setItem('islamicinfo-theme', next);   // shared family key — NEVER renamed (CLAUDE §12.13)
}
```
- Units/currency/language are written to the profile (signed in) or `tai:prefs` (guest). Currency drives the display currency on price surfaces.
- **Language is store-only in v1.0** (OQ-T20-5) — the value persists; UI localization is v1.x. No half-translated state.

## 3. Account & constraint editing (T20.2)
- `#account` mounts the **T01 constraint-vector editor** from `profile.js` (`renderVectorEditor(mount, vector)`), grouped: halal strictness · prayer scheduling · dietary · accessibility · budget style.
- Save → `sb.from('profiles').upsert({ user_id, vector, units, currency, language })` (RLS own-row, `API-SPEC §7`). The **same vector object** is what T02/T03 read — no separate copy.
- **Guest → account merge** on sign-in: local `tai:prefs` + any local vector upsert into the profile (mirrors T01).

## 4. Plans (T20.6)
- Static markup: `.price-grid` of `.price-card` (Premium = `.featured`), `.price-name`/`.price-amt`/`.per`/`.price-feats` **[mockup]**.
- **Tiers Free / Premium / Family**; amounts + feature matrix are content pulled from the mockup pricing section / Milan's decision — **not synthesized** (OQ-T20-2).
- Every app-wide "upgrade" CTA is an anchor to `settings.html#plans` (FR-T20-07). v1.0 shows "checkout coming soon"; billing integration deferred (OQ-T20-6).

## 5. Trust Center pages (T20.3/.4/.5 — public)
- `trust-center.html` hub links three static subpages. Content is hand-written policy, not generated.
- **affiliates.html:** documents the `tp.media/r` deep-link model at a plain-language level, the **labeling** rule, and the permanent **"show all options incl. non-affiliate" toggle** (D-002). The toggle's behavior is defined in T05; this page documents it.
- **ai-policy.html:** renders the real badge component as an example (confidence value + provenance string) and states the no-fabrication/opinion-tag doctrine (`CLAUDE §6.1/§12.8`).
- **privacy.html:** states data minimization, one-shot geolocation (no `watchPosition`, D-006), no PII/coords in URLs, and hosts the live privacy toggles + export/delete (next section).

## 6. Privacy controls (T20.5)
```js
// toggles persist to the profile; export/delete are real ops
await sb.from('profiles').update({ personalization: on, data_sharing: off }).eq('user_id', uid);
async function exportData() { /* gather profile + trips → downloadable JSON (OQ-T20-3: basic export) */ }
async function deleteAccount() { /* confirm → server-side cascade delete → sign out; no orphan trips */ }
```
- Account deletion cascades to `trips`/`hajj_progress`; basic JSON export for MVP, full portability v1.x (OQ-T20-3).

## 7. Notification preferences & urgency opt-out (T20.8)
- Stored flags: `notify_price_alerts`, `notify_urgency`, plus channel prefs. When `notify_urgency=false`, urgency/scarcity copy (allowed by D-001) is suppressed for that user — the honest-urgency counterbalance.

## 8. Reserved — agent permissions & spend caps (T20.7)
- Rendered as a **disabled** panel with a "available with the travel agent" note. No control writes anything in v1.0 (T07 Guardian Agent is post-MVP). Ships visible-but-inert so the trust story is present (OQ-T20-4).

## 9. Errors & edge cases
| Case | Handling |
|---|---|
| Theme set before JS | Pre-paint inline script (§2) sets `[data-theme]` — no flash. |
| Guest save | Local store; non-blocking sign-in prompt; merges on sign-in. |
| Language chosen, not localized | Persist value only; no broken partial translation (OQ-T20-5). |
| Delete requested | Confirm → cascade delete → sign out. |
| Plan CTA in v1.0 | Route to `#plans`; "checkout coming soon" (no billing yet). |
| Trust subpage 404/offline | Hub still loads; graceful retry, no dead link. |

## 10. Performance & resilience
- Pages are static/light; no AI calls; Lighthouse comfortably ≥ 90. Theme pre-paint is inline and synchronous (tiny). Trust pages are cacheable static HTML.

## 11. Security & privacy
- Supabase **anon** key only; profile RLS own-row verified. **No PII/coords in URLs** (D-006, `CLAUDE §8`). Export/delete are server-authorized. No secrets in client. `islamicinfo-theme` key reused, never renamed.

## 12. Open technical questions (mirror to DECISIONS.md)
- OQ-T20-1 settings/trust split (resolved in PRD — log it). · OQ-T20-2 plan prices/features (no-invent — Milan). · OQ-T20-3 privacy depth (delete + basic export for MVP). · OQ-T20-4 agent panel reserved-inert. · OQ-T20-5 language store-only in v1.0. · OQ-T20-6 billing provider at v1.x.

---

### Self-review
```bash
FILE="docs/tech-specs/T20-Settings-Trust-Center-Tech-Spec-v1.0.md"
echo "== key mechanisms =="; for k in "islamicinfo-theme" "pre-paint" "profile.js" "price-grid" "deleteAccount" "notify_urgency" "reserved"; do grep -qi "$k" "$FILE" && echo "ok: $k" || echo "MISSING: $k"; done
echo "== doctrine =="; grep -qi "show all options" "$FILE" && echo "ok: D-002"; grep -qiE "watchPosition|one-shot" "$FILE" && echo "ok: D-006"; grep -qiE "not synthesized|not invented" "$FILE" && echo "ok: no-invent prices"
echo "== forbidden (should be empty) =="; grep -niE "shimmer|fatwa| TODO|lorem" "$FILE"
```
