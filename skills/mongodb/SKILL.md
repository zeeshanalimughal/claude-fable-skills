---
name: mongodb
description: MongoDB and Mongoose — document modeling (embed vs reference), schemas, queries, indexes, aggregation, and transactions. Use when designing MongoDB collections, writing Mongoose schemas/queries, or debugging Mongo performance and data-consistency issues.
---

# MongoDB & Mongoose

MongoDB rewards modeling data around **how it's read**, punishes relational habits, and silently accepts almost anything — so the discipline (schemas, validation, indexes) must come from you and Mongoose.

## The modeling decision: embed vs. reference

The question that decides everything: **what does the application read/write together?** Data accessed together lives together.

**Embed** (subdocuments/arrays) when:
- Child data is always loaded with the parent (order + its line items, user + their addresses).
- The child list is **bounded and smallish** (tens, not thousands) — documents cap at 16MB, and unbounded growing arrays are the classic Mongo design failure (slow updates, moved documents, eventually the cap).
- Children aren't queried independently across parents.

**Reference** (store `_id`, separate collection) when:
- The relation is high-cardinality or unbounded (user → events, product → reviews in the thousands).
- Children are queried/updated independently, or shared by many parents (many-to-many).
- The child is large or updated far more often than the parent.

Hybrids are idiomatic, not hacks:
- **Extended reference**: store the reference *plus* the 2–3 fields you always display (`{ authorId, authorName }`) — kills most `populate`/`$lookup` needs. Pay for it with an update path when the copied field changes (often acceptable: usernames rarely change; prices *shouldn't* change on past orders — snapshotting is a feature).
- **Subset pattern**: embed the latest/top N (last 10 comments) + full history in its own collection.
- **Bucket pattern**: time-series/metrics grouped into per-hour/day documents instead of one doc per reading (or use native time-series collections).

Denormalization is a tool, not a sin — but every copied field needs a written answer to "what updates it?" A copy with no update path is a future data bug.

## Mongoose schemas — lock things down

```ts
const orderSchema = new Schema({
  userId: { type: Schema.Types.ObjectId, ref: "User", required: true, index: true },
  status: { type: String, enum: ["pending", "paid", "shipped"], required: true, default: "pending" },
  amountCents: { type: Number, required: true, min: 0 },   // integer cents — never float money
  items: { type: [orderItemSchema], required: true },
  ...
}, { timestamps: true });                                   // createdAt/updatedAt for free
```

- `required`, `enum`, `min/max`, `match` on everything you know — Mongoose validation is your NOT NULL/CHECK layer. Add `runValidators: true` to update queries (**validators don't run on updates by default** — a notorious gotcha).
- `strict` mode is on by default (unknown fields silently dropped on save) — but consider `strict: "throw"` in development to surface typos like `amountCent` instead of eating them.
- **Schema-level protection ≠ input validation.** Still validate request DTOs at the API boundary (zod/class-validator); Mongoose validation is the last line, not the first.
- `_id`: let Mongo generate ObjectIds. In APIs, serialize to string; when querying by an id from a request, cast/validate it first — `findById("garbage")` throws a CastError that becomes a confusing 500 (map CastError → 400/404 centrally).
- `.lean()` on every read you don't mutate-and-save — returns plain objects, skips hydration (several× faster, less memory). Rule: queries in GET handlers are `.lean()` unless you have a reason.
- Mongoose middleware (`pre('save')` etc.): fine for slugs/hashing, but remember **update queries (`updateOne`, `findOneAndUpdate`) bypass document middleware** — either use the query middleware variants or (better) keep business logic in services, not hooks. Hidden hook logic is where "why did this field change?" mysteries live.

## Atomicity — Mongo's superpower, use it

Single-document updates are atomic. Design so invariants live inside one document, then use **atomic operators instead of read-modify-write**:

```ts
// RACE (two requests both read 5, both write 4):
const doc = await Product.findById(id); doc.stock -= 1; await doc.save();

// ATOMIC + guarded (the Mongo way):
const res = await Product.updateOne(
  { _id: id, stock: { $gte: qty } },
  { $inc: { stock: -qty } }
);
if (res.modifiedCount === 0) throw new OutOfStockError();
```

- Operators to reach for: `$inc`, `$set`, `$push`/`$pull`, `$addToSet` (dedupe), `$min`/`$max`, and **filter conditions as the guard** (compare-and-set in one round trip).
- `findOneAndUpdate(filter, update, { upsert: true, new: true })` for get-or-create — not find-then-insert (races; also add a unique index so the race fails loudly if it happens).
- Unique indexes are the only real uniqueness guarantee — app-level "check if email exists" checks race. Catch `E11000` duplicate-key errors and map to a 409.
- **Multi-document transactions exist** (`session.withTransaction`) and work on replica sets — use them for genuine cross-collection invariants (transfer between wallets). But needing them *everywhere* is a signal the modeling fights the database; first try restructuring so the invariant is single-document.

## Indexes & query performance

- Index what you query: every filter/sort combination on a hot path. Compound index rule (ESR): **Equality fields first, Sort fields next, Range fields last** — `{ userId: 1, createdAt: -1 }` serves `find({userId}).sort({createdAt: -1})` perfectly.
- Define indexes in the schema (`index: true`, `schema.index({...})`) so they're versioned with code. But **build indexes on big production collections deliberately** (rolling/background), and disable `autoIndex` in prod — a surprise foreground index build is an outage.
- `explain("executionStats")` is truth: look for `COLLSCAN` on hot paths, `totalDocsExamined` >> `nReturned` (bad selectivity), in-memory `SORT` (missing sort index — blows the 100MB sort limit at scale).
- Projections always: `.select("name status amountCents")` — don't ship whole documents (with their embedded arrays) to render three fields.
- Pagination: **range/cursor-based** (`{ _id: { $lt: lastId } }` with a sort) — `.skip(100000)` walks and discards 100k docs, same disease as SQL OFFSET.
- `populate()` is a convenience, not free: it issues extra queries (batched per path, but still). On hot paths prefer extended references (embed the display fields) or an explicit `$lookup` you can measure. `populate` inside a loop = N+1.
- `countDocuments` on huge collections is slow — cache counts, use `estimatedDocumentCount`, or show "10,000+".

## Aggregation pipeline (the query language for anything non-trivial)

```ts
Order.aggregate([
  { $match: { status: "paid", createdAt: { $gte: since } } },  // FIRST — uses indexes
  { $unwind: "$items" },
  { $group: { _id: "$items.sku", revenue: { $sum: "$items.priceCents" }, count: { $sum: 1 } } },
  { $sort: { revenue: -1 } },
  { $limit: 20 },
]);
```

- `$match` (and `$sort`+`$limit` where possible) as early as possible — only the first stages can use indexes; everything after operates on the stream.
- `$project` early to slim documents flowing through the pipeline.
- `$lookup` = a left join; fine occasionally, but a pipeline full of `$lookup`s means the modeling is relational-in-denial — revisit embed/extended-reference.
- `$facet` for "results + total count + summary" in one round trip.
- Keep pipelines in code as named, commented constants — a 12-stage anonymous pipeline is unmaintainable. Unit-test pipelines against a real Mongo (memory server/testcontainers); they're too easy to break silently.

## Operational rules

- **Connection**: one client/connection pool per process, created at startup, reused everywhere (serverless: cache the connection across invocations — reconnecting per request exhausts the cluster).
- Migrations exist in schemaless databases too: renaming a field means old-shape documents persist forever. Either write a backfill script (batched, resumable) or make code tolerate both shapes — *decide*, don't discover in prod. Track schema versions on documents (`schemaVersion: 2`) for gradual migrations.
- Dates: store as BSON Date (real `Date` objects), always UTC — never strings (string dates sort correctly only by accident and break range queries with mixed formats).
- Security: injection exists in Mongo too — never pass raw request objects into query filters (`find(req.query)` lets `{"$gt": ""}` through and matches everything); sanitize/build filters explicitly, validate operators out of input.
- Backups + a tested restore, from day one. `deleteMany({})` given a subtly-wrong filter has no undo.
