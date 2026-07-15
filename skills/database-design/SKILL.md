---
name: database-design
description: Relational schema design, indexing strategy, and safe migrations. Use when creating tables, choosing keys/types, adding indexes, designing data models, or writing schema migrations.
---

# Database Design

The schema outlives every application rewrite. Code is easy to change; data is forever. Spend design effort accordingly.

## Schema design

- **Normalize until it hurts, denormalize until it works** — start at ~3NF (every non-key fact depends on the key, the whole key, and nothing but the key), then denormalize only for *measured* read performance, with a plan for keeping the copies consistent.
- Every table gets: a surrogate primary key (`BIGINT` identity or UUIDv7 — v7 is time-sortable, so it indexes well; avoid random UUIDv4 as PK on write-heavy tables), `created_at`, `updated_at` (UTC).
- **Types are the first validation layer**:
  - Money → `BIGINT` minor units or `NUMERIC(19,4)`. Never `FLOAT`.
  - Timestamps → `TIMESTAMPTZ` (Postgres) / store UTC everywhere.
  - Status/enums → `TEXT` + `CHECK` constraint (or native enum, but note enum migrations are annoying) — not magic integers.
  - Prefer `TEXT` over `VARCHAR(n)` unless the limit is a real business rule.
- **Constraints are free correctness. Use them all**: `NOT NULL` by default (nullable is the exception that needs a reason), `UNIQUE` for natural keys, `FOREIGN KEY` always (yes, even though "the app checks"), `CHECK` for invariants (`quantity > 0`). The database is the last line of defense and the only one that holds under concurrent writes and future buggy code.
- Naming: `snake_case`, singular or plural but **consistent**, FKs as `<table>_id`, junction tables as `<a>_<b>` (`order_items`).
- Soft deletes (`deleted_at`) only when you truly need undelete/audit — they poison every query with `WHERE deleted_at IS NULL` and break `UNIQUE`. Prefer real deletes + an audit/history table, or partial unique indexes if soft-deleting.
- Store the **source of truth, derive the rest**: store `birth_date` not `age`, store line items and compute totals (or cache totals with a recompute path). Stored derived data = future inconsistency.
- JSON columns: fine for genuinely schemaless payloads (webhook bodies, user-defined metadata). Not fine as a lazy alternative to columns you'll filter/join on.

## Indexing

- Index: every foreign key, every column in frequent `WHERE`/`ORDER BY`/`JOIN` clauses, every `UNIQUE` business rule.
- **Composite index column order matters**: equality columns first, then range/sort columns. Index `(user_id, created_at)` serves `WHERE user_id = ? ORDER BY created_at` perfectly; `(created_at, user_id)` does not. The leftmost-prefix rule: that index also serves `WHERE user_id = ?` alone, but not `WHERE created_at > ?` alone.
- Don't index: tiny tables, low-cardinality columns alone (`is_active`), columns never queried. Every index taxes every write.
- Partial indexes for hot subsets: `CREATE INDEX ... ON orders (user_id) WHERE status = 'pending'`.
- Covering indexes (`INCLUDE`) when a hot query can be answered entirely from the index.
- **`EXPLAIN ANALYZE` before and after.** An index you didn't verify is being used is a write tax with no read benefit. Watch for: `Seq Scan` on big tables in hot paths, misestimated row counts, sorts spilling to disk.

## Query patterns that bite

- **N+1**: a loop issuing one query per item. Fix with a join, `IN` batch, or your ORM's eager loading (`include`/`select_related`/`preload`). This is the single most common performance bug in existence.
- `SELECT *` in application code: fetches columns you don't need, breaks when columns are added, prevents covering indexes. Name the columns.
- `OFFSET 100000` pagination: scans and discards 100k rows. Use keyset/cursor pagination (`WHERE (created_at, id) < (?, ?) ORDER BY created_at DESC, id DESC LIMIT 50`).
- Functions on indexed columns kill the index: `WHERE DATE(created_at) = ?` → rewrite as a range `WHERE created_at >= ? AND created_at < ?`.
- Leading-wildcard `LIKE '%term'` can't use a btree index → full-text search or trigram index.
- Long transactions holding locks while doing network calls: keep transactions short, no I/O inside them.

## Migrations — the rules that prevent outages

1. Migrations are **forward-only in spirit**: write the `down`, but design so you never need it in prod (restoring data a down-migration dropped is fantasy).
2. **Every migration must be compatible with the code version running during the deploy** (old code + new schema coexist for minutes/hours). This forces the expand–migrate–contract dance:
   - *Expand*: add the new nullable column / new table. Deploy code that writes both old & new.
   - *Migrate*: backfill in batches (1k–10k rows per transaction, sleep between — a single `UPDATE` of 50M rows locks the table and fills the WAL).
   - *Contract*: once verified, deploy code reading only the new; later, drop the old column.
3. Never in one step on a large hot table: adding a `NOT NULL` column with no default (table rewrite on some engines), adding an index without `CONCURRENTLY` (Postgres — locks writes), changing a column type in place.
4. Migrations live in version control, run automatically, exactly once, in order, and are **never edited after merge** — write a new migration to fix a migration.
5. Test the migration against a production-sized copy if the table is big. Duration surprises are outages.

## Transactions & concurrency (see `concurrency` skill for depth)

- Wrap multi-write invariants in a transaction — but keep transactions short and free of network I/O.
- Check-then-act (`SELECT` then `INSERT if absent`) races under concurrency → use `INSERT ... ON CONFLICT` / upserts / unique constraints and handle the violation.
- Counters and balances: `UPDATE accounts SET balance = balance - ? WHERE id = ? AND balance >= ?` (atomic, checks constraint in one statement) — never read-modify-write in app code without locking or optimistic versioning.
