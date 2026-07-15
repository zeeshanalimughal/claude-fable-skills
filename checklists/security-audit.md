# Security audit checklist

> Run periodically, before launches, and after building anything touching auth, money, or PII.
> Works as an AI prompt: *"Audit this codebase against each item; report findings with file:line."*
> Depth on each topic: see the `security` skill.

## Injection & input
- [ ] All SQL is parameterized — zero string-built queries (grep for string concat/interpolation near query calls)
- [ ] No shell-out with interpolated input; exec-style arg arrays only
- [ ] File paths from users are resolved and checked against a base directory
- [ ] All request input validated by schema at the boundary (body, params, query); unknown fields rejected
- [ ] No `eval`, `Function(str)`, `pickle.loads`, `yaml.load` (unsafe) on external data
- [ ] User HTML sanitized (DOMPurify); no unaudited `dangerouslySetInnerHTML`/`innerHTML`
- [ ] User-supplied URLs fetched server-side are SSRF-guarded (private ranges blocked post-DNS)

## Authentication
- [ ] Passwords hashed with bcrypt/argon2 (never MD5/SHA/plaintext/reversible)
- [ ] Session cookies: `httpOnly; Secure; SameSite`; no tokens in localStorage
- [ ] Login/reset/OTP endpoints rate-limited; errors don't reveal account existence
- [ ] Reset tokens: single-use, short expiry, hashed at rest
- [ ] JWTs (if used): signature + algorithm verified, short expiry, no secrets in payload

## Authorization (where real breaches live)
- [ ] **Every object fetch/update checks ownership/permission** — `/orders/{id}` verifies the caller may access that id (IDOR)
- [ ] New endpoints require auth by default; public ones are explicitly marked and reviewed
- [ ] No mass assignment: request bodies bound to allowlisted fields, not raw models (can a user PATCH their own `role`?)
- [ ] Admin routes have separate authz + audit logging

## Secrets & data
- [ ] No secrets in git (scan history too — a leaked secret is a burned secret: rotate)
- [ ] No secrets in client bundles (`NEXT_PUBLIC_`/`VITE_` vars audited)
- [ ] Logs free of passwords, tokens, card numbers, bulk PII
- [ ] `.env` gitignored; `.env.example` documents names only
- [ ] TLS everywhere; sensitive data encrypted at rest where supported

## Web platform
- [ ] Security headers: CSP, `X-Content-Type-Options: nosniff`, frame-ancestors/X-Frame-Options
- [ ] CORS: explicit allowlist — no `*` with credentials, no reflected Origin
- [ ] CSRF covered (SameSite + tokens on cross-origin state changes)
- [ ] File uploads: size cap, magic-byte type check, server-generated names, stored outside web root

## Dependencies & ops
- [ ] `npm audit` / `pip-audit` clean of critical/high (or consciously triaged)
- [ ] Lockfiles committed; automated dependency update PRs enabled
- [ ] Base images/runtimes on supported versions, rebuilt recently
- [ ] Error responses never leak stack traces, SQL, or internal paths

## If the app uses LLMs
- [ ] Model output treated as untrusted (escaped before render, never eval'd, authz-checked)
- [ ] No secrets in prompts; destructive tools gated by confirmation
- [ ] Prompt injection considered for any external content entering prompts
