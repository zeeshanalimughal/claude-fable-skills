# Pre-deploy checklist

> Run before anything ships to production. Also works as a final prompt to an AI:
> *"Audit this change against the following checklist and report violations."*

## The change itself
- [ ] Diff re-read end-to-end after the last edit (no debug prints, commented code, stray files, TODO-without-ticket)
- [ ] Lint, typecheck, full test suite green — on CI, not just locally
- [ ] New behavior covered by a test; the fixed bug has a regression test
- [ ] Feature verified by actually running it: happy path + one edge + one error case
- [ ] No new dependency that wasn't consciously approved

## Data & migrations
- [ ] Migration is backwards-compatible with the currently-running code (expand–migrate–contract)
- [ ] Migration tested against production-sized data (duration! locks!)
- [ ] Rollback story exists: reverting code won't break against the migrated schema
- [ ] Backfill batched, resumable, and idempotent

## Config & secrets
- [ ] New env vars: set in prod, documented, app fails fast if missing
- [ ] No secrets in code, logs, or client bundles; `.env` not committed
- [ ] Third-party keys are production keys with least-privilege scopes

## Failure readiness
- [ ] External calls have timeouts + bounded retries; non-idempotent operations protected (idempotency keys)
- [ ] Errors are logged with context (requestId) and surfaced to users in human language
- [ ] Feature flag in place if this is risky (deploy ≠ release); flag default is OFF
- [ ] Rollback is one action (revert deploy / flip flag) and you know who does it

## Observability
- [ ] You can tell from dashboards/logs whether this change is healthy (what metric will move if it breaks?)
- [ ] Alerts exist for the new failure modes that matter
- [ ] Deploy is annotated/traceable (SHA, who, when)

## Timing & humans
- [ ] Not deploying Friday evening / right before being unreachable
- [ ] Whoever's on call knows this is going out and what "bad" looks like
- [ ] User-facing change: changelog/support/docs updated
