---
name: code-review
description: How to review code like a staff engineer — what to look for, in what order, and how to write feedback. Use when reviewing a diff, PR, or any request to "check", "review", or "look over" code.
---

# Code Review

A review has one job: **catch what the author couldn't see.** Style nits are the least valuable output; correctness, security, and design feedback are the most.

## Review order (highest value first)

1. **Does it do the right thing?** Read the ticket/intent first, then verify the diff actually solves it — including the edge cases the description implies but the code forgot.
2. **Correctness**: logic errors, off-by-ones, inverted conditions, wrong operator (`&&`/`||`), missing `await`, unhandled promise, mutation of shared state, copy-paste where one branch wasn't updated.
3. **Edge cases**: empty input, null/undefined, zero, negative, duplicates, unicode, very large input, concurrent execution, partial failure mid-operation.
4. **Security**: injection (SQL/command/path), unvalidated input reaching a sink, missing authz check (not just authn!), secrets in code, unsafe deserialization, PII in logs.
5. **Error handling**: what happens when the network call fails? When the file doesn't exist? Errors swallowed silently are bugs waiting for prod.
6. **Data changes**: migrations reversible? Backwards compatible with running code during deploy? Index on the new query pattern?
7. **Tests**: do they test behavior (survive refactoring) or implementation (break on any change)? Is the *bug-shaped* case covered — the exact edge this change is about?
8. **Design**: right place for this logic? Duplicating something that exists? Creating a dependency in the wrong direction? Will the next person understand it cold?
9. Style/naming — only if it hurts comprehension. Don't relitigate the formatter.

## The high-yield checklist

- Every loop: can the collection be empty? Can it be huge?
- Every dictionary/map access: can the key be missing?
- Every division/modulo: can the denominator be zero?
- Every string-built query/command/path: injection.
- Every `catch`: is the error logged with context, or swallowed?
- Every new endpoint: who is allowed to call it, and where is that checked?
- Every timestamp: UTC? What happens across DST/timezones?
- Every float used for money: block the PR.
- Every TODO: has an owner/ticket or shouldn't merge.
- Every config/env var added: documented? Has a sane default or fails loudly at startup?
- Concurrency: two users clicking at once; the same job running twice; check-then-act races (`if not exists → create`).
- Deleted/renamed things: any caller left behind? (Search, don't assume.)

## Reading strategy for big diffs

- Start from the entry point of the change (route/handler/main), not alphabetically by file.
- Read tests first — they state the intended behavior, then verify the code delivers it.
- For refactors: verify behavior preservation, ideally by confirming tests didn't change (or only mechanically).
- If a diff mixes refactoring with behavior change, ask to split it. Mixed diffs hide bugs.

## Writing feedback

- Label severity so the author can triage: **[blocking]** must fix; **[question]** genuine question; **[nit]** take or leave.
- Comment on the code, never the coder: "this branch drops the error" not "you dropped the error".
- Every blocking comment states *why* (the failure scenario), not just *what*: "if `items` is empty this throws — reachable when the cart was cleared in another tab."
- Suggest, don't command, on judgment calls; command on correctness.
- Praise genuinely good solutions — reviews that only carry negatives train people to hide their work.
- If there are more than ~3 blocking issues rooted in a misunderstanding, stop line-commenting and talk about the approach.

## Self-review (before submitting your own code)

Read your own diff top to bottom as if it were a stranger's:
- Remove debug leftovers, commented code, unrelated changes, accidental file additions.
- Check each file: "would this diff make sense to someone with only the PR description?"
- Write the PR description last, after re-reading the diff — describe **what** changed and **why**, plus how it was tested (see `templates/pull-request.md`).
