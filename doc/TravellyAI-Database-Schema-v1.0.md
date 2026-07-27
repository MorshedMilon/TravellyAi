# TravellyAI — Database Schema
### TravellyAI.com · Supabase (PostgreSQL) · v1.0

**Document:** TravellyAI-Database-Schema-v1.0.md
**Date:** 2026-06-14
**Owner:** Milan (solo founder · IslamicInfo.org network)
**Status:** DRAFT for review — consolidates the schema from `API-SPEC.md §7` into a standalone, build-ready reference
**Authoritative cross-refs:** `API-SPEC.md §2.2` (itinerary JSON shape) · `CLAUDE-TravellyAI-v1.0.md §8` (data rules) · `DECISIONS.md` (D-006 location, D-008 provider)

> Supabase = Postgres + Auth + Storage + RLS. The browser uses the **anon key** (safe only because RLS is on every user table); the **service-role key** lives in the serverless proxy. Nothing sensitive in the client (`CLAUDE §8`).

---

## 1. Entity overview (ERD, text)

```
auth.users (Supabase-managed)
   │ 1:1
   ▼
profiles ───1:N──► trips ───1:N──► documents
   │                 │
   │ 1:N             │ 1:N
   ▼                 ▼
saved_places       alerts
   │
   └────────────► reviews (place_ref, user_id)
```

All user-owned tables key off `auth.uid()` via RLS. `profiles.id == auth.users.id` (1:1). Everything else references `profiles(id)` as `user_id`.

---

## 2. Enumerated values (app-enforced; stored as text for flexibility)

| Field | Allowed values |
|---|---|
| `profiles.halal_strictness` | `none` · `halal_friendly` · `strict_halal` · `strict_no_alcohol_venue` |
| `profiles.budget_tier` | `shoestring` · `mid` · `comfort` · `luxury` |
| `profiles.dietary[]` | `halal` · `vegetarian` · `vegan` · `gluten_free` · `nut_allergy` · `shellfish_allergy` · … |
| `profiles.accessibility[]` | `wheelchair` · `elder_pace` · `step_free` · `low_vision` · … |
| `trips.status` | `draft` · `active` · `archived` |
| `stop.type` (in itinerary jsonb) | `food` · `sight` · `hotel` · `activity` · `transit` · `prayer` · `shopping` |
| `saved_places.category` | `mosque` · `halal_restaurant` · `mall` · `cafe` · `pharmacy` · `atm` · `grocery` |
| `documents.kind` | `passport` · `visa` · `ticket` · `insurance` · `vaccination` · `confirmation` · `nusuk_permit` |
| `alerts.kind` | `price_drop` · `price_rise` · `crowd` · `weather` · `event_collision` · `disruption` |

> Kept as `text`/`text[]` (not Postgres `enum`) so new values don't require a migration. Validation is at the app/proxy boundary.

---

## 3. Tables (v1.0)

### 3.1 `profiles` — the constraint vector (T01)
1:1 with `auth.users`. Written at the end of onboarding (Flow 1).

```sql
create table profiles (
  id                uuid primary key references auth.users(id) on delete cascade,
  display_name      text,
  home_airport      text,                 -- IATA, e.g. 'DAC'
  nationalities     text[],               -- passport nationalities (visa logic later, T23)
  languages         text[],
  party_size        int      default 1,
  halal_strictness  text     default 'halal_friendly',
  prayer_scheduling boolean  default false,
  dietary           text[]   default '{}',
  accessibility     text[]   default '{}',
  budget_tier       text     default 'mid',
  theme             text     default 'light',   -- shares islamicinfo-theme convention
  currency          text     default 'USD',
  language          text     default 'en',
  created_at        timestamptz default now(),
  updated_at        timestamptz default now()
);
```

### 3.2 `trips` — saved itineraries (T03)
`itinerary` holds the exact `API-SPEC §2.2` object; the UI renders from it.

```sql
create table trips (
  id          uuid primary key default gen_random_uuid(),
  user_id     uuid not null references profiles(id) on delete cascade,
  title       text not null,
  destination text,
  start_date  date,
  end_date    date,
  currency    text default 'USD',
  itinerary   jsonb not null,        -- API-SPEC §2.2 { trip: { days:[ { stops:[…] } ], budget, ai } }
  budget      jsonb,                 -- denormalized { total, by_category } for fast list views
  status      text default 'draft',  -- draft | active | archived
  created_at  timestamptz default now(),
  updated_at  timestamptz default now()
);
create index trips_user_idx     on trips(user_id);
create index trips_user_updated on trips(user_id, updated_at desc);   -- "My Trips" list
```

### 3.3 `saved_places` — Near Me / discovery saves (T25, T24)
```sql
create table saved_places (
  id        uuid primary key default gen_random_uuid(),
  user_id   uuid not null references profiles(id) on delete cascade,
  name      text not null,
  category  text,                    -- mosque | halal_restaurant | mall | …
  lat       float8,
  lng       float8,
  source    text,                    -- 'overpass' | 'mosquefinder' | 'data/cities' | 'google_places'(v1.x)
  hcs       jsonb,                   -- { score, basis, source } when known (T08)
  saved_at  timestamptz default now()
);
create index saved_places_user_idx on saved_places(user_id);
```
> Per D-006, precise coordinates are **not** persisted from a live geolocation query. `lat/lng` here are only for **user-saved** places (explicit save action), never the device's one-shot position.

### 3.4 `documents` — Trip Wallet (T12 · 🔵 v1.x, schema reserved now)
Metadata only in the row; the file lives in private Storage.
```sql
create table documents (
  id           uuid primary key default gen_random_uuid(),
  user_id      uuid not null references profiles(id) on delete cascade,
  trip_id      uuid references trips(id) on delete set null,
  kind         text,                -- passport | visa | ticket | …
  expires_on   date,                -- powers 6-month-validity warnings (T23.3)
  storage_path text,                -- object key in the private 'documents' bucket
  meta         jsonb,               -- sensitive fields encrypted before storage (DoD §6)
  created_at   timestamptz default now()
);
create index documents_user_idx   on documents(user_id);
create index documents_expiry_idx on documents(user_id, expires_on);
```

### 3.5 `alerts` — price/crowd/event/disruption (T06, T18 · 🔵 v1.x, schema reserved)
```sql
create table alerts (
  id         uuid primary key default gen_random_uuid(),
  user_id    uuid not null references profiles(id) on delete cascade,
  trip_id    uuid references trips(id) on delete cascade,
  kind       text,                  -- price_drop | crowd | weather | …
  payload    jsonb,
  confidence real,                  -- 0..1, shown with provenance (CLAUDE §6.1)
  status     text default 'new',    -- new | seen | actioned | dismissed
  created_at timestamptz default now()
);
create index alerts_user_idx on alerts(user_id, status);
```

### 3.6 `reviews` — verified Muslim-traveler reviews → HCS community signal (T08.6, T17.3 · 🔵 v1.x)
```sql
create table reviews (
  id           uuid primary key default gen_random_uuid(),
  user_id      uuid not null references profiles(id) on delete cascade,
  place_ref    text,                -- stable key into /data/cities or a POI id
  rating       int  check (rating between 1 and 5),
  halal_signal jsonb,               -- structured contribution to HCS (T08)
  body         text,
  verified     boolean default false,
  created_at   timestamptz default now()
);
create index reviews_place_idx on reviews(place_ref);
```

---

## 4. Row-Level Security (REQUIRED on every user table)

```sql
alter table profiles     enable row level security;
alter table trips        enable row level security;
alter table saved_places enable row level security;
alter table documents    enable row level security;
alter table alerts       enable row level security;
alter table reviews      enable row level security;

-- profiles: a user sees/edits only their own row
create policy "profiles_self" on profiles
  for all using (auth.uid() = id) with check (auth.uid() = id);

-- pattern for every user_id-owned table (repeat per table)
create policy "own_rows" on trips
  for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
-- … repeat: saved_places, documents, alerts, reviews
```

**Verification gate:** RLS is non-negotiable — a missing policy = a public table. QA must confirm an anonymous/other-user session returns **zero rows** for each table before launch (`DoD`).

---

## 5. Storage

| Bucket | Visibility | Contents | Access |
|---|---|---|---|
| `documents` | **private** | Trip Wallet files (T12) | signed URLs only; never public |

Sensitive document fields are encrypted **before** upload (`DoD §6`). Public/marketing imagery (trip card art) is procedural CSS+SVG (`DESIGN §8.2`) or repo assets — not Storage.

---

## 6. Auth

- Providers: **email/password + Google OAuth** (T01.2).
- Session/theme shared across the IslamicInfo family via the `islamicinfo-theme`/session convention (`CLAUDE §6.1`) — do not rename the key.
- `auth.users` is Supabase-managed; `profiles` mirrors `id` 1:1 via a trigger on signup (recommended) or an explicit insert at onboarding completion.

```sql
-- optional: auto-create a profiles row on signup
create function public.handle_new_user() returns trigger
language plpgsql security definer as $$
begin
  insert into public.profiles (id) values (new.id);
  return new;
end; $$;
create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();
```

---

## 7. Migration order (build it in this sequence)

1. `profiles` (+ trigger)  →  2. `trips`  →  3. `saved_places`  →  4. `documents`  →  5. `alerts`  →  6. `reviews`
7. Enable RLS + policies on all six.  8. Create `documents` Storage bucket (private).  9. Seed nothing — user data only; halal venue facts live in `/data/cities/*.json`, **not** the DB (T08).

> **MVP minimum:** only `profiles` + `trips` are required for the Week-3 Supabase milestone. `saved_places` ships with Near Me (T25 v0). `documents`/`alerts`/`reviews` are reserved schema for 🔵 v1.x — create them when their module is built, not before.

---

## 8. Review checklist
- [ ] Every user table has RLS enabled **and** a policy (verified with a second-user session).
- [ ] No secret key, service-role key, or precise live coordinate is ever client-side (`CLAUDE §8`, D-006).
- [ ] `trips.itinerary` validates against `API-SPEC §2.2` before insert.
- [ ] `documents` bucket is private; signed URLs only.
- [ ] Indexes exist for the "My Trips" list and the document-expiry scan.

*End of document — TravellyAI-Database-Schema-v1.0.md. Schema mirrors API-SPEC §7; amend both together and log in DECISIONS.md.*
