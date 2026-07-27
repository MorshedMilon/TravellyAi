# T20 · Trust Center (Settings & Plans) — Functional Specification v1.0

| Field | Value |
|---|---|
| Module ID | T20 |
| Pages | `settings.html`, `trust-center.html`, `trust/affiliates.html`, `trust/ai-policy.html`, `trust/privacy.html` |
| Companion PRD | `T20-Trust-Center-PRD-v1.0.md` |
| Companion Tech Spec | `T20-Trust-Center-Tech-Spec-v1.0.md` |
| Phase / Status | 1 / 🟢 MVP |
| Date | 2026-06-18 |
| Doc type | **Functional** — behaviour layer |

> Behaviour for settings, plans, data controls, and the three trust pages, plus acceptance criteria.

---

## 1. Scope & surfaces

- `settings.html` — Account · Preferences · Plan · Data & Privacy · Appearance.
- `trust-center.html` — public hub → three trust pages.
- `trust/affiliates.html`, `trust/ai-policy.html`, `trust/privacy.html` — plain-language explainers.

## 2. settings.html behaviour

- **Account** — change email / password (via T00), **sign-out**. No raw passwords handled by T20.
- **Preferences** — opens the T01 editor; includes the **Halal Mode** toggle. Changes save via T01.
- **Plan** — tier cards + **feature matrix**; "Manage billing" opens the payment provider's secure surface (card data never on our side). Downgrades explain what changes.
- **Data & Privacy** — **Export my data** (async) and **Delete account** (explicit confirm + what's removed).
- **Appearance** — theme toggle (`islamicinfo-theme`).

## 3. Trust pages behaviour

- **Affiliates & ranking** — states plainly: ranked by **true total cost, never commission**; affiliate links labeled; you can always show all options.
- **AI & confidence** — states what AI does and, crucially, **what it never fabricates**: prices, predictions without history, Halal Scores, prayer times, ritual content. Explains confidence/provenance badges.
- **Privacy & data** — what's stored, RLS protection, retention, and how to export/delete.

## 4. Behaviour rules

- **No dark patterns** — no hidden fees, no forced upsell, no fake urgency, no guilt framing.
- **Destructive actions confirmed** — delete account / downgrade always explain consequences first.
- **Universal-first** — everything works with Halal Mode off; it's just one toggle here.
- Trust pages must match the product's real honesty gates (no overclaiming).

## 5. End-to-end flows

**Flow A — Manage plan**
Settings → Plan → compare tiers in the feature matrix → Manage billing (provider surface) → return; plan reflects change. Card data never touches our app.

**Flow B — Export & delete**
Data & Privacy → Export (async, notified when ready). Delete account → confirm dialog listing what's removed → server-side delete (grace window).

**Flow C — Read the trust pages**
Footer → Trust Center → "AI & confidence" → plain explanation of what's never fabricated.

**Flow D — Edit preferences**
Settings → Preferences → toggle Halal Mode / change vibes → saved via T01.

## 6. State & transition model

| State | Trigger | Next |
|---|---|---|
| `settings` | edit account | T00 action → confirm |
| `settings` | change plan | provider surface → return, plan updated |
| `settings` | delete account | confirm → server delete (grace) |
| `settings` | export | async job → notify |
| `trust-hub` | open a card | trust page |

## 7. Acceptance criteria (mapped to FRs)

| AC | Criterion | Proves |
|---|---|---|
| AC-1 | Account email/password/sign-out work via T00; T20 handles no raw passwords. | FR-T20-01 |
| AC-2 | Preferences (incl. Halal Mode) edit via T01, not reimplemented. | FR-T20-02 |
| AC-3 | Plan tiers + feature matrix shown; billing server-side; no card data client-side. | FR-T20-03 |
| AC-4 | Export + delete account are self-serve with confirmation. | FR-T20-04 |
| AC-5 | Theme uses `islamicinfo-theme`. | FR-T20-05 |
| AC-6 | Trust Center hub links the three pages with plain summaries. | FR-T20-06 |
| AC-7 | Affiliates page states true-total-cost ranking + labeling + show-all. | FR-T20-07 |
| AC-8 | AI page states confidence/provenance + what's never fabricated. | FR-T20-08 |
| AC-9 | Privacy page explains RLS storage, retention, export/delete. | FR-T20-09 |
| AC-10 | No hidden fees / forced upsell / fake urgency anywhere. | FR-T20-10 |
| AC-11 | Account/plans/trust fully usable with Halal Mode off. | FR-T20-11 |
| AC-12 | Mutations run under T00 session + RLS; delete requires explicit confirm. | FR-T20-12 |

## 8. Empty / error / loading catalogue

| Context | Loading | Error | Empty |
|---|---|---|---|
| Plan change | provider surface | "payment failed" + retry; plan unchanged | free tier shown |
| Export | "preparing your data…" | retry | — |
| Delete | confirm dialog | retry | — |
| Trust pages | static | — | n/a |

## 9. Out of scope / handoffs

- **Auth/session →** T00. **Preferences capture →** T01. **Pricing/affiliate rules →** T04. **AI scores/predictions →** T08/T06/Halal Core (T20 only explains them).

## 10. Self-review
```bash
FILE="docs/functional/T20-Trust-Center-Functional-v1.0.md"
grep -cE "AC-[0-9]+ " "$FILE"   # expect 12
grep -cE "FR-T20-[0-9]{2}" "$FILE"
grep -qi "never fabricate\|never fabricated" "$FILE" && echo "ok: AI honesty"
grep -qi "no dark patterns\|no hidden fees" "$FILE" && echo "ok: no dark patterns"
```
