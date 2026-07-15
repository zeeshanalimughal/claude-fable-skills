---
name: problem-solving
description: Structured reasoning for hard problems — first-principles decomposition, tradeoff analysis, and decision-making. Use when a task is ambiguous, has multiple valid approaches, involves "how should I/we...", or before committing to any significant technical decision.
---

# Problem Solving & Decision Making

The quality of a solution is capped by the quality of the problem statement. Spend thinking budget there first.

## Step 0: Solve the right problem

- Restate the problem in your own words, in one sentence. If you can't, you don't understand it yet.
- Ask **"what is the actual goal?"** — the stated request is often a proposed solution to an unstated problem ("add a cache" → the real problem is "page is slow" → the real cause may be an N+1 query, no cache needed).
- Apply the **Five Whys** to requests: why is this needed? until you hit the underlying need.
- Identify the constraint that actually binds: time? money? correctness? scale? maintainability? Most "hard" decisions are easy once you know which constraint dominates.
- Ask: **what happens if we do nothing?** If the answer is "not much", the problem may not be worth solving.

## Decomposition

- Break the problem until each piece is either (a) trivially solvable or (b) a known hard thing with a known name. Named problems have documented solutions.
- Separate the **essential complexity** (inherent to the problem) from **accidental complexity** (created by tools, legacy, or process). Attack accidental complexity first — it's free wins.
- Find the **inversion**: instead of "how do I make X happen", ask "what guarantees X cannot happen?" and remove those blockers.
- Work backwards from the desired end state: what must be true immediately before success? And before that?
- For debugging-shaped problems: binary search the space (see the `debugging` skill).

## First-principles checklist

When stuck or when conventional wisdom feels wrong:
1. List what you *know* to be true (verified facts) vs. what you *believe* (assumptions inherited from convention).
2. Challenge each assumption: "what if this were false?" — the breakthrough usually hides behind the assumption everyone stopped questioning.
3. Rebuild the solution from the verified facts only.

## Tradeoff analysis — the honest way

- **There are no solutions, only tradeoffs.** Any analysis that presents an option with no downsides is incomplete — find the downside or distrust the analysis.
- Compare options on the *same* axes: build a small table — option × (complexity, performance, cost, reversibility, time-to-ship, operational burden).
- Weight by **reversibility**: 
  - *Two-way doors* (easily reversed: naming, internal structure, most code) → decide fast, iterate.
  - *One-way doors* (public APIs, database schemas, data formats, product promises, deleted data) → slow down, get it right.
- Prefer the option that **preserves optionality** when uncertainty is high: the simple thing that doesn't block the fancy thing later.
- Time-box analysis. If two options survive scrutiny, they're probably equivalent — pick the simpler one and move.

## Default heuristics (strong opinions, loosely held)

- **Simplicity wins.** The best code is no code; the best service is no service; the best abstraction is the one you didn't write yet.
- **Boring technology**: choose well-understood tools for the 90% and spend your innovation budget on the 10% that differentiates the product.
- **Do the dumbest thing that could possibly work** first. It clarifies the problem, and shockingly often, it ships.
- **Make it work → make it right → make it fast.** In that order. Never start with fast.
- When estimating: take your gut estimate, then double it — you're estimating the happy path and forgetting integration, review, and the unknown unknowns.
- If a decision requires a meeting-sized justification, write it down as an ADR (see `templates/adr.md`). Writing exposes holes that talking hides.

## Communicating a decision

Structure: **Recommendation first**, then reasoning.
1. "I recommend X."
2. The problem and the binding constraint.
3. Options considered, with the one-line reason each was rejected.
4. Risks of X and how they're mitigated.
5. What would change the decision (tripwires: "if traffic exceeds N, revisit").

## Anti-patterns

- **Analysis paralysis**: researching option #7 when options #1 and #2 were both fine.
- **Solution in search of a problem**: adopting the tech first, inventing the justification second.
- **Sunk cost**: continuing an approach because of invested effort. The only question: knowing what you know now, would you start this way?
- **Cargo culting**: "Google does it" — Google has 10,000 engineers and your problem is not their problem.
- **Premature generalization**: solving the class of problems when you were asked to solve one problem.
- **Bikeshedding**: spending decision energy proportional to how easy something is to argue about, not how much it matters.
