# CLR - Task board

Maintained by the **lead** (Claude Code). Rules: `docs/SPEC.md` section 18. Model choice: section 18.1a.
Only the current phase is broken into tasks. The lead adds the next phase's tasks when the current one is done.

Statuses: `todo` | `in_progress` | `review` | `done` | `blocked`
Owners: `lead` (Claude Code) | `antigravity` | `owner` (Roy)
Models: `opus` | `sonnet` (Claude Code), `neon` | `hydrogen` (Antigravity, Gemini 4)

---

## Current phase: 1 - Feasibility test (no production code)

Goal and go criteria: `docs/SPEC.md` section 13, Phase 1. Results: `docs/feasibility.md`.

### 1.4 Go / no-go
- **Owner:** lead, decision by owner
- **Model:** opus
- **Status:** blocked (waiting for the owner)
- **Scope:** `docs/feasibility.md`, `docs/SPEC.md`
- **Depends on:** 1.3 (done), 1.5
- **Question for the owner:** accuracy passes (11/11 places, 6/6 Hebrew, 2/2 recipes). The budget criterion fails at $0: the free plan covers about 20 video links a month, not 60. Choose option a, b or c in `docs/feasibility.md` section 4 (c only if task 1.5 confirms it), and say roughly how many videos the family saves a month.
- **Acceptance:** the owner's choice is written in SPEC sections 2 and 7.4, the go criterion is updated to match, SPEC moves to v1.0, and the lead writes the Phase 2 tasks here.
- **Branch / PR:** `lead/1.4-go-no-go` / -

### 1.5 Test the free path (option c)
- **Owner:** lead, keys from owner
- **Model:** opus
- **Status:** blocked (needs a free Apify account token and a Gemini API key, both entered through the secure credential form, never in chat)
- **Scope:** `docs/feasibility.md`, `backend/tests/fixtures/`
- **Depends on:** -
- **Do:** run the same 6 links through Apify (caption + video) and Gemini free tier (understanding), and compare names, latency and cost with the Supadata results. Note which steps need a host the sandbox cannot reach (Instagram/TikTok CDNs) and leave `yt-dlp` for a Render test in Phase 5.
- **Acceptance:** per-link table like section 2, and a clear yes / no on whether option c meets the go criteria at $0.
- **Branch / PR:** this PR or `lead/1.5-free-path` / -

---

## Early start (independent of the go / no-go)

### 6.0 i18n infrastructure (he default, RTL) on the kept components
- **Owner:** antigravity
- **Model:** hydrogen (switch to neon with Orchestrator if it gets stuck)
- **Status:** todo
- **Why now:** it does not depend on the backend or on the go / no-go, and every later screen needs it (SPEC C3).
- **Scope:** `package.json`, `package-lock.json`, `index.html`, `src/main.tsx`, new `src/lib/i18n.ts`, new `src/locales/he.json` and `src/locales/en.json`, new `src/components/LanguageToggle.tsx`, `src/components/AuthScreen.tsx`, `src/components/TelegramConnectOverlay.tsx`. Nothing else. In particular **do not touch `src/App.tsx`**: it is rewritten in Phase 6 (SPEC 9.1), so translating it now is wasted work.
- **Depends on:** -
- **Do:**
  1. Add `react-i18next` + `i18next`. Initialise them in `src/lib/i18n.ts` with `he` as the default and fallback language, imported once in `src/main.tsx`.
  2. On every language change, set `document.documentElement.lang` and `dir` (`rtl` for he, `ltr` for en). `index.html` starts as `lang="he" dir="rtl"`.
  3. Store the chosen language in `localStorage` (key `clr.lang`). The per-user DB setting (SPEC 11.1) comes later from the lead, so do not add a table.
  4. `LanguageToggle`: a small he / en switch. Render it on `AuthScreen` only for now.
  5. Move every user-facing string in `AuthScreen` and `TelegramConnectOverlay` into `he.json` and `en.json`. Write the Hebrew as natural, everyday Hebrew, not a word-for-word translation.
  6. In those two components replace physical Tailwind classes (`ml-*`, `mr-*`, `pl-*`, `pr-*`, `left-*`, `right-*`, `text-left`, `text-right`) with logical ones (`ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`, `text-start`, `text-end`).
- **Acceptance:**
  - `npm run lint` and `npm run build` pass.
  - With `he`: the page is RTL, all text in both components is Hebrew, and nothing is mirrored wrongly (icons, close buttons, the QR / link area).
  - With `en`: same, LTR and English.
  - The choice survives a page reload.
  - No user-facing string is left hardcoded in the two components.
  - PR has 4 screenshots: AuthScreen and TelegramConnectOverlay, each in he and en.
  - No em dashes in strings. `src/lib/supabase.ts` untouched.
- **Branch / PR:** `ag/6.0-i18n-infra` / -

---

## Done

### 1.1 Golden set
- **Owner:** owner + lead. **Model:** opus. **Status:** done
- Owner reduced the set to one link per type (6 links instead of 15) to save credits. Links and expected items: `docs/feasibility.md` section 2.

### 1.2 Supadata free-tier allowance
- **Owner:** lead (owner asked the lead to check). **Model:** sonnet. **Status:** done
- 100 credits/month, 1 request/second, credit costs per call: `docs/feasibility.md` section 1.

### 1.3 Run the golden set
- **Owner:** lead. **Model:** opus. **Status:** done
- Results, findings and the budget analysis: `docs/feasibility.md`. Fixtures: `backend/tests/fixtures/supadata/`.
