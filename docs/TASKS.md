# CLR - Task board

Maintained by the **lead** (Claude Code). Rules: `docs/SPEC.md` section 18.
Only the current phase is broken into tasks. The lead adds the next phase's tasks when the current one is done.

Statuses: `todo` | `in_progress` | `review` | `done` | `blocked`
Owners: `lead` (Claude Code) | `antigravity` | `owner` (Roy)

---

## Current phase: 1 - Feasibility test (no production code)

Goal and go criteria: `docs/SPEC.md` section 13, Phase 1.

### 1.1 Golden set of 15 links
- **Owner:** owner + lead
- **Status:** todo
- **Scope:** `docs/feasibility.md`
- **Depends on:** -
- **Acceptance:** 15 links, each with its expected items written down before testing: at least 5 Hebrew, at least 5 multi-place reels, at least 3 recipes (reel and website), covering Instagram, TikTok and YouTube. Prefer links the owner really saved.
- **Branch / PR:** `lead/1.1-golden-set` / -

### 1.2 Supadata free-tier allowance
- **Owner:** owner
- **Status:** todo
- **Scope:** -
- **Depends on:** -
- **Acceptance:** the monthly credits on the free plan and the credit cost of `metadata`, `transcript`, `extract` and `scrape` are written in `docs/feasibility.md` (answers SPEC open question Q1).
- **Branch / PR:** -

### 1.3 Run the golden set
- **Owner:** lead
- **Status:** todo
- **Scope:** `docs/feasibility.md`, `backend/tests/fixtures/`
- **Depends on:** 1.1, 1.2
- **Acceptance:** for every link: items extracted vs expected, whether `extract` was needed, latency, credits used, failures. Raw provider responses saved as JSON fixtures (no secrets, no tokens in URLs).
- **Branch / PR:** `lead/1.3-run-golden-set` / -

### 1.4 Go / no-go
- **Owner:** lead, decision by owner
- **Status:** todo
- **Scope:** `docs/feasibility.md`, `docs/SPEC.md`
- **Depends on:** 1.3
- **Acceptance:** results measured against the Phase 1 go criteria. If they pass: SPEC moves to v1.0 and the lead writes the Phase 2 tasks here. If they fail: a written proposal for what changes.
- **Branch / PR:** `lead/1.4-go-no-go` / -

Antigravity has no tasks in Phase 1. Its first tasks arrive with Phase 2 or Phase 6, depending on the split the lead writes.

---

## Done

(none yet)
