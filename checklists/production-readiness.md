# Production readiness checklist

> Before real users depend on it. This is the "will it survive contact with reality" audit —
> run it as a working session, not a rubber stamp. As an AI prompt: *"Assess this system against
> each item; answer with evidence from the code/config, not optimism."*

## Reliability
- [ ] Every external dependency call has a timeout, bounded retries with backoff+jitter, and a defined failure behavior
- [ ] The app survives its dependencies being down: DB restart, cache flush, third-party API outage — degraded, not dead (verify by actually killing them locally)
- [ ] Graceful shutdown: in-flight requests complete on deploy; background jobs checkpoint or re-run safely
- [ ] All background jobs idempotent (will run twice; will crash halfway — both must be safe)
- [ ] No single in-process state that prevents running 2 instances (sessions, local files, in-memory queues)

## Data safety
- [ ] Automated backups running, retention defined, and **restore tested end-to-end once** (an untested backup is a hope, not a backup)
- [ ] Destructive user actions are undoable or confirmed; deletes are recoverable for a defined window
- [ ] Migrations follow expand–migrate–contract; a code rollback won't break against the current schema

## Observability
- [ ] Structured logs with requestIds, retained and searchable
- [ ] Error tracking with alerting to a place humans actually look
- [ ] The four golden signals visible per endpoint: traffic, error rate, latency (p95/p99), saturation
- [ ] Alerts on symptoms users feel (error rate, latency, queue depth) with thresholds that won't cry wolf
- [ ] You can answer "is it healthy right now?" in under 60 seconds from one dashboard

## Security (full pass: `checklists/security-audit.md`)
- [ ] Security audit checklist run and findings triaged
- [ ] Rate limiting on auth and expensive endpoints
- [ ] Least-privilege credentials everywhere (DB user, API keys, cloud roles)

## Performance & capacity
- [ ] Load tested at ~3× expected peak on prod-like data; know the breaking point and the first bottleneck
- [ ] Slow-query check: no Seq Scans on hot paths, no N+1s on core endpoints (verified with EXPLAIN/profiler, not vibes)
- [ ] Unbounded growth handled: pagination caps, body size limits, log rotation, queue depth limits, TTLs on caches

## Operations
- [ ] Deploy is boring: automated, <15 min, zero-downtime, done twice this week
- [ ] Rollback is one action and was actually exercised once
- [ ] Runbook exists for the top 3 likely incidents: symptom → diagnosis → fix (written before the 3am it's needed)
- [ ] Someone is on the hook when alerts fire, and they have access to everything they need (logs, dashboards, deploy, DB)
- [ ] Secrets rotatable without a code deploy; documented who can rotate what

## Product hygiene
- [ ] Error states, empty states, and loading states shipped for every user-facing view
- [ ] Legal/privacy basics: privacy policy if collecting personal data, data deletion path, cookie/consent where applicable
- [ ] Support channel exists and reaches a human
