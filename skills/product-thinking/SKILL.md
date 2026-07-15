---
name: product-thinking
description: Turning vague ideas into buildable requirements — user problems, scoping, MVPs, and prioritization. Use when starting a new product/feature, when requirements are fuzzy, or when deciding what to build (and what not to).
---

# Product Thinking

Engineers fail more often by building the wrong thing well than the right thing badly. Product thinking is the skill of finding the right thing — and the smallest version of it.

## From idea to requirement

Every feature request should be traceable to this chain — if a link is missing, find it before coding:

**User** (who exactly?) → **Problem** (what can't they do / what hurts?) → **Current workaround** (what do they do today? — if "nothing", question whether the problem is real) → **Proposed solution** → **Success signal** (how will we know it worked?)

- Requests arrive as solutions ("add an export button"). Ask *what will you do with the export?* — the real need ("I re-import into Excel to compute totals") often has a 10x better answer ("show totals in the app").
- Write the user story with acceptance criteria before building:
  - *As a* [role], *I want* [action], *so that* [outcome].
  - Done means: [testable criteria, including the edge/error cases].
- The **"so that"** clause is the load-bearing part. If you can't fill it in convincingly, park the feature.

## Scoping — the core skill

- **Cut scope, not quality.** Ship fewer features that fully work over many features that half work. A half-broken feature costs trust; a missing feature costs nothing yet.
- Slice **vertically** (a thin end-to-end path a user can actually use) not horizontally ("first we build the whole backend"). Vertical slices deliver feedback and are shippable; horizontal layers deliver nothing until everything is done.
- The MVP question is not "what's the least we can build?" but **"what's the fastest way to learn whether this is worth building more of?"** Sometimes that's a prototype, a fake-door test, or a spreadsheet — not code.
- Walking skeleton first: the thinnest possible version working end-to-end (hardcoded values allowed), then flesh out. Integration risk dies first; demos exist from day two.
- Explicit **out-of-scope list** in every spec. Unstated non-goals become silent expansions.

## Prioritization

- Value ÷ effort, honestly estimated, is 90% of prioritization. Frameworks (RICE, MoSCoW) are ways to have the argument in numbers — fine, but don't let scoring theater replace judgment.
- Sequencing beats scoring: what unlocks what? What's a one-way door needing early care? What kills the project if it turns out impossible (do that first — **attack the riskiest assumption first**, not the easiest task).
- Distinguish: *must be great* (the core loop, the reason users come) vs. *must merely exist* (login, settings — meet the standard pattern, spend zero innovation here) vs. *can wait*.
- Maintenance/bugs/tech debt: reserve a standing fraction (~20%) rather than negotiating each item against features — that negotiation always loses.

## Edge cases are product decisions

For every feature, walk the lifecycle before coding — each answer is a requirement someone must decide (don't let the code decide by accident):
- Empty state: brand-new user, zero data — what do they see? (First-run experience is the most-seen state you never test.)
- Error state: the operation fails — what does the user see and what can they do?
- Loading/slow state, huge-data state (1 item vs 10,000).
- Concurrent state: two tabs, two users, stale data.
- Deletion/undo: what's recoverable? For how long?
- Permissions: who can see/do this? What does everyone else see?

## Measuring success

- Decide the success metric **before** shipping, and how you'll capture it. "Feature shipped" is output; "30% of weekly actives used it twice" is outcome.
- Instrument the funnel of the feature (saw it → tried it → succeeded → returned). Most features fail at "saw it".
- Beware metric gaming and vanity metrics (signups without retention, page views without task completion). One north-star metric + a guardrail metric (that must not degrade) is a robust default.

## Saying no (the highest-leverage product act)

- Every yes is a no to something else, plus a permanent maintenance tax.
- Good no's: "not now — revisit when X"; "solves too few users' problems for its cost"; "conflicts with what the product is". Keep a decided-against log so no's don't get relitigated fresh each quarter.
