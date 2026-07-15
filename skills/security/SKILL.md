---
name: security
description: Practical application security — injection, authentication, authorization, secrets, and input validation. Use when writing any code that handles user input, auth, files, money, or personal data; when reviewing for vulnerabilities; or when storing credentials.
---

# Application Security

Almost every real breach is one of a dozen boring, well-known mistakes. Master the boring things.

## The mental model

**Never trust input; check authorization on every object; keep secrets out of code; let the platform do the crypto.** Everything below is these four rules applied.

Trust boundary rule: any data that originates outside your process — request bodies, headers, cookies, query params, file uploads, webhook payloads, DB values written by users, LLM outputs — is attacker-controlled until validated. Validate at the boundary; sanitize at the sink.

## Injection — parameterize everything

- **SQL**: parameterized queries / prepared statements, always. String concatenation into SQL is banned even for "safe" values — table/column names that must be dynamic come from an allowlist, never from input.
- **Command**: don't shell out with interpolated strings. Use exec-style APIs with argument arrays (`execFile("git", ["clone", url])`, `subprocess.run([...])`, never `shell=True` with input).
- **Path traversal**: any filename from a user gets resolved and checked: `resolved = realpath(base + name); assert resolved.startsWith(base)`. Reject `..`, absolute paths, and null bytes.
- **XSS**: modern frameworks escape by default — the vulnerabilities are the escape hatches: `dangerouslySetInnerHTML`, `v-html`, `innerHTML`, `document.write`. If you must render user HTML, sanitize with a maintained library (DOMPurify) and add a CSP header as backstop.
- **SSRF**: if users can supply a URL your server fetches (webhooks, importers, image proxies), block private ranges (169.254.x.x, 10.x, 172.16–31.x, 192.168.x, localhost) *after* DNS resolution, and disable redirects or re-validate each hop.

## Authentication

- **Never build your own password storage if a managed option exists** (identity provider, framework auth). If you must: bcrypt/argon2id with per-password salt (the library handles this) — never MD5/SHA-anything, never reversible encryption, never plaintext. Verified: yes this still needs saying.
- Sessions: httpOnly + Secure + SameSite=Lax (or Strict) cookies. Tokens in `localStorage` are readable by any XSS — cookies with httpOnly are not.
- JWTs if you use them: short expiry (minutes–hours) + refresh tokens; verify signature *and* algorithm (reject `alg: none`); don't put secrets/PII in the payload (it's only base64); have a revocation story before you need one.
- Rate-limit and add backoff on login/reset/OTP endpoints (credential stuffing is automated). Generic error: "invalid credentials" — never reveal whether the email exists (same rule for password reset responses).
- Password reset tokens: single-use, expire ≤1h, invalidate on use and on password change; hash them in the DB like passwords.

## Authorization — where the real bugs live

- **IDOR/BOLA is the #1 real-world API vulnerability**: an endpoint fetches `/orders/{id}` and forgets to check the caller owns order `{id}`. Every object access includes the ownership/permission predicate: `WHERE id = ? AND user_id = ?` — or a centralized policy check. "The UI doesn't show other people's IDs" is not authorization.
- Check authz **server-side, per request, at the data layer or a single choke point** — not scattered per-route where one new route forgets.
- Deny by default: new endpoints require auth unless explicitly, reviewably marked public.
- Privilege escalation checks: can a user modify their own `role` field via a mass-assignment/PATCH? Allowlist the fields clients may set — never bind request bodies directly to DB models.
- Admin functions: separate authorization check (not just `isLoggedIn`), audit-logged.

## Secrets

- Secrets never appear in: source code, git history, client-side bundles (`NEXT_PUBLIC_`/`VITE_` prefixed vars ship to the browser!), logs, error messages, screenshots, or LLM prompts.
- Storage ladder: env vars from a `.env` (gitignored, with a committed `.env.example` of names only) → secret manager (cloud KMS/Vault) as you grow.
- If a secret ever touches git: **it is burned. Rotate it.** Rewriting history is cleanup, not remediation — assume it was cloned.
- Scope keys minimally (read-only where read is all you need) and rotate on team departure.

## Input validation & uploads

- Validate **shape, type, length, range, and allowlisted values** at the boundary with a schema (zod/pydantic/JSON Schema). Reject unknown fields. Inner code then trusts its inputs.
- Validate business rules server-side even if the UI also validates — the UI is a convenience, not a control.
- File uploads: cap size; verify content type by magic bytes not extension or client header; generate your own filename (never use the client's); store outside the web root or in object storage; serve with a forced content-type; image files go through a re-encoder (strips polyglot payloads).
- Deserialization: never `pickle.loads` / `yaml.load` (use `safe_load`) / `eval` / `Function(str)` on external data.

## Web platform defenses (cheap wins)

- HTTPS everywhere + HSTS.
- Cookies: `httpOnly; Secure; SameSite=Lax` minimum.
- Headers: `Content-Security-Policy` (even a loose one), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` (or CSP frame-ancestors).
- CORS: explicit origin allowlist. `Access-Control-Allow-Origin: *` with credentials is never correct; reflecting the request's Origin unchecked is the same bug in disguise.
- CSRF: SameSite cookies cover most cases; state-changing endpoints called cross-origin need CSRF tokens.

## Dependencies & supply chain

- Lockfiles committed; CI runs `npm audit` / `pip-audit` / Dependabot-equivalents; upgrade on a cadence, not only in emergencies.
- Before adding a dependency: maintained? popular enough to be scrutinized? Could you write the 30 lines yourself instead? Typosquatting check on the exact package name.

## LLM-specific (if the app calls an LLM)

- LLM output is untrusted input: never `eval` it, never run its SQL/shell unsandboxed, escape it before rendering as HTML.
- Prompt injection: any user/web/document content in the prompt can hijack instructions. Least-privilege the tools the model can call; require human confirmation for destructive/outward actions; never put secrets in prompts.

## Logging & data

- Never log: passwords, tokens, session IDs, full card numbers (PCI), or raw PII where avoidable. Redact by middleware, not by hoping.
- Encrypt sensitive data at rest where the platform offers it; TLS in transit is non-negotiable.
- Have a data deletion story (GDPR-shaped laws apply to almost everyone eventually).
