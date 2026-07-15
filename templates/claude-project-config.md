# CLAUDE.md / AGENTS.md starter template

> Copy the block below into your repo root as `CLAUDE.md` (Claude Code) or `AGENTS.md` (other agents), fill it in, delete what doesn't apply.
> Keep it under ~150 lines: it's loaded into every AI session, so every line taxes every task.
> Update it whenever the AI makes the same mistake twice — that's the file telling you it has a gap.

---

```markdown
# <Project name>

<One sentence: what this is and who uses it.>

## Commands
- Install: `npm ci`
- Run dev: `npm run dev` (http://localhost:3000)
- Test: `npm test` — single file: `npm test -- path/to/file.test.ts`
- Lint & typecheck (run before considering any task done): `npm run lint && npm run typecheck`
- DB migrate: `npm run db:migrate`

## Architecture (the 1-minute map)
- `src/modules/<feature>/` — routes + service + data access per business feature
- `src/shared/` — db client, logger, config, auth middleware. No business logic here.
- Modules may only import other modules' public `index.ts`, never internals.
- Source of truth for data shapes: `src/modules/*/schema.ts` (zod) — types derive from these.

## Conventions
- TypeScript strict; no `any` in new code; validate external data with zod at boundaries.
- Money is integer cents. Timestamps are UTC ISO strings, fields end in `At`.
- Errors: throw `AppError` subclasses; the central handler maps them to HTTP. Never swallow errors.
- Tests colocated as `*.test.ts`; test behavior through public interfaces; no logic in tests.
- Commits: conventional (`feat:`, `fix:`, `refactor:` ...), imperative mood.

## Gotchas (hard-won knowledge — read this)
- <e.g. "The orders table is soft-deleted: every query needs `deleted_at IS NULL`.">
- <e.g. "Never run `db:reset` — it drops the shared dev database.">
- <e.g. "The payments client retries internally; do NOT wrap it in another retry.">

## Do not touch
- `src/legacy/**` — scheduled for removal, changes go to `src/modules/billing` instead.
- Generated files: `src/generated/**`, `*.gen.ts`.

## Definition of done for any change
1. Lint + typecheck + tests pass locally.
2. New behavior has a test; bugfixes have a regression test.
3. No new dependencies without asking.
4. User-facing changes: update CHANGELOG.md.
```
