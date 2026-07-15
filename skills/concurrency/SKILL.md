---
name: concurrency
description: Race conditions, idempotency, locks, queues, and async correctness. Use when writing code that runs concurrently — parallel requests, background jobs, async/await, shared state, counters, or anything involving "at the same time".
---

# Concurrency

Concurrency bugs don't show up in tests, demos, or code review. They show up at 2am under load, are unreproducible, and corrupt data. The defense is designing them out, not debugging them out.

## The core insight

Any time you **read, then decide, then write** based on the read — and something else can write in between — you have a race. All classic concurrency bugs are this pattern:

```
// BROKEN under concurrency — two requests both pass the check
const account = await getAccount(id);        // read
if (account.balance >= amount) {             // decide
  await setBalance(id, account.balance - amount);  // write
}
```

Fixes, in order of preference:
1. **Make it atomic** — one operation the datastore executes indivisibly:
   `UPDATE accounts SET balance = balance - ? WHERE id = ? AND balance >= ?` — then check affected-rows. Same family: `INSERT ... ON CONFLICT`, atomic increments, compare-and-set.
2. **Optimistic locking** — version column: `UPDATE ... SET x = ?, version = version + 1 WHERE id = ? AND version = ?`; zero rows updated = someone else won, reload and retry. Great when conflicts are rare.
3. **Pessimistic locking** — `SELECT ... FOR UPDATE` inside a transaction; blocks competitors. Use when conflicts are frequent and the critical section is short. Lock rows in a **consistent order** (e.g. by id ascending) or two transactions will deadlock.
4. **Serialize through a single writer** — a queue with one consumer per key. No shared-state race is possible if only one thing writes.

Unique constraints are the last line: "check if email exists, then insert" races — the DB unique index does not. Rely on the constraint, catch the violation.

## Idempotency — the superpower

Anything that can run twice (retries, redeliveries, double-clicks, crashed-and-resumed jobs) must be safe to run twice. Assume **everything** can run twice.

- Idempotency keys: client sends a unique key per logical operation; server stores key→result; replays return the stored result instead of re-executing. Mandatory for payments and anything creating external side effects.
- Prefer absolute over relative state changes: "set status to SHIPPED" is idempotent; "increment counter" / "toggle flag" is not.
- Upserts over insert-or-update logic. Deletes that tolerate already-deleted.

## Async/await correctness (JS/TS, Python)

- **A promise not awaited is an error not caught** and an operation whose completion you know nothing about. Every promise: awaited, returned, or *deliberately* fire-and-forget with its own `.catch`.
- Parallelize independent work: `await Promise.all([a(), b(), c()])` — not sequential awaits. But: `Promise.all` rejects on first failure and the others keep running; use `Promise.allSettled` when you need all outcomes.
- **Concurrent loop trap**: `items.map(async item => ...)` launches ALL at once — 10,000 items = 10,000 parallel DB connections. Use a concurrency limit (`p-limit`, batching, `asyncio.Semaphore`).
- `forEach(async ...)` doesn't await anything — it fires and forgets every callback. Use `for...of` with await, or `Promise.all(map)`.
- Shared state + await = interleaving: between `await` points, other code runs and may mutate what you already read. Re-validate after awaits, or don't hold state across them.
- Python: don't call blocking functions (`requests`, `time.sleep`, heavy CPU) inside async code — it freezes the entire event loop. Use async libraries or `run_in_executor`.

## Background jobs & queues

Design every job assuming: it will run twice (at-least-once delivery), it will crash halfway, and it will run concurrently with itself.

- **Idempotent handlers** (see above) — dedupe by message/event id if needed.
- Retries with exponential backoff + a **dead-letter queue** after N failures. A job that fails forever and retries forever is a self-inflicted outage; a job that fails silently is data loss.
- Visibility timeout > worst-case processing time, or two workers will process the same message.
- **The outbox pattern** for "write DB + publish event" atomicity: write the event into an `outbox` table in the same DB transaction as the business write; a relay publishes from the table. Writing to DB and queue separately means one will eventually succeed while the other fails.
- Job payloads: pass IDs, not data snapshots — the job fetches fresh state, avoiding stale-data decisions.
- Long jobs: checkpoint progress so restart resumes instead of redoing (or ensure redo is harmless).

## Distributed locking & leader work

- Cron/job that must run on exactly one instance: use a DB advisory lock or a lease (row with `locked_until` timestamp, claimed via atomic compare-and-set). Every lease has an expiry — a lock without expiry + a crashed holder = permanently stuck system.
- Distributed locks are hard to get fully right (clock skew, GC pauses, expired-but-still-running holders). Where possible prefer idempotency + at-least-once over exactly-once-via-locks: make duplicate execution harmless instead of impossible.

## Testing & diagnosis

- You cannot reliably unit-test races, but you can: hammer-test (run the operation 100× in parallel, assert invariants hold), test idempotency directly (run handler twice with same input, assert same result), and use unique constraints so races fail loudly instead of corrupting silently.
- Diagnosing suspected races: look for check-then-act patterns near the symptom; look for missing `await`; look for shared mutable state (module-level variables in servers handling parallel requests — a classic).
- Symptom patterns: "count is off by a little", "duplicate rows/emails/charges", "works in dev, corrupts under load", "fails only sometimes" → think race first.
