---
name: error-handling
description: Designing error handling, retries, timeouts, and logging — code that fails loudly, recovers deliberately, and is debuggable at 3am. Use when writing any I/O, network calls, background jobs, or when adding try/catch, logging, or retry logic.
---

# Error Handling & Resilience

The happy path is 20% of the code and 80% of the demos. Error handling is the other 80% of the code and 100% of the pages you get at 3am.

## Principles

- **Fail fast, fail loud.** Detect problems at the earliest possible point (startup > request start > mid-operation) and surface them with context. A crash at startup because config is missing beats a corrupted write at runtime.
- **Never swallow errors.** An empty `catch` block is a bug. Minimum viable handling: log with context and rethrow or convert. If you truly must ignore (rare), comment why: `catch { /* best-effort cache warm; failure is acceptable */ }`.
- **Catch only what you can handle.** If the caller can't do anything meaningful about the error, let it propagate to the layer that can (usually a top-level handler that logs + returns 500 / shows error UI).
- Distinguish **expected failures** (user not found, validation failed, payment declined — model these as return values / typed results) from **unexpected failures** (bugs, infra down — exceptions, crash the operation). Don't use exceptions for control flow of expected cases.
- **Error messages are for two audiences.** Users get: what happened + what they can do ("Couldn't save — check your connection and retry"). Logs/devs get: what, where, with which inputs, and the stack. Never leak internals (stack traces, SQL, paths) to users — it's a bad UX *and* a security hole.
- Preserve the cause chain. When wrapping/re-throwing, attach the original error (`throw new PaymentError("charge failed", { cause: err })`). A stack trace amputated at a re-throw is a debugging dead end.

## Every network call needs the four horsemen

1. **Timeout** — always explicit, never default-infinite. Rule of thumb: p99 latency of the dependency × 3. An operation without a timeout is a resource leak scheduled for the worst possible moment.
2. **Retry** — only for *transient* failures (timeouts, 502/503/429, connection reset). Never retry 400/401/403/404/422 (they'll fail identically) and never retry non-idempotent operations without an idempotency key.
   - Exponential backoff **with jitter**: `delay = base * 2^attempt + random()` — without jitter, all clients retry in sync and stampede the recovering service.
   - Cap attempts (3 is a sane default) and cap total elapsed time.
3. **Idempotency** — any operation that may be retried (by you, a proxy, or the user double-clicking) must be safe to execute twice: idempotency keys on payment/creation endpoints, upserts over inserts, "set state to X" over "toggle state".
4. **Circuit breaker / bulkhead** (for high-traffic services) — after N consecutive failures, stop calling the dependency for a cooldown and fail fast instead of queueing doomed requests behind timeouts.

## Partial failure — the hard part

- **Multi-step operations must define what happens when step 2 of 3 fails.** Options, in order of preference: (a) make it a single transaction; (b) make steps idempotent + retry the whole thing; (c) compensating actions (saga) — undo step 1; (d) record and reconcile later. "Hope" is not on the list.
- The classic bug: DB write succeeds, then the email/notification/webhook fails — or vice versa. Decide explicitly: is the side effect at-least-once (outbox pattern: write intent to DB in the same transaction, deliver async) or best-effort (fine to lose)?
- Background jobs: assume every job will someday run twice and crash halfway. Design for resume/redo.

## Logging that helps at 3am

- **Structured logs** (JSON key-values), not prose: `log.error("payment_failed", { orderId, userId, gateway, errCode, attempt })`. You will grep/query these; prose doesn't aggregate.
- Include **correlation/request IDs** propagated across every service/job touched by one user action. This is the single highest-value observability investment.
- Levels with meaning: `ERROR` = a human should look (broken invariant, failed operation); `WARN` = degraded but handled (retry succeeded, fallback used); `INFO` = business events (order placed); `DEBUG` = development detail (off in prod).
- Log at the **handling site, once** — not at every layer the error passes through (log-and-rethrow at 5 layers = 5 duplicate alerts for one incident).
- Never log: passwords, tokens, full card numbers, session cookies, or full PII payloads. Redact by default.

## Language-specific notes

- **JS/TS**: every promise is either `await`ed or explicitly handled — an unhandled rejection is a silent crash. `Promise.allSettled` when partial success is acceptable; `Promise.all` fails fast on first rejection (usually what you want). Don't `async` a function then forget to await it at the call site — this is the #1 modern JS bug.
- **Python**: catch specific exceptions, never bare `except:` (it eats `KeyboardInterrupt`/`SystemExit`); `except Exception` at worst. Use context managers (`with`) so cleanup survives exceptions.
- **Go-style / errors-as-values**: check every error; wrap with context (`fmt.Errorf("loading user %d: %w", id, err)`); don't log *and* return the same error (pick one — usually return).

## Anti-patterns

- `catch (e) { console.log(e) }` and continue as if nothing happened — the zombie program marches on with corrupt state.
- Retrying on a loop without backoff — the accidental DDoS on your own database.
- Generic error messages: "Something went wrong" with no logged detail anywhere = unfixable bug report.
- Validating input deep in the stack. Validate at the boundary (request/message intake); the inner layers trust their inputs.
- Returning 200 with `{ "error": ... }` in the body. Status codes exist; use them.
