# Code review checklist (the quick pass)

> The 10-minute reviewer pass, ordered by value. Full methodology: `skills/code-review`.
> As an AI prompt: *"Review this diff against each item; report findings as [blocking]/[question]/[nit] with file:line and the failure scenario."*

## Intent
- [ ] I read the ticket/description first — and the diff actually solves it
- [ ] Nothing unrelated smuggled in (drive-by refactors, stray files, formatting noise)

## Correctness
- [ ] Logic: inverted conditions, off-by-one, `&&`/`||` mixups, copy-paste branch not updated
- [ ] Async: every promise awaited or handled; no race between check and act
- [ ] Edge cases: empty, null, zero, negative, duplicate, huge, unicode
- [ ] Every map/dict access: key can be missing? Every division: zero? Every loop: empty/huge collection?

## Failure paths
- [ ] External calls: timeout + what happens on failure
- [ ] No swallowed errors (empty catch, `catch → log → continue as if fine`)
- [ ] Partial failure of multi-step operations is handled (transaction / idempotent retry / compensation)

## Security
- [ ] Input validated at the boundary; queries parameterized
- [ ] Authz on the object, not just the route (caller owns the id it's touching?)
- [ ] No secrets/PII in code, logs, or client-visible responses

## Data
- [ ] Migration backwards-compatible with running code; big-table operations batched
- [ ] New query patterns have matching indexes
- [ ] No float money; timestamps UTC

## Tests
- [ ] The change's core behavior and its edge cases have tests
- [ ] Tests assert behavior (would survive a refactor), not implementation
- [ ] Bugfix includes the regression test that fails without the fix
- [ ] No logic in tests; expectations hard-coded, not re-derived

## Maintainability
- [ ] The next person can understand this cold (names honest, no unexplained magic values)
- [ ] Right home for the logic (module boundaries respected; no new circular deps)
- [ ] New dependency justified (maintained, needed, couldn't be 30 lines of own code)

## Feedback quality (for the reviewer)
- [ ] Severity labeled: [blocking] / [question] / [nit]
- [ ] Every [blocking] states the concrete failure scenario, not just preference
- [ ] Something genuinely good got acknowledged
