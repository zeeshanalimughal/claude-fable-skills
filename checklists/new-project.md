# New project setup checklist (day zero)

> An hour of setup that pays compound interest for the project's whole life.
> Ordered: do top-to-bottom, stop when the project's stakes stop justifying it.

## Foundation (every project, even throwaways)
- [ ] `git init` + first commit immediately; `.gitignore` before any secrets/artifacts exist
- [ ] README with the one-liner + quickstart commands (grow it as you go — `templates/readme-template.md`)
- [ ] `.env.example` committed, `.env` gitignored — from the very first secret
- [ ] Formatter + linter installed and configured (prettier+eslint / ruff) — auto-format on save; zero style debates forever
- [ ] Language strictness on from day one (`"strict": true` / pyright) — retrofitting strictness is 100× the cost

## AI-readiness (you'll be vibe-coding this)
- [ ] `CLAUDE.md`/`AGENTS.md` from `templates/claude-project-config.md`: commands, conventions, gotchas
- [ ] Project structure decided consciously (modules-by-feature — see `skills/architecture`) so generated code has a home and a pattern to copy
- [ ] First feature spec written (`templates/feature-spec.md`) before the first big generation

## Quality gates
- [ ] Test runner set up with one real passing test (proves the harness works; the 100th test is easy once the 1st exists)
- [ ] CI on every PR: lint + typecheck + test + build (`skills/ci-cd` has the reference workflow)
- [ ] Branch protection on main: CI must pass to merge

## Configuration & data
- [ ] Config parsed once at startup into a validated object; missing config fails at boot, loudly
- [ ] If there's a DB: migrations tool wired from the first table (not "later"); `created_at`/`updated_at`/keys per `skills/database-design`
- [ ] Local dev environment reproducible: `docker compose up` for DB & services (`skills/docker`)

## Observability seed
- [ ] Structured logger from the first line of server code (never `console.log` in servers)
- [ ] `/health` endpoint; requestId middleware
- [ ] Global error handler: unknown errors → logged with context, generic response out

## Ship-readiness (before first deploy — see also `checklists/production-readiness.md`)
- [ ] One-command (or one-push) deploy pipeline, even to a $5 host — manual deploys rot into fear
- [ ] Error tracking wired (Sentry-class) — you cannot fix what you cannot see
- [ ] Backups configured for any data you'd cry about, restore actually tested once

## Consciously skipped (write it down)
- [ ] Listed what you're deliberately NOT setting up yet (k8s, microservices, sso, i18n...) so future-you knows it was a decision, not an oversight
