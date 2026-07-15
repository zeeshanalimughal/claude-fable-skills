---
name: nodejs-backend
description: Node.js server patterns — project structure, async discipline, config, middleware, graceful shutdown, and production hardening. Use when building or reviewing Node/Express/Fastify/Hono backends and APIs.
---

# Node.js Backend

Node is single-threaded cooperative multitasking: fast for I/O, fragile when you block the loop or leak a promise. Production Node is about discipline around those two facts.

## Structure (default recipe)

```
src/
  modules/<feature>/       # routes + service + data access per business feature
    routes.ts              # HTTP layer: parse/validate → call service → shape response
    service.ts             # business logic: framework-free, testable
    repo.ts                # data access only
  shared/                  # db client, logger, config, auth middleware
  app.ts                   # build the app (register routes/middleware) — no listen()
  server.ts                # entrypoint: config, listen, graceful shutdown
```

- **Routes stay thin.** Validation in, service call, response out. Business logic in route handlers can't be tested without HTTP and can't be reused from jobs/CLI.
- `app.ts` separate from `server.ts` so tests can spin the app without binding a port.
- Framework choice: Fastify or Hono for new services (speed, schema-first validation, TS-native); Express is fine but bring your own validation and async error handling.

## Async discipline (where Node apps die)

- **Never block the event loop**: no sync APIs in request paths (`fs.readFileSync`, `crypto.pbkdf2Sync`, `JSON.parse` of huge payloads, big loops). One blocked handler stalls *every* concurrent request. CPU-heavy work → `worker_threads` or a job queue.
- **Every promise handled.** An unhandled rejection crashes modern Node (rightly). Patterns:
  - Route handlers: framework with async support (Fastify/Hono native; Express 5 finally forwards rejections — Express 4 needs a wrapper).
  - Fire-and-forget (analytics, notifications): explicitly `.catch(err => log.error(...))` — silent loss otherwise.
- Parallelize independent awaits (`Promise.all`), bound concurrency on fan-outs (`p-limit`) — 10k parallel queries = pool exhaustion (see `concurrency` skill).
- Streams for large payloads (file uploads/downloads, exports): `pipeline()` (handles errors + backpressure), never `.pipe()` chains without error handling, never buffering a 2GB file into memory.

## Config & environment

- Parse env **once at startup** into a validated object; crash immediately on missing/invalid (a server that boots with broken config fails later, mysteriously, at 3am):
  ```ts
  const Env = z.object({
    DATABASE_URL: z.string().url(),
    PORT: z.coerce.number().default(3000),
    NODE_ENV: z.enum(["development", "test", "production"]),
  });
  export const env = Env.parse(process.env);
  ```
- No `process.env.X` scattered in code; import the config object.
- Secrets via env/secret manager; `.env` gitignored with `.env.example` committed (see `security`).

## Request lifecycle hardening

- **Validate every input at the edge with schemas** (zod/typebox): body, params, query, headers you rely on. Reject unknown fields. Types flow from the schema.
- Middleware order matters: requestId → logger → auth → rate limit → body parse (with size limit! default-unlimited JSON bodies are a DoS) → routes → 404 → central error handler.
- **One central error handler**: maps known errors (validation → 400/422, auth → 401/403, domain errors → their codes) and unknown errors → 500 + full log with requestId, generic body to client (no stack traces out).
- Timeouts on everything outbound: HTTP calls (`AbortSignal.timeout(5000)`), DB pool acquisition + statement timeout. A hung dependency without timeouts = every worker eventually stuck waiting on it.
- Return explicitly; a handler that forgets to respond leaves clients hanging until their timeout.

## Data layer

- One shared **pool**, created at startup, injected where needed (never a client per request; never module-level query calls at import time).
- Parameterized queries only (see `security`/`sql`). ORMs: watch what SQL they emit (`.debug`/logging in dev) — the N+1s hide behind pretty APIs.
- Transactions: acquire → try/commit/catch/rollback/finally-release, no network calls inside, keep them short.

## Observability

- **Structured logger** (pino) from day one: JSON logs, requestId on every line via async-local-storage or child loggers, no `console.log` in server code.
- `/health` (am I up) and `/ready` (are my dependencies up) endpoints — deploy targets and load balancers need them.
- Log the four golden signals per request: route, status, duration, requestId. Slow-query and error logs with enough context to act on.

## Graceful shutdown (required for zero-downtime deploys)

```ts
const shutdown = async (signal: string) => {
  log.info({ signal }, "shutting down");
  server.close(async () => {           // 1. stop accepting new connections
    await queue.close();               // 2. finish/stop background consumers
    await pool.end();                  // 3. close DB pool
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 10_000).unref();  // hard deadline
};
process.on("SIGTERM", shutdown);       // what deploys/k8s send
process.on("SIGINT", shutdown);
```
Skipping this = dropped requests and half-finished writes on every deploy.

## Production notes

- `NODE_ENV=production` (some libs run debug modes otherwise); run as non-root; pin the Node major version (engines field + .nvmrc/Dockerfile).
- Node is single-core per process: scale with multiple processes/containers behind a load balancer; keep processes **stateless** (sessions/cache in Redis, uploads in object storage) so you can.
- Memory leaks to hunt: unbounded in-process caches/maps keyed by request data, listeners added per-request and never removed, promise chains retaining large buffers. Symptom: RSS climbs across days → heap snapshot, compare.
- Keep dependencies lean; every package is startup time, attack surface, and upgrade debt. Node's stdlib now covers: `fetch`, `AbortController`, `crypto.randomUUID`, test runner, `--watch`, `--env-file`.
