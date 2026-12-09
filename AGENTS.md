# AGENTS.md - instructions for coding agents other than the lead

This repository is built by a two-agent team: **Claude Code is the lead, you (e.g. Antigravity) are the implementer.**

Before doing anything:
1. Read `CLAUDE.md`: project facts, conventions, gotchas and Supabase rules. They apply to you too.
2. Read `docs/SPEC.md`, especially section 2 (hard constraints) and section 18 (team workflow).
3. Open `docs/TASKS.md` and work **only** on a task whose owner is `antigravity` and that the owner (Roy) asked you to do.

Rules that are easy to break:
- Stay inside the task's **scope**. If you need another file, stop and write the question in the task.
- One task = one branch (`ag/<task-id>-<slug>`) = one pull request. Branch from the latest `main`.
- Do not edit `docs/SPEC.md`. Propose changes in your PR description.
- Delete the old code your task replaces, in the same PR (SPEC 9.3).
- UI work: check it in the browser in Hebrew (RTL) and English (LTR), and attach screenshots of both to the PR.
- Never commit secrets. Never switch `src/lib/supabase.ts` to read the anon key from env (see `CLAUDE.md`).
- No em dashes in user-facing text or docs.
- Your PR is reviewed by the lead before the owner merges it. Fix review comments on the same branch.
- Use the model the task names (`neon` or `hydrogen`, SPEC 18.1a). If a `hydrogen` task gets stuck, run it with Orchestrator (Neon plans, Hydrogen executes) and say so in the PR.
