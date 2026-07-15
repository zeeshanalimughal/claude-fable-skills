---
name: planning-estimation
description: Breaking down work, sequencing tasks, and estimating honestly — turning a feature or project into an executable plan. Use when planning any multi-step piece of work, sizing a feature, or when asked "how long will this take" or "how should we approach this".
---

# Planning & Estimation

A plan is not a promise — it's a tool for finding risk early and sequencing work so the scary parts fail fast and the useful parts ship soon.

## Breaking down work

1. Start from the **spec** (see `product-thinking` / `templates/feature-spec.md`): what does done mean, for whom, with which edge cases?
2. **Walk the vertical slice**: for the core user action, list every layer it touches (UI → API → logic → data → external services). That list is your first task breakdown — and it flushes out the integration points, which is where effort hides.
3. Split into tasks that are: **independently completable, verifiable when done** ("endpoint returns paginated results with tests" — not "work on backend"), and ideally ≤1 day each. A task you can't verify is a task you can't finish, only abandon.
4. Mark **dependencies and unknowns** explicitly. Two special task types deserve first-class status:
   - **Spikes**: time-boxed investigations of unknowns ("2h: confirm the API supports webhooks for X"). Output = knowledge + a decision, not code.
   - **Walking skeleton**: the thinnest end-to-end path, first. Everything after is fleshing out a working system rather than assembling parts and praying at the end.
5. Sequence by: (a) riskiest assumption first — the thing that could kill the design; (b) unlocks-most next; (c) then value order. Never save integration, migration, or "hook it all together" for last — those are the highest-variance items and belong early.
6. Write the plan down, however briefly — a numbered list in the ticket/PR. Plans in heads can't be reviewed, and reviewing a plan is 10× cheaper than reviewing its wreckage.

## Estimation — why it's always wrong, and how to be less wrong

You estimate the coding of the happy path; reality includes edge cases, integration, review cycles, environment issues, meetings, and the unknown unknowns. Hence the universal experience: everything takes 2–3× the gut number.

Making estimates honest:
- **Decompose first, estimate the pieces** — errors partially cancel; one big gut number compounds optimism. Anything estimated >3 days isn't understood yet: break it down or spike it.
- Use **ranges tied to confidence**: "3–5 days if the API works as documented; +3 if we hit auth issues". A range communicates the uncertainty a point estimate hides. When forced to a point: give the number you'd bet on, not the one that sounds impressive.
- **Reference-class check**: what did the last similar-shaped task *actually* take (check the tickets — memory flatters)? History beats introspection.
- Multiply for the forgotten constants: testing, review + rework, deploy, docs ≈ as long as the initial coding. If your number only covers "code written", double it.
- Estimate in **effort**, convert to calendar with real availability (a "3-day task" for someone 50% allocated is a week-plus).
- Re-estimate when facts change, and say so early. "This grew — here's why and the new number" on day 2 is professionalism; silence until the deadline is the actual failure.

## Scope management during execution

- The iron triangle: scope, time, quality — when time compresses, **cut scope, never quality** (quality debt is invisible until it's an outage; cut features are visible and reversible).
- Pre-agree the cut list: which parts of the spec are "must", "should", "cut-first". Deciding under deadline pressure produces the wrong cuts.
- **Scope creep detector**: any "while we're at it..." gets written down for later, not done now. Mid-task additions are how 3-day tasks become 3-week tasks with nothing shipped in between.
- Track by **remaining**, not by percent-done ("90% done" is famously the halfway point). The honest question: "what's left before someone can use it?"

## Risk management (lightweight)

For anything >1 week, spend 10 minutes listing: what could make this fail or double? (unknown tech, external team/API, data quality, one-way-door decisions, single point of knowledge). For the top 2–3: a mitigation (spike it, prototype it, ask now, decide later behind an interface). Revisit weekly. That's it — a top-3 risk list beats a 40-row risk register nobody reads.

## Anti-patterns

- Estimating to the answer someone wants to hear (thanks, it becomes the commitment).
- Planning the whole project in task-level detail upfront — detail-plan the next 1–2 weeks, milestone-plan the rest; detailed plans of week 8 are fiction with formatting.
- Confusing the plan with the goal: when reality diverges, replan toward the goal instead of marching the dead plan off the cliff.
- The 100%-utilization schedule: no slack = every surprise cascades. Plan to ~70–80%; surprises are not exceptions, they're the job.
