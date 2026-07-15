---
name: sql
description: Writing correct and fast SQL — joins, aggregation, window functions, NULL traps, and query optimization. Use when writing, reviewing, or optimizing any SQL query.
---

# SQL

SQL is declarative: you describe the result, the planner picks the path. Correctness traps come from NULLs and join semantics; speed comes from letting indexes work.

## NULL — the eternal trap

- `NULL = NULL` is not true (it's NULL). Use `IS NULL` / `IS NOT NULL`, or `IS DISTINCT FROM` for null-safe comparison.
- **`NOT IN` with a NULL in the list returns zero rows.** Always. Use `NOT EXISTS` instead — it's also usually faster:
  ```sql
  SELECT * FROM users u
  WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
  ```
- Aggregates ignore NULLs (`COUNT(col)` counts non-nulls; `COUNT(*)` counts rows) — this difference is a feature: `COUNT(o.id)` after a LEFT JOIN counts *matching* rows, giving you 0 instead of 1 for no-match.
- `WHERE col != 'x'` silently excludes NULL rows. If NULLs should match, write `WHERE col != 'x' OR col IS NULL`.
- String concat with NULL is NULL in most engines → `COALESCE(col, '')`.

## Join semantics

- **Filters on the right table of a LEFT JOIN belong in the `ON` clause, not `WHERE`** — in `WHERE` they silently turn the join into an INNER JOIN (NULL rows fail the filter):
  ```sql
  -- All users, with their 2026 orders if any:
  SELECT u.name, o.id
  FROM users u
  LEFT JOIN orders o ON o.user_id = u.id AND o.created_at >= '2026-01-01';
  ```
- Row-multiplication: joining a one-to-many multiplies rows; aggregating after joining two one-to-many relations multiplies *their* counts together (the classic wrong-sum bug). Fix: aggregate each child in its own subquery/CTE, then join the aggregates.
- Semi-joins: "users who have orders" → `EXISTS`, not `JOIN + DISTINCT` (cleaner and avoids the row explosion).

## Aggregation

- `WHERE` filters rows before grouping; `HAVING` filters groups after. Put conditions in `WHERE` when possible (cheaper).
- Conditional aggregation replaces N queries with one:
  ```sql
  SELECT
    COUNT(*) FILTER (WHERE status = 'paid')    AS paid,     -- Postgres
    SUM(CASE WHEN status = 'refunded' THEN amount ELSE 0 END) AS refunded  -- portable
  FROM orders WHERE created_at >= '2026-01-01';
  ```
- Every non-aggregated SELECT column must be in `GROUP BY`. If you want "the whole row of the max" — that's a window function or `DISTINCT ON`, not GROUP BY.

## Window functions — learn these five

```sql
ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC)  -- latest-per-group: filter = 1
RANK() / DENSE_RANK() OVER (ORDER BY score DESC)                   -- leaderboards (ties)
LAG(amount) OVER (PARTITION BY user_id ORDER BY created_at)        -- compare to previous row
SUM(amount) OVER (PARTITION BY user_id ORDER BY created_at)        -- running total
AVG(amount) OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)  -- moving average
```

"Latest record per group" — the most-asked SQL question — is:
```sql
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) rn
  FROM orders
) t WHERE rn = 1;
```
Window functions can't appear in `WHERE` (they compute after filtering) — hence the subquery/CTE.

## Writing style

- CTEs (`WITH step1 AS (...)`) to name logical steps; prefer them over nested subqueries for readability. (Modern Postgres inlines them; in older versions they were optimization fences.)
- Explicit column lists — no `SELECT *` outside ad-hoc exploration.
- Uppercase keywords, one clause per line, aligned — SQL is read far more than written.
- Parameterize **always** (`$1`, `?`, named params). String-interpolated SQL is an injection vulnerability even in "internal" scripts.

## Performance quick hits

- `EXPLAIN ANALYZE` is truth; everything else is guessing. Red flags: `Seq Scan` on large tables in hot paths, nested-loop over huge row counts, row estimates off by 1000x (→ run `ANALYZE`), sorts spilling to disk.
- **Sargable predicates**: keep the indexed column bare on the left. `WHERE DATE(created_at) = '2026-07-14'` → `WHERE created_at >= '2026-07-14' AND created_at < '2026-07-15'`. Same for `LOWER(email) = ?` (use a functional index or citext) and arithmetic (`WHERE price * 1.1 > ?` → `WHERE price > ? / 1.1`).
- Keyset pagination over OFFSET for anything users scroll deep into.
- Batch writes: one `INSERT ... VALUES (...), (...), (...)` or `COPY` beats a thousand single inserts by orders of magnitude.
- `UPDATE`/`DELETE` on large row counts: chunk it (`... WHERE id IN (SELECT id FROM ... LIMIT 10000)` in a loop) to avoid long locks and replication lag.

## Safety rituals

- Any hand-run `UPDATE`/`DELETE`: write the `SELECT` version first, check the row count, then convert to the mutation **inside a transaction**, verify, then `COMMIT`.
- Schema changes on hot tables: see the migrations section of the `database-design` skill.
