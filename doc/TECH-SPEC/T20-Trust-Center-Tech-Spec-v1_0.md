# T20 · Trust Center (Settings & Plans) — Technical Spec v1.0

| Field | Value |
|---|---|
| Module ID | T20 |
| Companion PRD | `T20-Trust-Center-PRD-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Stack | Vanilla JS, Supabase (RLS), payment provider (server-side), T00/T01 |
| Locked sources | CLAUDE.md · DECISIONS D-009 · API-SPEC §7 · T00/T01/T04/T08/HalalCore · DEFINITION-OF-DONE.md |

> **How** settings, plans, and trust pages are built. T20 calls T00/T01 and a server-side billing routine; it owns no auth, capture, or payment-data handling. The **what/why** is in the PRD.

---

## 1. Architecture overview

```
T00 auth.js (session) + T01 values.js (prefs)
        │
        ▼
/assets/js/settings.js   (T20)
  ├─ account()   ──► T00 (email/password change, sign-out)   // no raw passwords here
  ├─ prefs()     ──► T01 (edit vector incl. Halal Mode)
  ├─ plans()     ──► tiers + feature matrix; billing → /proxy/billing (server-side)
  ├─ data()      ──► export() / deleteAccount() (RLS, confirmed)
  └─ theme()     ──► islamicinfo-theme (D-009)

/trust-center.html  + /trust/{affiliates,ai-policy,privacy}.html   // static, accurate to real gates
```

## 2. Account actions (delegate to T00)

```js
import { signOut } from '/assets/js/auth.js';
// email/password changes call Supabase Auth via T00; T20 never stores or sees raw passwords.
```

## 3. Plans & billing (no card data client-side)

```js
// plan tier read from profiles/subscriptions (RLS). Billing is server-side only.
async function changePlan(tier){
  return fetch('/proxy/billing', { method:'POST', body: JSON.stringify({ tier }) });
  // payment provider handles card entry on its own secure surface; card data NEVER touches the client store.
}
```
- Feature matrix is config-driven (OQ-T20-2). Downgrades explain feature changes; no silent data loss.

## 4. Data controls

```js
async function exportData(){ /* server job over RLS-scoped rows → download when ready */ }
async function deleteAccount(){ /* explicit confirm → server-side delete (grace window, OQ-T20-4) */ }
```

## 5. Trust pages (accurate to the gates)

- `trust/affiliates.html` — states: ranked by **true total cost, never commission**; affiliate links labeled; permanent show-all (mirrors T04 §4).
- `trust/ai-policy.html` — states the honesty gates: no fabricated **prices** (T04), no ungrounded **predictions** (T06), no synthesized **Halal Scores** (T08), no guessed **prayer times** / AI-generated **ritual content** (Halal Core/T15). Confidence/provenance badging explained.
- `trust/privacy.html` — RLS model, what's stored, retention, export/delete.
- A `scripts/validate-trust.mjs` (optional) checks these pages reference the real gate language (keeps docs honest as gates evolve).

## 6. Data store & schema

- `profiles` (plan tier, prefs) + optional `subscriptions` (RLS). No payment instruments stored. Theme in `islamicinfo-theme`.

## 7. Consumption contract

```js
import { editVector } from '/assets/js/values.js';  // prefs section delegates here
import { signOut } from '/assets/js/auth.js';        // sign-out
// T20 orchestrates; T00/T01 own the logic.
```

## 8. UI rendering (bind to TRAVELLYAI_DESIGN.md)

Sectioned settings; tier cards + feature matrix (mono figures); trust badges (gold premium / teal verified); confirm dialogs for destructive actions; plain-language trust pages. No shimmer; reduced-motion; AA contrast; ≥40px.

## 9. Performance & resilience

- Settings read cached session/vector; billing/export/delete are server jobs with clear states.
- Payment failure → plan unchanged + retry; export → async notify.

## 10. Security & integrity

- All mutations under T00 session + RLS; destructive actions confirmed.
- **No card/payment data client-side** (prohibited) — billing on the provider's secure surface via proxy.
- Passwords handled by T00/Supabase only; T20 never sees them.
- Trust pages must match real gates (no overclaiming).

## 11. Open technical questions

- Plan/feature matrix (OQ-T20-2); payment provider + model (OQ-T20-3); deletion policy/grace (OQ-T20-4); verification-required actions (OQ-T20-5).

---

### Self-review
```bash
FILE="docs/tech-specs/T20-Trust-Center-Tech-Spec-v1.0.md"
grep -qi "never.*card\|no card\|NEVER touches" "$FILE" && echo "ok: no payment data client-side"
grep -qi "never commission\|true total cost" "$FILE" && echo "ok: affiliate page"
grep -qi "no fabricated\|honesty gates" "$FILE" && echo "ok: ai-policy page"
grep -qi "islamicinfo-theme" "$FILE" && echo "ok: theme key"
```
