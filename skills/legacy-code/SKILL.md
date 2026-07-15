---
name: legacy-code
description: Understanding and safely changing unfamiliar or legacy codebases — code reading strategy, characterization tests, and low-risk change techniques. Use when working in a codebase you don't know, inheriting old code, or making changes to poorly-tested systems.
---

# Legacy & Unfamiliar Code

"Legacy code" = code you're afraid to change, usually because you can't predict what breaks. The cure is building a model of the system and a safety net around your change — in that order.

## Reading a codebase (the 30-minute recon)

Don't read files alphabetically. Build the map top-down:
1. **Run it first.** A running system teaches faster than any reading. Follow the README; where the README lies, you've found doc-debt landmines to note.
2. **Entry points**: main/server startup, route definitions, job schedulers, event consumers. This is the table of contents.
3. **The data model**: schema/migrations/core types. Data structures reveal the domain better than code — nouns first, verbs second.
4. **Folder shape + git archaeology**: `git log --oneline -30` (what's being worked on), most-changed files (`git log --format= --name-only | sort | uniq -c | sort -rn | head -20`) — the hotspots are where the business lives *and* where the danger lives.
5. **Trace ONE flow end-to-end** — the most important user action (checkout, publish, whatever the product *is*): request → validation → logic → persistence → response. Depth on one path beats breadth on all paths.
6. Take notes as you go (a `NOTES.md` of "X calls Y", "orders live in these 3 tables", surprises). Your notes become the missing docs — and excellent AI-assistant context.

Reading techniques:
- Follow one variable/value through its lifetime rather than reading whole functions.
- Find-usages beats find-definition for understanding *purpose*: how something is *called* tells you what it's *for*.
- Read tests (when they exist) as executable specs of intended behavior.
- Debugger/print-trace one real request when static reading stalls — runtime truth beats guessed control flow.
- Ask an AI to summarize files/modules — then verify the summary against one traced flow (trust, but calibrate).

## The prime directive of changing legacy code

**Preserve existing behavior — including behavior you think is a bug — unless you're deliberately, visibly changing it.** Odd-looking code often encodes an invisible requirement (the workaround for the client that sends malformed dates; the sleep that dodges a race). Chesterton's Fence: understand why the fence exists before removing it. `git blame` and the linked ticket are your friends; "this looks wrong" is a hypothesis, not a license.

## Making changes safely (the loop)

1. **Characterize before you change**: write tests that pin down what the code *currently does* around your change site (feed inputs, assert current outputs — even ugly ones). No test infrastructure? Golden-master it: capture real outputs for a set of real inputs, diff after changes.
2. **Find or create a seam** — a place to isolate the code under change: extract the tangled logic into a function you *can* test; introduce a parameter for the hardwired dependency (clock, DB call, global). Smallest intervention that makes the change testable.
3. Make the change in the seam, keep the characterization tests green (except where you intended change — those diffs are your change's receipt).
4. **Small, reversible steps**: one behavior-preserving refactor commit, then one behavior-change commit (see `refactoring`). If deploy risk is real: feature-flag it, or shadow-run new against old and diff.
5. Leave it better documented than found: the notes you took, a comment on the landmine you discovered, an ADR if you made a real decision.

## Working without tests (the common reality)

- Don't halt for a full test-writing crusade; build the net *just around your change* — characterization tests for the touched behavior only. Coverage grows change by change, where it's actually needed.
- Manual verification, then made honest: write down the exact manual checks you ran (inputs, steps, expected screens/outputs) in the PR. A written checklist beats "clicked around, seemed fine".
- Log-based verification for hairy prod behavior: add structured logs around the old path first, learn actual traffic/edge shapes from a few days of data, *then* change with knowledge instead of guesses.

## Prioritizing improvement (where to spend cleanup budget)

- **Hotspot rule**: improve code in proportion to how often it changes. Frequently-changed + complex = pay down now (it taxes every change). Never-touched + ugly = leave it alone forever; ugly-but-stable is a fine retirement.
- Improve on the way through (boy-scout: better name, extracted function, added test) — bounded, low-risk, compounding. Grand rewrites: see `refactoring`'s strangler pattern, and default to no.
- Delete fearlessly what's provably dead (no references, no traffic — verify with logs/search, then remove). Dead code is pure comprehension tax. Version control remembers.
