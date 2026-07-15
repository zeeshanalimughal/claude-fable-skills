---
name: refactoring
description: Safe, incremental refactoring workflow — when to refactor, how to do it without breaking behavior, and the catalog of moves. Use when restructuring, cleaning up, extracting, renaming, or modernizing existing code.
---

# Refactoring

Refactoring = changing structure **without changing behavior**. The moment behavior changes, it's not a refactor — it's a rewrite wearing a disguise, and it needs different (more careful) handling.

## The iron rules

1. **Never mix refactoring and behavior change in one commit.** Reviewers can verify "structure changed, behavior identical" OR "behavior changed as intended" — not both simultaneously.
2. **Tests green before, green after, unchanged in between.** If you must change tests during a refactor, they were testing implementation, not behavior — fix that first.
3. **Small steps, always compiling.** Each step should leave the codebase working. If you're 200 lines deep in a broken state, back up.
4. Refactor *with* a purpose: to make the next feature easy, to kill a recurring bug source, to remove a proven pain. Never "while I'm here" gut renovations.

## Workflow

1. **Characterize first.** No tests around the code? Write characterization tests that pin down *current* behavior (even weird behavior — pin it, then decide separately whether to fix it).
2. **Prepare → change → cleanup** ("make the change easy, then make the easy change"): first refactor so the feature drops in cleanly, then add the feature, then tidy.
3. Use automated refactors (IDE rename, extract) over manual editing wherever available — they don't typo.
4. Commit after each complete step. A refactor should be a chain of tiny, individually-revertible commits.
5. Verify with more than tests when stakes are high: diff the runtime output (golden files), compare query plans, screenshot-diff UI.

## The catalog (most-used moves)

| Move | When |
|---|---|
| **Extract function** | A block needs a comment to explain it; duplicated logic |
| **Inline function** | The abstraction is just indirection — name says no more than the body |
| **Extract variable** | A complex expression needs a name: `const isEligible = age >= 18 && country in EU` |
| **Rename** | The name lies or mumbles. Cheapest, highest-value refactor there is |
| **Move function/field** | It talks to another module's data more than its own (feature envy) |
| **Replace conditional with polymorphism / lookup map** | The same `switch(type)` appears in 3+ places |
| **Replace magic value with constant** | Any unexplained literal |
| **Introduce parameter object** | The same 3–4 params travel together everywhere |
| **Replace nested conditionals with guard clauses** | Arrow-shaped code |
| **Split loop** | One loop doing two jobs — split, then optimize *if measured* as needed |
| **Replace primitive with type** | Email-as-string, money-as-float, id-as-int passed around naked |
| **Encapsulate collection** | Callers mutate an exposed list — return copies or expose add/remove |

## Strangler pattern (for big/legacy migrations)

Never big-bang rewrite a working system. Instead:
1. Put a seam in front of the old code (interface, facade, route).
2. Build the new implementation behind the seam, feature-flagged.
3. Migrate traffic incrementally (1% → 10% → 100%), comparing outputs (shadow mode: run both, diff results, serve old).
4. Delete the old path only after the new one has survived real traffic.

Rewrites fail because the old system's bug-fixes and edge-case handling are undocumented requirements. The strangler keeps them observable until re-learned.

## Deciding: refactor vs. leave it

Refactor when: you're about to change that area anyway; the same bug keeps recurring there; every feature in that area takes 3x longer than it should.

Leave it when: it's ugly but stable and rarely touched (ugly ≠ broken); you don't understand it yet (understanding first — see the `legacy-code` skill); a deadline is imminent (note it, schedule it); the "refactor" is really a personal style preference.

## Smells that justify the effort

- Shotgun surgery: one logical change requires edits in many files → consolidate the concept.
- Divergent change: one file changes for many unrelated reasons → split responsibilities.
- Data clumps, long parameter lists, feature envy → move logic to where the data lives.
- Speculative generality: interfaces with one implementation, hooks nobody uses, "for future flexibility" → delete; YAGNI.
- Comments explaining *what* → extract well-named functions until the comments are unnecessary.
