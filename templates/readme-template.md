# README template

> The test: a stranger with this README and 15 minutes has the project running.
> Quickstart goes first — nothing stands between the reader and a running app.
> Every command must be copy-pasteable and actually tested.

```markdown
# <Project name>

<One sentence: what it is, who it's for. Optionally one more: what makes it different.>

## Quickstart

​```bash
git clone <url> && cd <project>
cp .env.example .env        # then fill in the two required values (see Configuration)
npm ci
npm run db:migrate
npm run dev                 # → http://localhost:3000
​```

## What it does
- <capability 1>
- <capability 2>
- <capability 3>
<!-- Honest about maturity: mark experimental/incomplete parts. -->

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `DATABASE_URL` | yes | — | Postgres connection string |
| `API_KEY` | yes | — | Get one at <where> |
| `PORT` | no | `3000` | HTTP port |

## Development

​```bash
npm test                    # all tests
npm test -- path/to/file    # one file
npm run lint && npm run typecheck
​```

Project layout:
​```
src/modules/   # one folder per business feature (routes + logic + data)
src/shared/    # db, config, logger, middleware
tests/         # integration tests (unit tests live next to source)
​```

## Deployment
<!-- How it ships: the pipeline, or the 3 manual commands, or a link. Include rollback. -->

## Troubleshooting
<!-- The 3 issues every new person hits, with fixes. Grows over time. -->
- **`ECONNREFUSED` on start** → Postgres isn't running: `docker compose up -d db`

## License
```
