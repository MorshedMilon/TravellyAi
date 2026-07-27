# API-SPEC.md
### TravellyAI.com — External Integrations & Data Contracts

**Document:** API-SPEC.md
**Date:** June 13, 2026
**Owner:** Milan (solo founder · IslamicInfo.org network)
**Status:** LOCKED for v1.0 scope; phase-tagged for later modules
**Governed by:** `CLAUDE-TravellyAI-v1.0.md` (§7–§8) · `DEFINITION-OF-DONE.md` (§5–§7) · `DECISIONS.md`
**Module map:** `TravellyAI-Master-Module-List-v1.0.md` (T01–T25)

> Authoritative contract for every external call TravellyAI makes. If code and this file disagree, fix the code or amend this file (and log it in `DECISIONS.md`). Endpoints/pricing for third parties change — re-verify against each provider's live docs before shipping. Reference links are given per integration.

---

## 0. Key-handling doctrine (read first)

- **No secret keys in the client, ever.** Any API needing a secret key is called through a **serverless proxy** (e.g. a Cloudflare Worker / Netlify or Vercel function). The page calls the proxy; the proxy holds the key in an env var and calls the provider.
- **Client-safe** (may run in-browser): aladhan, OSM tiles + Overpass, exchangerate (keyless option), affiliate `tp.media` links, Supabase **anon** key (RLS-protected).
- **Proxy-only** (secret key): **Claude API**, Tomorrow.io, Ticketmaster/Eventbrite, Sherpa°/VisaHQ, Google Places (if/when enabled), Travelpayouts partner-links **token** API.
- **Never** put lat/lng, tokens, or personal data in URL query strings that get logged. Coordinates go to the proxy for the immediate query only (D-006).
- Every integration has a **timeout, retry (max 2, backoff), and a user-visible fallback**. No dead spinners (`DoD §5`).

---

## 1. Integration Index

| # | Integration | Modules | Phase | Key? | Where | Cost |
|---|---|---|---|---|---|---|
| 1 | **Claude API** (planner engine) | T02, T03, T06, T21, T22, T25 | 1 | Yes | Proxy | Usage-based |
| 2 | **aladhan.com** (prayer + qibla) | T09, T15, T25 | 1 | No | Client | Free |
| 3 | **OSM / Leaflet + Overpass** (maps, POIs) | T03, T25, T16 | 1 | No | Client | Free |
| 4 | **exchangerate** (currency) | T13 | 2 | No* | Client | Free tier |
| 5 | **Affiliate deep-links** (Travelpayouts → Booking/Skyscanner/Kiwi/GetYourGuide/Rentalcars) | T04, T05 | 1–2 | Marker/token | Client + Proxy | Commission |
| 6 | **Supabase** (auth + data) | T01, T03, T08, T12, T13, T17 | 1 | Anon (client) / service (proxy) | Both | Free tier |
| 7 | **Tomorrow.io** (hyperlocal weather) | T06, T21 | 2 | Yes | Proxy | Free tier |
| 8 | **Ticketmaster / Eventbrite** (events) | T06 | 2 | Yes | Proxy | Free tier |
| 9 | **Sherpa° / VisaHQ / CDC** (visa/health) | T23 | 2 | Yes | Proxy | Paid/partner |
| 10 | **MosqueFinder.net data** (internal) | T25, T15 | 1 | No | Client | Owned |
| 11 | **Google Places / Popular Times** | T06, T25 | **v1.x** | Yes | Proxy | **Paid — deferred (D-007)** |
| 12 | **Claude Vision + Mapbox AR / ARKit / ARCore** | T19 | 4–5 | Yes | Native | Usage/SDK |
| 13 | **Flight/hotel inventory** (Amadeus/Duffel/Kiwi) | T05 | 2 | Yes | Proxy | Tiered |

\* exchangerate keyless option exists; keyed provider gives higher limits.

---

## 2. Claude API — the planner engine (T02 + others)

**Docs:** https://docs.claude.com/en/api/overview · **Endpoint:** `POST https://api.anthropic.com/v1/messages` (called via proxy).

**Headers (set by proxy):**
```
x-api-key: $CLAUDE_API_KEY
anthropic-version: 2023-06-01
content-type: application/json
```

**Models (verified June 2026):**
| Use | Model ID |
|---|---|
| Default planner / refinement / near-me ranking | `claude-sonnet-4-6` |
| Hardest reasoning (optional escalation) | `claude-opus-4-8` |
| High-volume / cheap (autocomplete, short tasks) | `claude-haiku-4-5-20251001` |

> Model IDs are pinned snapshots, not evergreen aliases — re-verify at the models overview before changing.

**Provider routing (LOCKED — see D-008):** Production calls go **Anthropic-direct** (`api.anthropic.com`, via the proxy). Reasons: native **prompt caching** on the repeated planner system prompt (real cost saving), lowest latency, and the shortest data path for traveler data — fitting the trust brand. OpenRouter passes through provider token rates but adds a ~5.5% credit-purchase fee, an OpenAI-shaped endpoint (would require rewriting this contract), and an extra hop. **OpenRouter is kept for dev-time model experimentation and as an optional fallback only**, never the default production path. Build the proxy with a thin provider abstraction (a single `PROVIDER=anthropic|openrouter` config flag) so this can flip without touching pages — but ship with `anthropic`.

### 2.1 Planner request (T02.3)
```jsonc
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 4096,
  "system": "<TravellyAI Planner system prompt — §2.4>",
  "messages": [
    { "role": "user", "content": "<assembled brief: prompt + T01 constraint vector as JSON>" }
  ]
}
```
The page sends the **constraint vector** (halal strictness, prayer scheduling on/off, dietary, accessibility, budget tier, party size) inside the user content as JSON, every call (`CLAUDE §7`).

### 2.2 Itinerary output schema (the contract the UI renders)
The model must return **JSON only** (no prose, no Markdown fences). Parse defensively; strip stray fences before `JSON.parse`.
```jsonc
{
  "trip": {
    "title": "7 Days in Istanbul — Culture & Halal Food",
    "destination": "Istanbul, TR",
    "currency": "USD",
    "start_date": "2026-09-01",
    "days": [
      {
        "day": 1,
        "title": "Old City & Sultanahmet",
        "stops": [
          {
            "id": "s1",
            "type": "food|sight|hotel|activity|transit|prayer|shopping",
            "name": "Hamdi Restaurant",
            "time": "12:30",
            "duration_min": 90,
            "cost": { "amount": 18, "currency": "USD" },
            "lat": 41.0166, "lng": 28.9706,
            "tags": ["halal", "lunch"],
            "hcs": { "score": 92, "basis": "Muslim-owned, no alcohol", "source": "data/cities/istanbul.json" },
            "ai": { "confidence": 0.88, "provenance": "curated halal dataset + model" },
            "note": "Famous for lamb; busy at peak — go 12:30."
          }
        ]
      }
    ],
    "budget": {
      "total": { "amount": 1450, "currency": "USD" },
      "by_category": { "flights": 600, "hotels": 420, "food": 230, "activities": 200 }
    },
    "ai": { "confidence": 0.84, "provenance": "model + halal dataset", "model": "claude-sonnet-4-6" }
  }
}
```
**Rendering rules:** every `cost`, `time`, `duration_min`, `lat/lng`, and `confidence` renders in **JetBrains Mono**. Any object with an `ai` block shows the **AI badge** with confidence + provenance (`DoD §4`). `hcs` renders the HCS badge (T08).

### 2.3 Refinement = JSON patch (T02.5)
Follow-ups patch the existing itinerary; the model returns only the changed operations + cost delta — never a full regen.
```jsonc
{
  "ops": [
    { "op": "replace", "target": "day1.stop.s1", "value": { /* new stop object */ } },
    { "op": "remove",  "target": "day2.stop.s4" },
    { "op": "add",     "target": "day3", "value": { /* new stop */ } }
  ],
  "budget_delta": { "amount": -22, "currency": "USD" },
  "explanation": "Swapped lunch for a vegetarian halal spot; saved $22."
}
```

### 2.4 System prompts (stored in `/prompts/system/`)
- **Planner** — role, the JSON schema (§2.2), hard rules: respect every enabled constraint (halal/prayer/dietary/accessibility), never invent venue facts/certifications, set realistic costs, tag each stop, attach `ai`/`hcs`, return JSON only. Fiqh/ritual notes are opinion-tagged, never fatwa.
- **Refinement** — emit only the patch ops (§2.3) + budget delta + one-line explanation.
- **Near-Me ranker (T25.6)** — given the user's coords, the constraint vector, and a list of nearby POIs (from Overpass + halal data), rank/filter and return `{ id, rank, reason, walk_min }[]` JSON; explain *why* (closest masjid, halal + open-now, etc.).
- **Packing (T21.1)** — given destination weather, length, activities, airline baggage rule → categorized list with quantities, JSON.
- **Predictive explainer (T06)** — phrase a prediction with its confidence + provenance; persuasive/urgent copy is allowed but must reflect the real signal (`CLAUDE §6.2`).

### 2.5 Streaming, errors, limits
- Optional `"stream": true` (SSE) for the planner to show progressive output.
- Handle `429` (rate limit) and `529` (overloaded) with backoff + retry; surface a friendly "the planner is busy, retrying…" state.
- On invalid JSON from the model: one repair retry ("return valid JSON only"), then a graceful error card.

---

## 3. aladhan.com — prayer times & Qibla (T09, T15, T25)

**Docs:** https://aladhan.com/prayer-times-api · keyless, client-safe, free.

**Timings by coordinates (one day):**
```
GET https://api.aladhan.com/v1/timings/{DD-MM-YYYY}?latitude={lat}&longitude={lng}&method={m}
```
- `method` = calculation method id (e.g. `2` = ISNA, `3` = MWL, `4` = Umm al-Qura for Makkah). Default per region; expose in settings (T09).
- Response → `data.timings` { Fajr, Sunrise, Dhuhr, Asr, Sunset, Maghrib, Isha, Imsak, Midnight, … } as `HH:MM`, plus `data.date.hijri` for Hijri date (used on Hajj surfaces, T15).

**Qibla direction:**
```
GET https://api.aladhan.com/v1/qibla/{lat}/{lng}
```
→ `data.direction` (degrees clockwise from true north). Used for the Qibla compass (T09.1, T25.8).

**Usage in modules:** T09 turns prayer windows into scheduling constraints (passed to the planner as part of the constraint vector); T25 shows "still time before Maghrib" nudges; T15 shows Haramain prayer context. Cache per (lat,lng,date) for the day.

---

## 4. OpenStreetMap / Leaflet + Overpass (T03, T25, T16)

**Leaflet** (map UI): load from CDN; render tiles from OSM.
- **Tile URL:** `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png`
- **Attribution required:** "© OpenStreetMap contributors" visible on every map.
- **Free-tier policy:** respect the OSM tile usage policy (no heavy/bulk tile scraping; reasonable volume). If volume grows, move to a tile host (MapTiler/Stadia) — log in `DECISIONS.md`.

**Map component (shared):** the T03.7 Workspace map is reused by T25 (Near Me) and T16 (circuits). Teardrop pins recolor by type (mosque=teal, food=terracotta, retail=gold) per `TRAVELLYAI_DESIGN.md`.

**Overpass API** (nearby POIs for Near Me, T25.4) — keyless:
```
POST https://overpass-api.de/api/interpreter
data=[out:json];( node["amenity"="place_of_worship"]["religion"="muslim"](around:{radius_m},{lat},{lng});
                   node["amenity"="restaurant"]["diet:halal"~"yes|only"](around:{r},{lat},{lng});
                   node["shop"="mall"](around:{r},{lat},{lng}); );out body 30;
```
- Tag map: mosques → `amenity=place_of_worship` + `religion=muslim`; halal food → `diet:halal=yes|only`; malls → `shop=mall`; pharmacy → `amenity=pharmacy`; ATM → `amenity=atm`.
- **Merge with owned data:** combine Overpass results with curated halal `/data/cities/*.json` (T08) and **MosqueFinder.net** mosque data, then hand the merged list to the Claude near-me ranker (§2.4). Cache by (lat,lng,category,radius) for a short TTL.

---

## 5. exchangerate API — currency (T13)

**Keyless option (client-safe):**
```
GET https://open.er-api.com/v6/latest/{BASE}        // e.g. /USD → { rates: { EUR, TRY, … } }
```
**Keyed option (higher limits, via proxy):** exchangerate-api.com `/{KEY}/latest/{BASE}`.
- Used by T13 Budget Ledger (multi-currency burn-rate) and the planner cost display when converting. Cache rates daily; show a freshness timestamp (`DoD §6`). Never compute financial advice — display conversions only (`legal/financial` posture).

---

## 6. Affiliate deep-links — monetization (T04, T05)

**Network:** Travelpayouts (aggregates Booking.com, Skyscanner, Kiwi.com, GetYourGuide, Rentalcars, Tickets, eSIM, etc.). **Docs:** https://support.travelpayouts.com

**Redirect (deep-link) pattern:**
```
https://tp.media/r?marker={MARKER}&p={PROGRAM_ID}&u={URL_ENCODED_BRAND_DEEP_LINK}&sub_id={SUBID}
```
- `marker` = your Travelpayouts partner ID.
- `p` = program id (per brand).
- `u` = the URL-encoded full brand deep link (e.g. a Booking.com search-results URL with `aid=`, dates, `dest_id`, `selected_currency`). Use **full** brand links, not shortened.
- `sub_id` = optional placement tag for analytics (e.g. `compare-card`, `workspace-hotel`).

**Booking.com specifics:** the encoded `u` carries Booking's `aid=` plus `checkin/checkout/dest_id/selected_currency`. **Skyscanner / Kiwi / GetYourGuide / Rentalcars:** use each program's deep-link form / `Links` section to build the brand URL, then wrap in `tp.media/r`.

**Partner-links API** (proxy-only, token) — convert raw brand links to affiliate links in bulk:
```
POST https://api.travelpayouts.com/links/v1/setup   // body: { trs, marker, shorten, links:[{url}], sub_id }
// limits: ≤100 req/min/marker, ≤10 links/request; use full links only
```

**Mandatory house rules (`CLAUDE §6.1`, `DoD §4`):** every affiliate link is **labeled** as affiliate, and the page keeps a permanent **"show all options incl. non-affiliate"** toggle. Sorting defaults to **true total cost**, not commission. Urgency CTAs allowed but must reflect real price/availability.

---

## 7. Supabase — auth & data (T01, T03, T08, T12, T13, T17)

**Client:** `@supabase/supabase-js` from CDN; **anon key** only in-browser (safe under RLS). **Service-role key** lives in the proxy for privileged jobs only.
**Auth (T01.2):** email/password + Google OAuth. Session shared across the family via the `islamicinfo-theme`/session convention.

**Core schema (v1.0):**
```sql
-- profiles: 1:1 with auth.users — the constraint vector (T01)
profiles ( id uuid pk references auth.users, display_name text, home_airport text,
           nationalities text[], languages text[], party_size int,
           halal_strictness text, prayer_scheduling bool, dietary text[],
           accessibility text[], budget_tier text, theme text, currency text, created_at timestamptz )

-- trips: saved itineraries (T03)
trips ( id uuid pk, user_id uuid references profiles(id), title text, destination text,
        start_date date, end_date date, currency text,
        itinerary jsonb,         -- the §2.2 object
        budget jsonb, status text, created_at timestamptz, updated_at timestamptz )

-- saved_places: Near Me / discovery saves (T25, T24)
saved_places ( id uuid pk, user_id uuid, name text, category text, lat float8, lng float8,
               source text, hcs jsonb, saved_at timestamptz )

-- documents: Trip Wallet (T12) — store metadata + Storage object refs; encrypt sensitive fields
documents ( id uuid pk, user_id uuid, trip_id uuid, kind text, expires_on date,
            storage_path text, meta jsonb, created_at timestamptz )

-- alerts: price/crowd/event/disruption alerts (T06, T18)
alerts ( id uuid pk, user_id uuid, trip_id uuid, kind text, payload jsonb,
         confidence float4, status text, created_at timestamptz )

-- reviews: verified Muslim-traveler reviews → HCS community signal (T08.6, T17.3)
reviews ( id uuid pk, user_id uuid, place_ref text, rating int, halal_signal jsonb,
          body text, verified bool, created_at timestamptz )
```

**RLS (required on every user table):**
```sql
alter table trips enable row level security;
create policy "own_rows" on trips
  for all using ( auth.uid() = user_id ) with check ( auth.uid() = user_id );
-- repeat for profiles, saved_places, documents, alerts, reviews
```
**Storage:** `documents` bucket private; signed URLs only; never public. Sensitive document fields encrypted before storage (`DoD §6`).

---

## 8. Phase-2+ integrations (specced now, built later)

**Tomorrow.io — hyperlocal weather (T06.3, T21.1)** — proxy + key.
`GET https://api.tomorrow.io/v4/weather/forecast?location={lat},{lng}&apikey=$KEY` → drives weather-aware rescheduling and packing.

**Ticketmaster / Eventbrite — event-collision detection (T06.4)** — proxy + key.
Ticketmaster Discovery: `GET https://app.ticketmaster.com/discovery/v2/events.json?latlong={lat},{lng}&startDateTime=…&apikey=$KEY`. Eventbrite for additional coverage. Used to flag "big event same weekend → hotel surge."

**Sherpa° / VisaHQ / CDC — Visa & Documentation Autopilot (T23)** — proxy + key/partner.
Sherpa° for real-time visa requirements by `(passport nationality × destination)`; VisaHQ for application forms; CDC Travel Health Notices for vaccination requirements. Feeds T12 and blocks infeasible destinations early in planning.

**Google Places / Popular Times (T06.2, T25.9) — DEFERRED to v1.x (D-007).** Paid after free credit; breaks zero-cost MVP. When enabled (proxy + key): Nearby Search + Place Details for ratings/photos/reliable open-now; Popular Times for crowd prediction. Until then, T25 uses Overpass + owned data; T06 crowd uses heuristic/seasonal estimates.

**Claude Vision + AR (T19) — Phase 4–5.** ARKit (iOS) / ARCore (Android) via the Capacitor wrap; Mapbox AR for navigation overlays; Claude Vision (multimodal `messages` call with an `image` block) for object/landmark/menu recognition; Sketchfab for historical 3D overlays.

**Flight/hotel inventory (T05) — Phase 2.** Amadeus Self-Service / Duffel / Kiwi for live fares & availability feeding the Compare Engine and Deals Graph; affiliate links (§6) remain the booking handoff.

---

## 9. Rate limits, caching & resilience

| Provider | Practical limit | Cache strategy |
|---|---|---|
| Claude API | Account tier (429/529) | Cache identical (brief+constraints) plans briefly; do not cache personalized output long |
| aladhan | Generous/free | Cache per (lat,lng,date) for the day |
| Overpass | Shared public instance — be gentle | Cache per (lat,lng,category,radius) short TTL; debounce map pans |
| OSM tiles | Usage policy | Browser tile cache; consider hosted tiles at scale |
| exchangerate | Free-tier daily | Cache rates 24h |
| Travelpayouts links API | ≤100/min/marker, ≤10 links/req | Pre-generate links where possible |
| Tomorrow.io / TM / Eventbrite | Free-tier quotas | Cache forecasts (hours) and events (per area/day) |

Global: timeout 8–10s, max 2 retries with exponential backoff, then a friendly fallback. Aggregate failures degrade gracefully (e.g. Near Me falls back to owned data if Overpass is down).

---

## 10. Module → Integration matrix

| Module | Integrations |
|---|---|
| T01 Onboarding | Supabase (auth, profiles) |
| T02 Planner | Claude API |
| T03 Workspace | Claude API, Supabase, Leaflet/OSM |
| T04 Deals / Pricing | Affiliate links, (Amadeus/Duffel later), Claude |
| T05 Compare | Affiliate links, inventory APIs, Supabase |
| T06 Predictive | Tomorrow.io, Ticketmaster/Eventbrite, Claude; (Google Popular Times v1.x) |
| T08 HCS | Supabase, `/data/cities/*.json` |
| T09 Scheduler | aladhan |
| T12 Trip Wallet | Supabase (Storage), Sherpa°/CDC (via T23) |
| T13 Ledger | exchangerate, Supabase |
| T15 Hajj/Umrah | aladhan, MosqueFinder data, Supabase |
| T16 Heritage | Leaflet/OSM, Supabase |
| T17 Community | Supabase |
| T18 Disruption | flight-status feed, Claude, push |
| T19 Ambient/AR | Claude Vision, ARKit/ARCore, Mapbox AR, Sketchfab |
| T21 Packing | Claude, Tomorrow.io |
| T22 Concierge | Claude, aladhan, Overpass, push (composes T06/T10/T18) |
| T23 Visa Autopilot | Sherpa°, VisaHQ, CDC, Supabase |
| T24 Discovery Feed | Supabase, content from T16/T17 |
| T25 Near Me | Geolocation API, Overpass, `/data`, MosqueFinder, aladhan, Claude ranker |

---

*End of document — API-SPEC.md. Re-verify third-party endpoints/pricing against live provider docs before each release.*
