---
name: debugging
description: Systematic root-cause debugging methodology. Use when investigating a bug, error, crash, test failure, or any "it doesn't work" / "why is this happening" situation — before attempting any fix.
---

# Debugging

Debugging is a science experiment, not a guessing game. The rule that matters most: **understand the root cause before writing the fix.** A fix without a diagnosis is a new bug with better marketing.

## The method

1. **Reproduce first.** A bug you can't reproduce on demand is a bug you can't verify as fixed. Shrink the reproduction to the minimum: smallest input, fewest steps, ideally a failing test.
2. **Read the error. Actually read it.** The message, the error type, and the *first* stack frame in *your* code. 50% of bugs are fully explained by the error text people skim past.
3. **State what you know vs. what you assume.** Write down: expected behavior, actual behavior, when it last worked, what changed. The bug lives in the gap between an assumption and reality.
4. **Bisect the search space.** Don't read code linearly — halve the problem:
   - Binary search over the data path: is the value already wrong at the API boundary? At the DB read? At render?
   - Binary search over time: `git bisect` when "it worked last week".
   - Binary search over the input: does half the payload still trigger it?
5. **Form one hypothesis, design the cheapest test that could disprove it.** "If X is the cause, then adding this log will show Y." Run it. Hypothesis dead? Pick the next one. Never change two things at once.
6. **Fix the cause, not the symptom.** A `null` check that silences a crash usually hides the real question: *why was it null?* Trace back to where the invariant was first violated and fix there.
7. **Verify + protect.** Re-run the reproduction; confirm fixed. Add a regression test that fails without the fix. Then look for the same bug pattern elsewhere in the codebase — bugs travel in herds.

## Priors: check the boring things first

In rough order of likelihood:
- Typo / wrong variable / off-by-one / copy-paste error in recently changed code
- Stale state: cache, build artifacts, `node_modules`, hot-reload ghost, old deploy, browser cache
- Environment mismatch: env vars, config, versions, timezone, locale, OS path separators
- Async ordering: something read before it was written; unawaited promise; race between two requests
- Boundary values: empty list, empty string, `null`/`undefined`/`None`, 0, negative, unicode, very large
- The bug is not where the error appears — errors surface downstream of causes

"It works on my machine" = an environment diff. Diff the environments, not the code.

## Techniques

- **Print/log debugging is legitimate.** Log at boundaries with labels and values: `console.log('afterParse', { userId, items: items.length })`. Remove them before committing.
- **Debugger** when control flow is the mystery: breakpoints beat 50 print statements for stepping through branching logic.
- **Rubber-duck in writing**: explain the bug in full sentences (to the user, in a comment, anywhere). Half the time you'll spot it mid-sentence.
- **Read the actual data**, not what you think it is: dump the real payload/row/response. Schema drift and surprise `null`s hide here.
- **Diff against a working state**: last green commit, working environment, passing test. `git diff`, config diff, dependency lockfile diff.
- **Check the dependencies' issue trackers** when the stack trace bottoms out in a library — but only after ruling out your own code. It's ~95% your code.

## Specific bug classes

| Symptom | First suspects |
|---|---|
| Works locally, fails in prod | Env vars, secrets, build mode differences, case-sensitive paths, missing files in image |
| Intermittent / flaky | Race condition, test order dependence, time/timezone, network, shared mutable state |
| Slow suddenly | New N+1 query, missing index after data growth, retry storm, memory pressure → GC |
| Off-by-one / boundary | `<` vs `<=`, inclusive vs exclusive ranges, 0- vs 1-indexed, `slice` semantics |
| Encoding garbage | UTF-8 vs latin-1, BOM, URL-encoding applied twice or not at all |
| Date/time wrong | Timezone conversion, DST edge, comparing local to UTC, month 0-indexing (JS) |
| "Cannot read property of undefined" | Data shape assumption broken — log the object one level up |
| Heisenbug (vanishes when observed) | Timing/race — logging changed the timing; look for missing await/lock |

## Anti-patterns — never do these

- Shotgun debugging: changing random things until it "works". You've now got two bugs and no knowledge.
- Fixing the test instead of the code (unless the test is genuinely wrong — prove it first).
- Catching-and-swallowing the exception to make the error go away.
- Declaring victory without re-running the original reproduction.
- Blaming the compiler/framework/library before you've isolated a minimal case that proves it.

## When stuck (>30 min no progress)

1. Re-read the error from scratch as if seeing it for the first time.
2. Question your firmest assumption — verify it with evidence ("is this code even running? add a crash to check").
3. Shrink the reproduction further; delete half the code and see if it still happens.
4. Explain it aloud / in writing to someone else.
5. Take the walk. Seriously.
