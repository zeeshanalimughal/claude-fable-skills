---
name: performance
description: Measurement-first performance optimization — profiling, caching, database and frontend performance. Use when something is slow, when asked to optimize, or when designing for scale.
---

# Performance

The first law: **measure before optimizing, measure after optimizing.** Intuition about where time goes is wrong more than half the time, even for experts. The second law: the fastest work is work you don't do.

## The method

1. **Define the target**: "checkout API p95 < 300ms", "page interactive < 2s on mid-range mobile". Without a number, optimization never ends and never matters.
2. **Measure where the time actually goes**: profiler, `EXPLAIN ANALYZE`, browser Performance tab, distributed trace. Get a breakdown, not a total.
3. **Attack the biggest slice.** A 90% speedup of something taking 2% of the time is a 1.8% win. Amdahl's law is undefeated.
4. Fix, **re-measure under realistic conditions** (prod-like data volume! everything is fast with 100 rows), keep the measurement as a regression guard if possible.
5. Stop when the target is met. Past the target, optimization is a hobby billed as work.

## Where the time usually is (backend)

In descending order of likelihood — check these before touching algorithms:

1. **N+1 queries** — one query per loop iteration. Symptom: page time grows linearly with item count. Fix: joins, `IN` batches, eager loading. This is the #1 cause of slow apps, full stop.
2. **Missing index** — was fine at 10k rows, dies at 10M. `EXPLAIN` shows a Seq Scan. Fix: index matched to the query (see `database-design`).
3. **Fetching too much** — `SELECT *` of wide rows, loading 10k records to show 20, serializing objects nobody reads. Fix: select needed columns, paginate, project early.
4. **Sequential I/O that could be parallel** — awaiting three independent calls one after another. Fix: `Promise.all` / `asyncio.gather` / goroutines. Three 100ms calls: 300ms → 100ms.
5. **Repeated work** — recomputing/re-fetching the same value inside a loop or across requests. Fix: hoist it, memoize it, cache it.
6. **Chatty network patterns** — 50 round trips where 1 batch call would do. Round-trip latency × count dominates payload size almost always.
7. Actual CPU-bound algorithms — rarest in web apps. Only now think about complexity: O(n²) hiding as `includes`/`indexOf` inside a loop (build a `Set`/`Map` first — the single most common algorithmic fix).

## Caching — powerful, dangerous

Cache when: read-heavy, expensive to compute, tolerates staleness. Every cache adds a consistency bug surface — earn it with a measurement first.

- **Layers, closest-to-user first**: HTTP caching (`Cache-Control`, `ETag` — free, use it for static assets and public GETs) → CDN → app-level (Redis/in-memory) → DB.
- **Set a TTL on everything, always** — TTL is the self-healing bound on how wrong a cache can be. Infinite-TTL + manual invalidation = permanent mystery bugs.
- Invalidation strategies, simplest first: TTL-only (accept N-seconds staleness) → key-versioning (`user:42:v7`) → explicit invalidation on write (write-through). Complex invalidation dependency graphs = redesign the caching, you've gone too far.
- **Cache stampede**: hot key expires → 500 requests recompute simultaneously → DB dies. Fix: lock-per-key so one recomputes while others wait/serve-stale ("single-flight"), or jitter the TTLs.
- Cache keys must include *every* input that affects the value (user, locale, feature flags, version) — a cache serving user A's data to user B is a security incident, not a perf bug.
- In-memory caches per process are fine until you have multiple processes; then a Redis-style shared cache or accept per-node divergence within TTL.

## Frontend performance

- **Weight is the enemy**: measure bundle (`vite-bundle-visualizer` etc.); code-split by route; import the function, not the library (`import debounce from "lodash-es/debounce"`); audit the top-5 heaviest deps — usually one chart/date/UI lib is half the bundle.
- Images: correct sizes (`srcset`), modern formats (WebP/AVIF), `loading="lazy"` below the fold, explicit width/height (prevents layout shift).
- Fonts: `font-display: swap`, preload the one weight you use, subset if possible.
- The rendering rules: don't block the main thread >50ms (chunk big work, move heavy computation to a Web Worker); virtualize lists >~500 rows; debounce input-driven work (search-as-you-type: 200–300ms).
- React-specific: see the `react` skill — fix "renders too often" (profiler first!) with state colocation before reaching for `memo`.
- Measure with Lighthouse/Core Web Vitals on a *throttled mid-range device profile* — your dev machine on localhost is a fantasy world.

## Scale thinking (when designing)

- Know your numbers roughly: memory access ~100ns, SSD read ~100µs, same-DC network ~0.5ms, cross-region ~50–150ms, disk seek ~10ms. Latency budgets die by round trips, not computation.
- Estimate before building: rows/day × row size × retention = table size; requests/sec × work/request = capacity. Ten-second envelope math kills entire wrong designs.
- Design load off the hot path: anything not needed for the response (emails, analytics, thumbnails, webhooks) goes to a queue.
- The boring scaling ladder that carries you to millions of users: measured queries + indexes → cache hot reads → queue slow work → read replicas → then, only then, exotic things.

## Anti-patterns

- Optimizing without a profile ("I think this loop is slow").
- Micro-optimizing (`++i` vs `i++`) while an N+1 fires 200 queries.
- Benchmarking with toy data, dev builds, or cold caches — then acting surprised in prod.
- Adding a cache to hide a query that a 1-line index would fix.
- Sacrificing readability for unmeasured speed. Readable-but-slower is fixable; fast-but-wrong is a rewrite.
