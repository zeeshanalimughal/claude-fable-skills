# Bug report template

> A bug report's job: let someone else reproduce the problem without talking to you.
> If it can't be reproduced from this document, it isn't reported yet — it's rumored.

```markdown
## Summary
<!-- One sentence: what is broken, from the user's perspective. -->

## Impact & severity
- **Who is affected:** <all users / users with X / only me>
- **Severity:** <blocker: no workaround | major: painful workaround | minor: cosmetic>
- **Since when:** <first seen; did it ever work? what changed around then — deploy, config, data?>

## Steps to reproduce
<!-- Numbered, minimal, from a known starting state. The shortest path that shows the bug. -->
1. Go to ...
2. Click ...
3. Observe ...

**Reproduction rate:** <always / ~50% / once>

## Expected behavior
<!-- What should have happened. -->

## Actual behavior
<!-- What happened instead. Exact error text, not a paraphrase. -->

## Evidence
<!-- The difference between a 5-minute fix and a 3-day hunt: -->
- Error message / stack trace (complete, in a code block)
- Screenshots or recording
- Request/response (redact tokens!)
- Relevant log lines + requestId
- Console/network errors (browser bugs)

## Environment
- App version / commit / deploy:
- OS + browser/runtime + versions:
- Account / data specifics: <e.g. "only accounts with >100 orders">

## Workaround (if any)

## Notes / suspicions
<!-- Optional: what you've ruled out, git blame findings, related issues. -->
```
