---
name: api-design
description: Designing REST/JSON APIs — resources, naming, errors, pagination, versioning, and compatibility. Use when creating or modifying HTTP endpoints, webhooks, or any API contract.
---

# API Design

An API is a promise. Breaking it breaks other people's software. Design like the contract will outlive the implementation — because it will.

## Resources & naming

- URLs are **nouns, plural**: `/orders`, `/orders/{id}`, `/orders/{id}/items`. The HTTP method is the verb.
- Nest only one level (`/users/{id}/orders` ok; `/users/{id}/orders/{oid}/items/{iid}` — just use `/order-items/{iid}`).
- Actions that don't map to CRUD: sub-resource verbs are acceptable and clearer than tortured nouns: `POST /orders/{id}/cancel`, `POST /emails/{id}/resend`.
- kebab-case in paths, camelCase (or snake_case — pick ONE per API) in JSON bodies. Consistency across the whole API matters more than which convention.
- IDs: opaque strings from the client's perspective. Prefer prefixed IDs (`ord_8f3k2m`) — self-describing in logs, greppable, and you can change the internal representation later. Never expose auto-increment integers if enumeration is a risk.

## Methods & status codes (the ones that matter)

| Situation | Answer |
|---|---|
| Read | `GET` — never mutates. Cacheable. |
| Create | `POST /orders` → `201` + `Location` header + the created object |
| Full replace | `PUT` (idempotent) |
| Partial update | `PATCH` with just the changed fields |
| Delete | `DELETE` → `204`; deleting twice → second call `404` or `204` (pick one, document it) |
| Success, nothing to return | `204` |
| Validation failed | `400` (malformed) / `422` (well-formed but semantically invalid) |
| Not logged in | `401` |
| Logged in, not allowed | `403` (or `404` to hide the resource's existence — deliberate choice) |
| Conflict (duplicate, stale version) | `409` |
| Rate limited | `429` + `Retry-After` header |
| Our fault | `500` — and log it loudly |

`GET`, `PUT`, `DELETE` must be idempotent. `POST` endpoints that create things should accept an `Idempotency-Key` header so client retries don't double-charge/double-create.

## Errors — one envelope, everywhere

```json
{
  "error": {
    "code": "INSUFFICIENT_FUNDS",
    "message": "Card was declined due to insufficient funds.",
    "details": [{ "field": "amount", "issue": "exceeds available balance" }],
    "requestId": "req_7Hf2..."
  }
}
```

- `code` is a **stable machine-readable string** clients can switch on — messages may be reworded, codes never change.
- Validation errors return **all** field errors at once, not first-failure-only (nobody enjoys fix-resubmit whack-a-mole).
- `requestId` in every error response — support tickets become greppable.
- Never leak stack traces, SQL, or internal class names in responses.

## Pagination, filtering, sorting

- **Cursor pagination by default**: `GET /orders?limit=50&cursor=eyJp...` → `{ "data": [...], "nextCursor": "..." }`. Offset pagination (`?page=3`) skips/duplicates rows when data changes underneath and dies at large offsets — acceptable only for small, static datasets or admin UIs.
- Always enforce a max `limit` (e.g. 100). An unbounded list endpoint is a self-DDoS button.
- Filtering: `?status=paid&createdAfter=2026-01-01`. Sorting: `?sort=-createdAt` (minus = descending).
- Return list responses in an envelope (`{ "data": [...] }`), never a bare array — you'll need to add `nextCursor`/metadata later, and a bare array can't grow.

## Data conventions

- **Timestamps: ISO 8601 in UTC, always** — `"2026-07-14T09:30:00Z"`. Suffix field names with `At` (`createdAt`, `expiresAt`).
- **Money: integer minor units + currency** — `{ "amount": 1999, "currency": "USD" }`. JSON numbers are floats; floats and money never mix.
- Booleans over stringly-typed state where it's truly binary; enums (documented, closed set) for status fields. Document that clients must tolerate *unknown* enum values (you'll add more).
- `null` vs. absent: pick semantics and document (common: absent in PATCH = don't change; null = clear the value).

## Versioning & compatibility

- **Additive changes are free**: new optional fields, new endpoints, new enum values (if clients were warned). Ship them without ceremony.
- **Breaking changes**: removing/renaming fields, changing types/semantics, tightening validation. These require a new version — URL versioning (`/v2/orders`) is the pragmatic default; header versioning is purer but harder to debug.
- Realistic plan: design v1 carefully enough that you can live on additive changes for years. Version the whole API, not individual endpoints.
- Deprecate loudly: `Deprecation` header, docs, changelog, then a sunset date. Measure usage before removal.

## Webhooks (if you send them)

- Sign payloads (HMAC-SHA256 with a per-endpoint secret); receivers must verify.
- Deliver **at-least-once** with retries + backoff; include an event `id` so receivers can dedupe.
- Send a thin event (`{ id, type, dataId }`) and let receivers fetch fresh state — avoids acting on stale payloads.
- Receivers respond `2xx` fast (enqueue, don't process inline).

## Security defaults (see the `security` skill for depth)

- AuthN on every endpoint by default; opt-out (public) is explicit and reviewed.
- AuthZ = ownership/permission checks on the **object**, not just the route: `WHERE id = ? AND user_id = ?`. The #1 real-world API vulnerability is fetching by ID without checking the caller owns the ID (IDOR/BOLA).
- Rate-limit per token/IP; validate request bodies against a schema; reject unknown content types.

## Process

Write the contract first — an OpenAPI sketch or even just example request/response pairs in the PR description. Contract-first flushes design flaws out before there's code attached to defend.
