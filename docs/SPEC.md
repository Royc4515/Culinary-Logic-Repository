# CLR - Product & Technical Specification

**Status:** v0.9 draft. It becomes v1.0 only after Phase 1 (feasibility test) passes, because the whole ingestion design rests on a 2-reel test so far.
**Audience:** coding agents (Claude Code, Antigravity) and the owner. Written to be built phase by phase.
**Visual companion:** the planning whiteboard (pages 1-7) shows the same flows as diagrams. When the board and this file disagree, this file wins.

---

## 0. How to use this document (for coding agents)

1. Read `CLAUDE.md` first. Its conventions, gotchas and Supabase rules apply to everything here.
2. Two agents build this as a team: **Claude Code is the lead, Antigravity is the implementer.** Read section 18 before taking any task. Work only on tasks assigned to you in `docs/TASKS.md`.
3. Build **one phase at a time** (section 13). Do not start a phase before the previous phase's acceptance criteria pass.
4. Every phase ends with: tests passing, `npm run lint` and `npm run build` passing, `python3 -m py_compile` passing, the old code it replaces deleted (section 9.3), and this file updated if a decision changed.
5. Anything marked **[OPEN]** is undecided. Do not invent an answer: implement the stated default and leave it configurable.
6. Hard constraints in section 2 are not negotiable. If a task seems to require breaking one, stop and ask.

---

## 1. Product summary

### 1.1 The problem
Food inspiration is scattered and unsearchable. A saved Instagram reel titled "4 kosher restaurants in Tel Aviv" usually has **no restaurant names in its caption** (they appear only as on-screen text), no address, no map, and cannot be searched or filtered later. Links from friends, recipe sites and voice notes are lost the same way.

### 1.2 The product
A shared food library for the owner, family and friends.
- **Capture:** forward anything (reel, link, text, voice note, photo) and within about a minute it becomes a structured item: name, address, map pin, dishes, kosher info, tags.
- **Retrieve:** find the right item at the moment of need. V1 nails two moments:
  - **"I'm out and hungry"** - what did I save near me that is open now and kosher.
  - **"What do I cook"** - saved recipes filtered by meat / dairy / parve and macros (low-carb).
- **Share:** lists can be shared and followed. You follow a **list**, never a person.

### 1.3 Users
The owner, family and friends. Small scale (tens of users, not thousands). No monetization.

### 1.4 Item types
| Type | V1 | Notes |
|---|---|---|
| `PLACE` | Yes | Restaurants, cafes, bars, food stands |
| `RECIPE` | Yes | |
| `GEAR` | **Hidden** | Existing rows stay in the DB. The UI and the LLM stop producing or showing GEAR. Do not delete data. |

### 1.5 Non-goals for V1
WhatsApp bot, native mobile apps, public social feed, recommendations engine, monetization, following a person (following all of someone's public lists covers it), push notifications.

---

## 2. Hard constraints

| # | Constraint | Consequence for the build |
|---|---|---|
| C1 | **$0/month running cost** beyond the owner's existing Claude API credits | Free tiers only (Render free, Supabase free, Supadata free, Google Maps free usage). Every paid external call goes through the **budget guard** (7.4). Google Cloud quotas must be capped so the Maps APIs can never bill. |
| C2 | **Kosher info is never presented as verified** | Every kosher field stores its source and date and the UI always shows them, e.g. "per reel, Apr 2026". There is no "verified" badge. |
| C3 | **Bilingual UI: Hebrew (default, RTL) + English (LTR)** | i18n and direction support from the first UI change, not a later pass. No hardcoded user-facing strings. |
| C4 | Secrets only via env vars | See section 12. Never in code, chat, logs or the frontend bundle. |
| C5 | Schema changes only via numbered migrations in `backend/migrations/` | Next number is `005`. Never ad-hoc SQL on the live project. |
| C6 | `server.ts` stays a frontend host only | All server logic lives in `backend/`. |
| C7 | No em dashes in user-facing text or docs | Use a plain hyphen. |

Free-tier side effects to design around:
- **Render free** spins down after about 15 minutes idle. The first request after that waits on a cold start (roughly 50 seconds). The webhook must tolerate it (Telegram retries) and the ack design (6.1) must keep duplicates harmless.
- **Supabase free** pauses a project after a period of inactivity. Document it in the README. Do not build around it.

---

## 3. Accounts, identity and roles

- **Sign-in:** Google OAuth via Supabase Auth (already implemented in `src/components/AuthScreen.tsx`).
- **Telegram link:** existing flow (`/api/link/start` creates a 5-minute token, the deep link `/start link_<token>` binds the chat to the account in `telegram_links`). Unchanged.
- **Personal library:** every user gets one default list named "My library" ("הספרייה שלי") that is created automatically on first sign-in. It is private and cannot be deleted.
- **List roles:**

| Role | Can view | Can add/remove items | Can rename/delete list, manage members |
|---|---|---|---|
| `owner` | Yes | Yes | Yes |
| `editor` | Yes | Yes | No |
| `follower` | Yes | No | No |

---

## 4. Capture channels

| Channel | V1 | How it works |
|---|---|---|
| Telegram bot | Yes | Existing bot. Accepts URL, text, voice, photo, and forwarded messages (caption + link are merged). |
| Web paste | Yes | A "paste a link" box in the web app, available once the app is installed as a PWA. Calls `POST /api/ingest` with the user's Supabase JWT. |
| Android share | Yes | PWA `share_target` in the manifest, which posts to the same ingest path. |
| iPhone share | Yes | An **iOS Shortcut** in the share sheet that posts the shared URL to `POST /api/ingest` with a personal **ingest token** (an iPhone web app cannot be a share target). The token is created and revoked in the web app settings. |
| WhatsApp | **No** | Optional Phase 8, only if family does not adopt the other channels. It needs a Meta business account and a dedicated number. |

Every channel creates the same `ingest_jobs` row (6.1). The only difference is where the preview is shown: Telegram channels get a Telegram preview, and web and Shortcut jobs get an in-app "pending" card.

---

## 5. Retrieval and app screens (V1)

All screens: Hebrew RTL by default, English LTR via a language switch. Item content (names, dishes) stays in its source language. Generated descriptions use the user's language setting (11.2).

### 5.1 Nearby ("I'm out and hungry")
- A map centred on the browser geolocation, with a list of items sorted by distance underneath.
- Filters: **open now**, **kosher** (kosher_status = kosher), **meat / dairy / parve**, **list** (default: all my lists + followed lists), **tried / not tried**.
- Card: name, distance, kosher status + certificate (if known) + meal type, "open until HH:MM", source line ("per reel, Apr 2026"), list name.
- Geolocation denied: fall back to a city picker. Never block the screen.
- **Acceptance:** with 20 seeded places, toggling "open now" + "kosher" filters correctly at a mocked time and location. Distance sort is correct. Works in he/RTL and en/LTR.

### 5.2 Cook ("What do I cook")
- A list of recipes with filters: **meat / dairy / parve**, **low-carb** (net carbs per serving at or below a threshold, default 15 g, configurable), **high-protein** (at or above 25 g per serving, configurable), max total time.
- Card: title, image, kosher category, time, macros with an explicit "estimate" label.
- **Acceptance:** filter combinations return the right seeded recipes, and macros are always labelled as estimates.

### 5.3 Lists
- My lists, lists shared with me (editor), followed lists.
- A **"new" badge** on a followed list when it has items added since my last visit (in-app only, no messages; see 10.4).
- Create a list, rename it, delete it (owner only), share it (10.2).

### 5.4 Item detail
- All fields, photos, map link, source URL, kosher block with source and date, tried / not tried toggle, which lists it is in, add to / remove from list, edit fields manually (kosher fields included), delete (if the user can).

### 5.5 Pending items
- Previews awaiting confirmation from non-Telegram channels: Save all / choose items / choose list / discard.

### 5.6 Existing gallery and map
- Keep them working during migration. The Gallery becomes the "All items" view. GEAR is filtered out.

---

## 6. Ingestion pipeline

```
capture -> webhook/API (ack fast) -> ingest_jobs (queued)
       -> worker: route by input -> adapter collects evidence
       -> evidence bundle -> LLM extraction (0..N items)
       -> verification (Google Places per PLACE) -> dedupe
       -> preview (Telegram or in-app) -> user confirms -> save to list(s)
```

### 6.1 Receive and ack
- `/api/webhook` (Telegram): verify `X-Telegram-Bot-Api-Secret-Token` (existing), then **dedupe on `update_id`** (unique column on `ingest_jobs`), insert the job, and return 200 **immediately** (target under 1 second of work). Commands (`/list`, `/undo`, `/help`, link tokens) and button callbacks stay synchronous because they are fast.
- `/api/ingest` (web, PWA share, iOS Shortcut): authenticate with the Supabase JWT or a personal ingest token, insert the job, return `{job_id}`.
- The user immediately sees "Got it, analysing..." (Telegram message, or a pending card in-app).

### 6.2 Worker
- In-process background worker in the existing gunicorn service (a thread pool, size 2). It claims jobs with `UPDATE ... SET status='running', locked_at=now() WHERE id = (SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1)`.
- On boot, and every 60 seconds, it requeues jobs with `status='running'` and `locked_at` older than 5 minutes (a crash or a spin-down mid-job).
- Job states: `queued -> running -> awaiting_confirmation -> done`, or `failed` (with `error` text), or `needs_user_input` (6.7).
- Max 2 retries per job with backoff. A job never runs past 3 minutes in total.
- Supadata calls go through one process-wide lock with at least 1 second between calls: the free plan allows 1 request per second and parallel calls fail with HTTP 429 (measured in Phase 1).
- Progress messages edit the same Telegram message (existing `progress()` pattern).

### 6.3 Router and adapters

| Input | Detection | Adapter steps | Fallbacks |
|---|---|---|---|
| Social video (Instagram reel, TikTok, YouTube Shorts/video, Facebook, X) | URL host + Supadata metadata `type=video` | 1. Supadata `metadata`. 2. LLM quick pass (6.4) on the caption/description. 3. Only if names are still missing, Supadata `transcript`, then the LLM pass again. 4. Only if still incomplete, Supadata `extract` (async job, poll every 5 seconds, timeout 120 seconds). Calls are serial (6.2). | metadata fails: Microlink caption + LLM vision on the thumbnail. transcript fails: continue without it. extract fails or the budget is exhausted: continue with what exists, lower confidence. |
| Social image post / carousel | Supadata metadata `type` not video | Supadata `metadata` (caption + image URLs), then LLM vision on up to 4 images | Microlink |
| Maps / delivery link (Google Maps, maps.app.goo.gl, Wolt) | URL host | Parse a place id or name from the URL, then a Google Places details/search call | Existing scrape |
| Web page (recipe, article) | Any other URL | Supadata `scrape` (markdown). Look for schema.org `Recipe` JSON-LD first, since it gives exact quantities. | Microlink, then BeautifulSoup (existing code) |
| Free text | No URL | The text itself | - |
| Voice note | Telegram `voice` | Groq Whisper transcription (Hebrew supported) | Gemini audio transcription |
| Photo | Telegram `photo` | LLM vision (Claude) on the largest size + caption | Gemini vision, then Groq vision |

Never send Telegram file URLs to third parties: they embed the bot token. Download the bytes and send bytes.

### 6.4 The "is extract needed?" decision (video only)
After each cheap step (metadata, then transcript), run a cheap LLM pass that returns `{"candidates": [...], "complete": bool, "reason": str}`. Run Supadata `extract` only if `complete` is false **and** the budget guard allows it. `complete` must be false when the caption implies N items ("4 restaurants") but fewer than N names were found.

Evidence from Phase 1 (`docs/feasibility.md`): 3 of 5 videos needed `extract` (names only on screen, or no speech at all). A YouTube description held the whole recipe, so the transcript was wasted there: that is why metadata runs alone first. Hebrew AI transcripts found names but misspelled 4 of 5, so transcript-only names always go through Places verification (6.7), and the extraction prompt says transcript spellings are phonetic.

### 6.5 Evidence bundle
A single normalized object passed to the LLM:
```json
{
  "source_url": "...", "platform": "instagram|tiktok|youtube|web|telegram",
  "user_note": "text the user typed alongside the link",
  "caption": "...", "author": "...", "transcript": "...",
  "on_screen": {"...": "Supadata extract output"},
  "page_markdown": "...", "schema_org_recipe": {},
  "image_descriptions": ["..."], "created_at": "..."
}
```
Every field is optional. The bundle is stored on the job row (`evidence` jsonb) for debugging and re-runs.

### 6.6 Extraction output (LLM)
- Returns `{"items": [ ... ]}` with **0..N** items. Each item is either a PLACE or a RECIPE per the schemas in 8.3. The LLM never outputs GEAR.
- **Never invent facts.** Unknown values are null or empty. Kosher status defaults to `unknown` unless the evidence states it. `kosher_source` names where it came from.
- Macros for recipes are computed from ingredients and always carry `confidence: "estimate" | "rough"` ("rough" when quantities are missing).

### 6.7 Verification, dedupe and zero results
- **Google Places runs after the LLM, once per PLACE candidate** (fixes the current bug where Places runs before the LLM on the page title). Query = name + city hint. If the top result's name similarity is below a threshold, keep the LLM data and mark `place_match = "unverified"`.
- Places overrides address, coordinates, opening hours, phone, website, rating and photos. The LLM keeps the prose.
- **Dedupe:** PLACE by Google `place_id` (or normalized name + city when there is no id). RECIPE by normalized `original_url`, else title similarity. A duplicate is shown in the preview as "already in <list>", unchecked by default.
- **Zero confident items:** the job goes to `needs_user_input`, and the bot asks "What's the name of the place?". The reply is added to the evidence and the job re-runs once.

### 6.8 Preview and confirm
- Telegram preview lists every item with a checkbox state, a target list selector (default "My library") and buttons: **Save all / Choose / Change list / Discard**.
- Several previews may be pending per chat at the same time. This **replaces** the current "keep only the latest preview per chat" behaviour in `create_pending_item`.
- Unconfirmed previews expire after 7 days (a cleanup at worker boot and once a day).
- After saving, each item gets a "Remove" button (existing behaviour).

---

## 7. AI and external providers

### 7.1 Provider matrix

| Task | Primary | Fallback 1 | Fallback 2 | Env vars |
|---|---|---|---|---|
| Social video understanding | Supadata `extract` | Supadata `transcript` + `metadata` -> Claude | Claude vision on thumbnail | `SUPADATA_API_KEY` |
| Post caption / metadata | Supadata `metadata` | Microlink | BeautifulSoup | `SUPADATA_API_KEY` |
| Web page content | Supadata `scrape` | Microlink | BeautifulSoup | `SUPADATA_API_KEY` |
| Structured extraction (JSON) | Claude | Gemini | Groq | `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `GROQ_API_KEY` |
| Image understanding | Claude | Gemini | Groq vision | same |
| Voice transcription | Groq Whisper | Gemini audio | - | `GROQ_API_KEY`, `GEMINI_API_KEY` |
| Place verification, map | Google Places (New) | Geocoding | - | `MAPS_API_KEY` |

Model names are **configuration, not code**: `ANTHROPIC_MODEL`, `GEMINI_MODEL`, `GROQ_TEXT_MODELS`, `GROQ_VISION_MODELS`. Default Claude model: the current Sonnet-class model. Keep the existing Groq fallback-chain and model-discovery behaviour.

### 7.2 LLM router
- One module (`backend/clr/llm/`) with an interface `complete_json(system, user, schema, images=None) -> dict` that tries providers in order and records the provider used and the last error on the job.
- Use each provider's structured-output / JSON mode, and validate the result against the JSON schema. On a validation failure, retry once with the validation error appended, then fall back to the next provider.

### 7.3 Prompts
- One extraction prompt that returns an array, with few-shot examples for: a reel with several places, a single-place caption, a recipe page with JSON-LD, a Hebrew voice note, and a menu photo.
- Prompts live in `backend/clr/llm/prompts.py`. Remove the GEAR example.

### 7.4 Budget guard (required by C1)
- Table `provider_usage(provider, period_month, calls, units)`.
- Before every paid call, check the monthly cap from env (`SUPADATA_MONTHLY_CAP`, `MAPS_MONTHLY_CAP`, `ANTHROPIC_MONTHLY_USD_CAP`). At 80% of a cap, `extract` is skipped (6.4 falls back). At 100%, that provider is disabled until the month rolls over, and the bot says so plainly.
- Also set a hard quota in the Google Cloud console so the Maps APIs cannot bill. Document the steps in the README.
- Supadata free plan (measured in Phase 1): 100 credits/month, no rollover. Costs: `metadata` 1, native `transcript` 1, AI `transcript` 2 per minute, `extract` 5 per minute (min 5), `scrape` 1. Default `SUPADATA_MONTHLY_CAP=100`, so `extract` stops at 80 credits. That is about 20 video links a month; see `docs/feasibility.md` section 4.
- `extract` may infer kosher status from the video's theme. Such values are stored with `kosher_source='video_inferred'` and shown as unverified (C2).

---

## 8. Data model

All changes go in migrations `005+`. Existing rows must survive every migration.

### 8.1 New tables (sketch, final SQL in migrations)

```sql
-- 005_lists.sql
create table lists (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null references auth.users(id) on delete cascade,
  name text not null,
  is_default boolean not null default false,      -- "My library", one per user
  created_at timestamptz not null default now()
);
create unique index one_default_list_per_user on lists(owner_id) where is_default;

create type list_role as enum ('owner','editor','follower');
create table list_members (
  list_id uuid references lists(id) on delete cascade,
  user_id uuid references auth.users(id) on delete cascade,
  role list_role not null,
  last_seen_at timestamptz not null default now(), -- drives the in-app "new" badge
  primary key (list_id, user_id)
);

create table list_items (
  list_id uuid references lists(id) on delete cascade,
  item_id uuid references culinary_items(id) on delete cascade,
  added_by uuid references auth.users(id),
  added_at timestamptz not null default now(),
  primary key (list_id, item_id)
);

create table list_invites (
  token text primary key,                          -- random, unguessable
  list_id uuid references lists(id) on delete cascade,
  role list_role not null check (role in ('editor','follower')),
  created_by uuid references auth.users(id),
  expires_at timestamptz,                          -- null = no expiry
  revoked boolean not null default false
);

-- 006_ingest_jobs.sql
create table ingest_jobs (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  channel text not null,          -- telegram | web | share | shortcut
  telegram_update_id bigint unique,
  telegram_chat_id bigint, progress_message_id bigint,
  input jsonb not null,           -- raw text/url/file ids
  evidence jsonb, result jsonb,
  status text not null default 'queued',
  attempts int not null default 0, error text, provider_log jsonb,
  locked_at timestamptz,
  created_at timestamptz not null default now(), updated_at timestamptz not null default now()
);

-- 007_ingest_tokens.sql  (iOS Shortcut / API)
create table ingest_tokens (
  token_hash text primary key, user_id uuid not null references auth.users(id) on delete cascade,
  label text, created_at timestamptz default now(), revoked boolean default false
);

-- 008_provider_usage.sql
create table provider_usage (
  provider text, period_month date, calls int default 0, units numeric default 0,
  primary key (provider, period_month)
);
```

`ingest_jobs`, `ingest_tokens`, `provider_usage` and `list_invites`: RLS enabled with **no client policies** (service-role only), like `pending_items`.

### 8.2 Changes to `culinary_items`
- Keep `user_id` as the **creator**. Visibility moves to list membership.
- New columns:

| Column | Type | Applies to |
|---|---|---|
| `kosher_status` | enum `kosher`, `not_kosher`, `unknown` (default `unknown`) | PLACE |
| `kosher_cert` | text, nullable (e.g. Rabbanut, Mehadrin, Badatz; only when easy to find) | PLACE |
| `meal_type` | enum `meat`, `dairy`, `parve`, nullable | PLACE and RECIPE |
| `kosher_source` | text (e.g. "instagram reel", "video_inferred", "google", "user") | PLACE |
| `kosher_source_date` | date | PLACE |
| `google_place_id` | text, nullable, indexed | PLACE |
| `opening_hours` | jsonb (Google `periods`) | PLACE |
| `macros` | jsonb `{per:"serving", kcal, protein_g, carbs_g, net_carbs_g, fat_g, confidence}` | RECIPE |
| `source_job_id` | uuid, nullable | both |

- **Backfill migration:** create a default list for every existing user, insert every existing item into its creator's default list, and set `kosher_status='unknown'`. GEAR rows stay untouched and are hidden by the UI.

### 8.3 RLS (replace the per-user policies from migration 003)
- `culinary_items` SELECT: allowed if the user is a member (any role) of a list containing the item, or is the creator.
- INSERT: creator = `auth.uid()`.
- UPDATE/DELETE: the creator, or an `owner`/`editor` of a list containing the item. Removing from a list deletes the `list_items` row, not the item.
- `lists` / `list_members` / `list_items`: membership-based policies matching the role table in section 3.
- Write RLS tests (SQL or supabase-js against a local stack) for every role before shipping Phase 7.

### 8.4 Extraction JSON schemas
Define them as JSON Schema files in `backend/clr/schemas/place.json` and `recipe.json`. They are the single source for LLM validation and DB mapping. PLACE required: `title`, `kosher_status`. RECIPE required: `title`. Everything else optional.

---

## 9. Code structure: same repository, rewritten code

### 9.1 Decision
The rebuild happens **in this repository**, not a new one. Most of the code is rewritten (about 90% of lines change), but the wiring around it stays: the Supabase project and its data, Google OAuth, the Vercel project, the Render service and its env vars, the Telegram bot and its webhook secret. That wiring is what broke this project before (see the Gotchas in `CLAUDE.md`), and recreating it gains nothing.

| Today | Lines | Fate |
|---|---|---|
| `backend/app.py`, `backend/prompts.py` | 1,428 | **Rewritten** into `backend/clr/` (9.2) |
| `src/App.tsx`, `src/data/mockData.ts` | 799 | **Rewritten**: one screen becomes routed screens (9.2) |
| `ItemCard`, `MapView`, `ItemDetailModal`, `AddManualItemModal` | 1,230 | **Heavy rewrite** using the old file as reference: i18n, RTL, kosher fields, no GEAR |
| `AuthScreen`, `TelegramConnectOverlay`, `lib/supabase.ts`, `set_webhook.py` | 325 | **Kept**, with i18n strings added to the two components |
| `backend/migrations/002-004` | - | **Kept**. New schema work starts at `005`. |

### 9.2 Target layout

Backend:
```
backend/
  app.py                 # Flask app factory + route registration only (gunicorn entry stays app:app)
  clr/
    config.py            # env loading, caps, model names
    db.py                # Supabase client, small typed helpers
    telegram/            # api client, webhook handler, commands, callbacks, messages (he/en)
    jobs/                # queue (claim/requeue), worker loop, job state machine
    ingest/              # router + one adapter per input type (section 6.3)
    llm/                 # router, providers (anthropic, gemini, groq), prompts
    enrich/              # google places, geocode, dedupe
    budget.py            # provider_usage guard
    api/                 # /api/ingest, /api/link/start, invites, tokens
  migrations/
  tests/                 # pytest, fixtures/ with recorded provider responses
```
- Keep the existing behaviour of `/`, `/api/link/start`, `/api/webhook` and the `set_webhook.py` CLI.
- Keep the `don't touch` comments and the security fixes from PRs #43 and #44 (webhook secret, no `/api/setup`, debug gated).

Frontend:
```
src/
  main.tsx
  app/                   # router, providers (auth, i18n, query), layout with he/en direction
  screens/               # Nearby, Cook, Lists, ListDetail, ItemDetail, Pending, Settings, Join, SharedItem
  components/            # shared UI: ItemCard, MapView, filters, KosherBadge, MacrosBadge, ...
  features/              # data hooks per domain: items, lists, invites, ingest, settings
  lib/
    supabase.ts          # kept as is - see the CLAUDE.md gotcha, do not switch it back to env
    api.ts               # calls to the Flask backend
    geo.ts               # geolocation, distance, "open now"
  locales/he.json, en.json
  types/                 # CulinaryItem, List, Member... (replaces src/data/mockData.ts)
```
Use a router (React Router or equivalent) so each screen has a URL, because invite links (`/join/<token>`) and shared items need deep links.

### 9.3 Replace, then delete
- **Each phase deletes the old code it replaces in the same PR.** Never keep an old and a new version side by side, and never leave dead code "for reference": git history is the reference.
- Until its replacement lands, old code keeps working. For example, the current gallery stays live until Phase 6 ships the new screens.
- Why this matters: two agents work in this repo. Leftover old code is the most likely way for one of them to build on the wrong version.

---

## 10. Sharing

### 10.1 Rules
- You follow a **list**, not a person.
- Lists are private by default. Sharing happens only through invite links created by the owner.

### 10.2 Invite flow
1. The owner taps Share on a list and picks a role: **follow** (view) or **edit**.
2. The backend creates a `list_invites` token and returns a link: `https://<app>/join/<token>`.
3. The recipient opens it, signs in with Google if needed, and sees the list name + owner + role, then taps Join. That creates a `list_members` row.
4. The owner can revoke the invite (later joins fail) and remove members.

### 10.3 Single item share
"Share item" creates a read-only public link served by the backend (`/api/share/item/<token>`), which returns sanitized fields only (no user ids). The web app renders it without sign-in. No account is needed to view.

### 10.4 In-app "new" indicator (no messages)
A followed list shows a badge when `max(list_items.added_at) > list_members.last_seen_at`. Opening the list updates `last_seen_at`. No Telegram messages, no push.

---

## 11. Internationalization

### 11.1 Web app
- Languages `he` (default) and `en`. Use `react-i18next` (or an equivalent small library). Every user-facing string lives in `src/locales/{he,en}.json`.
- Set `<html lang dir>` from the active language. Use CSS logical properties (Tailwind `ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`), never left/right. Check the map, modals and masonry grid in both directions.
- The language preference is stored per user (`user_settings` table or auth metadata) and defaults to `he`.

### 11.2 Bot and generated content
- Bot messages in he/en, chosen from the user's saved preference, else Telegram `language_code`, else `he`.
- LLM-generated prose (`description`, `short_description`) is written in the user's language. Proper names, dish names and quotes keep their original language.

---

## 12. Configuration and secrets

| Var | Where | Notes |
|---|---|---|
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Render / `.env` | Service role never reaches the frontend |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_BOT_USERNAME`, `TELEGRAM_WEBHOOK_SECRET` | Render / `.env` | existing |
| `ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL` | Render / `.env` | new primary LLM |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Render / `.env` | fallback |
| `GROQ_API_KEY`, `GROQ_TEXT_MODELS`, `GROQ_VISION_MODELS` | Render / `.env` | voice + last fallback |
| `SUPADATA_API_KEY` | Render / `.env` | new |
| `MAPS_API_KEY` | Render / `.env` | backend Places |
| `LLM_PROVIDER_ORDER` | Render / `.env` | default `anthropic,gemini,groq` |
| `SUPADATA_MONTHLY_CAP`, `MAPS_MONTHLY_CAP`, `ANTHROPIC_MONTHLY_USD_CAP` | Render / `.env` | budget guard |
| `GOOGLE_MAPS_PLATFORM_KEY` | Vercel | frontend map (existing). Add to `.env.example`. |

- Add every new var to `render.yaml` (`sync: false` for secrets) and to `.env.example` in the same PR that introduces it.
- Keys are never pasted into chats or issues.

---

## 13. Delivery phases and acceptance criteria

### Phase 1 - Feasibility test (no production code)
- Run the ingestion steps (via the Supadata MCP connector or small scripts) on a **golden set of 15 links**: at least 5 Hebrew, at least 5 multi-place reels, at least 3 recipes (reel + website), across Instagram, TikTok and YouTube.
- Deliverable: `docs/feasibility.md` with, per link, the expected items, the extracted items, whether `extract` was needed, latency, credits used, and failures.
- Save the raw provider responses as test fixtures in `backend/tests/fixtures/`.
- **Go criteria:** at least 80% of expected place names extracted correctly overall and at least 70% on Hebrew links, and the monthly free credits support at least 60 links/month. If not met: stop and revise this spec.

### Phase 2 - Backend skeleton + job queue
- Package layout from section 9. `app.py` reduced to the app factory.
- Migration `006_ingest_jobs.sql`. Webhook acks in under 1 second and dedupes on `update_id`. Worker claims, retries and requeues.
- **Acceptance:** sending the same Telegram update twice creates one job. A job killed mid-run is requeued and completes. All existing commands still work. pytest covers the queue and the state machine.

### Phase 3 - Adapters + LLM router + budget guard
- All adapters and fallbacks from 6.3. LLM router with schema validation. Budget guard + `provider_usage` migration.
- **Acceptance:** the golden set from Phase 1 replays from fixtures with no network and meets the Phase 1 go criteria. Each fallback path has a test that forces the primary to fail. The guard skips `extract` at 80% of the cap. The old scrape/LLM code in `app.py` and `backend/prompts.py` is deleted.

### Phase 4 - Multi-item extraction + kosher fields + preview
- Kosher/macro columns and the backfill migration. Extraction returns 0..N items. Places after the LLM, dedupe, `needs_user_input` flow. New Telegram preview with choose and list selection. Several pending previews per chat.
- **Acceptance:** a 4-restaurant reel produces a 4-item preview, and choosing 2 saves exactly 2. Kosher fields show their source. A duplicate is flagged.

### Phase 5 - Deploy
- Render env vars, quota caps in Google Cloud, re-run `set_webhook.py`, end-to-end smoke test with a real reel.
- **Acceptance:** a real Instagram reel sent from a phone produces a correct preview in production, and a cold start does not create duplicates.

### Phase 6 - Retrieval screens + i18n
- i18n infrastructure (he default, RTL). Nearby and Cook screens (5.1, 5.2). Pending items screen. GEAR hidden.
- **Acceptance:** criteria in 5.1 and 5.2. `npm run lint` and `npm run build` pass. Every screen is reviewed in he and en. The old single-screen `App.tsx` and `src/data/mockData.ts` are deleted.

### Phase 7 - Lists and sharing
- Lists migration + RLS rewrite + RLS tests. Lists screen, invites, follow/edit roles, the "new" badge, single-item share link. PWA manifest with `share_target`. iOS Shortcut + ingest tokens + `/api/ingest`.
- **Acceptance:** RLS tests pass for owner/editor/follower/non-member. A follower cannot add items. A revoked invite fails. The badge appears and clears correctly.

### Phase 8 - WhatsApp (optional)
Only if the family does not adopt Telegram / web / share within a month of Phase 7. Needs its own spec.

---

## 14. Testing strategy
- **Backend:** pytest. Provider calls go through thin clients that can be swapped for fixture replays. The golden set is the regression suite. No test hits the network by default (use a `--live` flag for manual runs).
- **DB:** migration up-test on a local Supabase (`supabase start`) seeded with current-shape data. RLS tests per role.
- **Frontend:** `npm run lint` + `npm run build`. Add component tests for filters (Vitest) when Phase 6 lands.
- **CI:** add a GitHub Actions workflow running the above in Phase 2 (none exists today).

## 15. Observability
- `ingest_jobs` is the log: status, error, provider_log (provider, latency, fallback taken). An admin-only page or SQL view lists failed jobs from the last 7 days.
- Never log secrets, full Telegram file URLs or user tokens.

## 16. Open questions
| # | Question | Default until answered |
|---|---|---|
| Q1 | Supadata free-tier allowance | **Answered in Phase 1:** 100 credits/month, about 20 video links. Owner to choose between the options in `docs/feasibility.md` section 4 |
| Q2 | Is the Render cold start (about 50 seconds on the first message) acceptable? | Accepted (C1) |
| Q3 | Product name. "Culinary Logic Repository" does not describe the product. | Keep the name in code, revisit before sharing with family |
| Q4 | Kosher certificate granularity | Free text, only when easy to find |
| Q5 | Low-carb / high-protein thresholds | 15 g net carbs, 25 g protein per serving, user-configurable |

## 17. Evidence log
- 2026-12-08: Supadata tested on 2 Instagram reels. `metadata`: 1 of 2 succeeded. `transcript`: worked, but no restaurant name was spoken. `extract`: returned all 4 restaurant names from on-screen text on reel A, plus full restaurant, chef and 8 dishes with kosher status on reel B. `extract` latency was about 30-60 seconds (async job).
- 2026-12-09: Phase 1 smoke test on 6 links, one per type (owner reduced the set from 15). Names: 11/11 places on 4 reels, 6/6 on the Hebrew links, 2/2 recipes complete. `extract` latency 20-90 seconds. Free plan supports about 20 video links/month, below the 60 in the go criterion. Details in `docs/feasibility.md`.

---

## 18. Team workflow: Claude Code leads, Antigravity implements

The two agents never talk to each other directly. **The repository is the only channel:** `docs/TASKS.md`, branches, pull requests and review comments. Anything not written there did not happen.

### 18.1 Roles

| Role | Who | Owns | Does not |
|---|---|---|---|
| **Owner** | Roy | Product decisions, API keys, merging to `main` | - |
| **Lead** | Claude Code | This spec, `docs/TASKS.md`, splitting phases into tasks, assigning them, reviewing every PR against its acceptance criteria, answering technical questions | Merge to `main` (recommends, the owner merges) |
| **Implementer** | Antigravity | The tasks assigned to it, verifying UI in its browser, reporting blockers | Edit this spec, reassign tasks, start unassigned work, touch files outside its task's scope |

### 18.1a Models
Each side picks a model per task by difficulty. Every task in `docs/TASKS.md` names its model.

| Side | Model | Use it for |
|---|---|---|
| Claude Code | **Opus** | Planning phases, this spec, every review, security (RLS, auth, tokens, webhook), the job queue, the LLM router and prompts, the go/no-go analysis |
| Claude Code | **Sonnet** | Well-specified lead tasks: migrations that follow a given SQL sketch, adapters with a written contract, tests, fixture replays, doc updates |
| Antigravity | **Gemini 4 Neon** | Multi-file UI work that needs planning: a whole screen, a data flow, the PWA share target. Also the planner when running Orchestrator |
| Antigravity | **Gemini 4 Hydrogen** | Easy, well-specified work: i18n strings, RTL fixes, one component, styling, visual checks. With Orchestrator, Hydrogen executes and hands back to Neon if it gets stuck |

Rules: if a task fails review twice, move it up one model. A task that touches security or the database stays with Claude Code whatever its size.

Default split (the lead may change it per task):
- **Lead builds:** migrations and RLS, security-sensitive code (auth, tokens, webhook), the job queue, the LLM router and prompts, the budget guard, and the Phase 1 feasibility test.
- **Antigravity builds:** screens and components, i18n strings and RTL, PWA manifest and share target, adapters and features that have a written contract (types and function signatures given in the task), and visual checks of every UI change in he and en.

### 18.2 Task board (`docs/TASKS.md`)
- The lead writes the tasks of the current phase only, each with: id, phase, title, owner, status, **scope** (the files or folders it may change), dependencies, acceptance criteria (pointing to this spec), branch and PR.
- Statuses: `todo -> in_progress -> review -> done`, or `blocked` (with the question written in the task).
- **One owner per scope at a time.** Two open tasks never share a file. If a task needs a file outside its scope, the implementer stops and asks in the task instead of editing it.

### 18.3 Branches and pull requests
- One task = one branch = one PR. Branch names: `lead/<task-id>-<slug>` and `ag/<task-id>-<slug>`.
- Branch from the latest `main`. To catch up, merge `main` into the branch. Never rebase or force-push a branch someone else has reviewed.
- The PR description lists: task id, what changed, how it meets each acceptance criterion, what was tested (commands and results), and screenshots in he and en for UI work.
- The implementer updates its task's status in `docs/TASKS.md` in the same PR.

### 18.4 Review
- The lead reviews every implementer PR before the owner merges it. It checks: acceptance criteria met, scope respected, section 2 constraints kept, old code deleted (9.3), tests added, no secrets, no em dashes.
- Review findings are PR comments. The implementer fixes them on the same branch. "Approved, ready to merge" from the lead is a recommendation, and the owner merges.
- The lead's own PRs are reviewed by the owner. The lead may ask Antigravity for a second look at UI or behaviour in the browser.

### 18.5 Disagreements and changes
- Order of authority: the owner, then this spec, then `docs/TASKS.md`, then code comments.
- The implementer never edits this spec. If it finds the spec wrong or unclear, it writes the problem and a proposed change in its task or PR. The lead decides on technical questions and asks the owner on product questions, then updates the spec in its own PR.

### 18.6 How the lead gets activated
Claude Code works when the owner starts or messages a session, or when a subscribed PR has activity. A typical loop:
1. Owner to Claude Code: "plan Phase N". The lead writes the tasks in `docs/TASKS.md` and opens a PR. The owner merges it.
2. Owner to Antigravity: "do task N.x from docs/TASKS.md". Antigravity opens a PR.
3. Owner to Claude Code: "review PR #M". The lead reviews and either requests changes or recommends merging.
4. When every task in the phase is done, the lead checks the phase acceptance criteria and updates this spec.
