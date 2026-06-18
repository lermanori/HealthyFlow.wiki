# HealthyFlow

Personal productivity / habit tracker. Users capture items they want to do — one-shot tasks, recurring habits, groceries, meals, workouts — and the app helps them schedule, complete, and roll them over day to day.

## Stack

- **Frontend**: React 18 + Vite, TypeScript, Tailwind CSS — deployed on Netlify
- **Backend**: Express + TypeScript — deployed on Railway
- **Database**: Supabase (Postgres)
- **AI**: OpenAI API, server-keyed only

## Key links

| Resource | URL |
|---|---|
| GitHub Issues | https://github.com/lermanori/HealthyFlow/issues |
| Kanban board | https://github.com/users/lermanori/projects/1/views/1 |
| Project Ledger | [[Ledger]] — auto-updated on every commit |

## For AI agents

- Read `CLAUDE.md` in the repo root before starting any session — it contains architecture decisions, AI harness rules, and the agent commit workflow.
- Read `CONTEXT.md` for canonical domain vocabulary (Item, Task, Habit, Rollover, parse-tasks, BYOK, etc.).
- Check the kanban board for current task state before acting. Issues are the source of truth for what's in progress.

## Architecture at a glance

- **Deep modules** — business logic in `openai.ts` and `rollover.ts`; add to existing files rather than creating new ones.
- **Zod as single source of truth** — all types derived from Zod schemas via `z.infer<>`.
- **Virtual-first habit instances** — synthesized at query time; written to DB only on completion.
- **Thin routes** — handlers validate (Zod) → call service → return result. No business logic in route files.