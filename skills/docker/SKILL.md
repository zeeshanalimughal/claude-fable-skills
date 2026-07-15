---
name: docker
description: Production Docker practices — writing Dockerfiles, multi-stage builds, compose for local dev, and image hygiene. Use when containerizing an app, writing/reviewing a Dockerfile or compose file, or debugging container issues.
---

# Docker

A container image is a shipped artifact: it should be small, reproducible, cache-friendly, and run as not-root. Most Dockerfiles fail all four.

## The reference Dockerfile (Node example — pattern transfers to any stack)

```dockerfile
# ---- build stage ----
FROM node:22-alpine AS build
WORKDIR /app
# Dependency layer first: changes rarely → cache survives code changes
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

# ---- runtime stage ----
FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
# Non-root user (create if base image lacks one)
USER node
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --chown=node:node package.json ./
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

The rules encoded above:
1. **Order layers by change frequency** — deps before source. Copying source before `npm ci`/`pip install` means every code edit reinstalls everything. This one ordering fix is 90% of "docker builds are slow".
2. **Multi-stage**: build tools, compilers, and dev deps never reach the runtime image. Smaller = faster pulls, smaller attack surface.
3. **Pin the base tag** (`node:22-alpine`, better: digest) — `latest` means every build is a surprise.
4. **Run as non-root** (`USER node`). Container escape from root = host root on bad days.
5. **Exec-form CMD** (`["node", "dist/server.js"]`) — shell form (`CMD node ...`) wraps in `/bin/sh`, which swallows SIGTERM → your graceful shutdown never runs and every stop is a 10s kill. If you need an init: `docker run --init` or tini.
6. `.dockerignore` always: `node_modules`, `.git`, `.env`, `dist`, logs — else they bloat context, poison cache, and leak secrets into layers.

Stack notes: Python → `uv` or `pip install --no-cache-dir` with a venv copied between stages; static frontends/Go/Rust → final stage `FROM nginx:alpine`/`FROM scratch|distroless` (tiny, no shell).

## Secrets & config

- **Never** in the image: no `COPY .env`, no `ENV API_KEY=...`, no secrets in build args (they persist in image history — `docker history` shows them). If a secret entered a pushed layer, rotate it.
- Runtime config via env vars (`docker run -e`, compose `environment`/`env_file`, orchestrator secrets). Build-time secrets (private registries): BuildKit `--mount=type=secret`.
- The image is environment-agnostic: same image for staging and prod, config injected at runtime. If you rebuild per environment, config leaked into the artifact.

## Compose for local dev

```yaml
services:
  app:
    build: .
    ports: ["3000:3000"]
    environment:
      DATABASE_URL: postgres://dev:dev@db:5432/app
    depends_on:
      db: { condition: service_healthy }
    develop:
      watch:                     # or: volume-mount src for hot reload
        - action: sync
          path: ./src
          target: /app/src
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: dev
      POSTGRES_DB: app
    ports: ["5432:5432"]
    volumes: [dbdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U dev"]
      interval: 2s
      retries: 15
volumes:
  dbdata:
```

- Services reach each other by **service name** (`db:5432`), not `localhost` — `localhost` inside a container is the container. (#1 compose confusion.)
- `depends_on` with `condition: service_healthy` — plain `depends_on` waits only for *start*, not *ready*; your app will race the DB boot and crash.
- Named volumes for data that survives `docker compose down`; `down -v` is the "wipe my dev DB" command (destructive — know which you're typing).
- Hot reload via bind mount/watch on `src` only — don't mount over `node_modules`/venv built inside the image (mount an anonymous volume on that path if needed).

## Operating & debugging

```bash
docker logs -f <ctr>                       # first stop for any container issue
docker exec -it <ctr> sh                   # shell inside (if image has one)
docker inspect <ctr>                       # env, mounts, network, exit code
docker stats                               # who's eating RAM/CPU
docker system df && docker system prune    # reclaim disk (add -a knowingly)
```

- Container exits immediately? `docker logs` it. Exit 137 = OOM-killed or SIGKILL (raise memory limit / fix leak); 126/127 = bad CMD path; crash-loop = the process crashed, read the log, it's rarely Docker's fault.
- App unreachable? Check: app listens on `0.0.0.0` not `127.0.0.1` (inside a container, localhost-binding is invisible outside — the #1 "works locally, not in docker" bug), port published (`-p 3000:3000`), right container running (`docker ps`).
- Logs go to **stdout/stderr**, never files inside the container. One process per container; sidecars/compose for helpers.
- Add a `HEALTHCHECK` (or orchestrator probe) hitting your `/health` endpoint; pair with graceful SIGTERM handling (see `nodejs-backend`) for clean deploys.
- Resource limits in prod (`--memory`, `--cpus`) — an unbounded leaky container takes the host down with it.

## Image hygiene

- Scan (`docker scout cves` / trivy) in CI; rebuild regularly to pick up base-image patches — an unrebuilt image is a snapshot of last year's CVEs.
- Tag images with the git SHA (immutable, traceable), plus a moving tag (`:prod`) if convenient. Deploy by SHA.
- Keep it boring: official base images, alpine/slim/distroless variants, no curl-pipe-bash installs of random binaries.
