---
name: ai-pair-programming
description: The vibe-coding playbook — how to direct an AI coding assistant to produce reliable software: specs, scoping, context, verification, and recovering when the AI goes off the rails. Use when planning how to build something with AI, when AI output keeps missing the mark, or at the start of any AI-driven project.
---

# AI Pair Programming (The Vibe-Coding Playbook)

An AI coder is a very fast, very well-read engineer with no memory of your project, no stake in the outcome, and total confidence at all times. Your job shifts from writing code to **specifying, directing, and verifying**. The quality ceiling is set by the human's clarity, not the model's talent.

## The golden rules

1. **Spec before code.** One paragraph of intent + constraints beats ten rounds of correction. Use `templates/feature-spec.md` for anything non-trivial. The 5 minutes writing it are the highest-ROI minutes of the feature.
2. **Small increments, verified each step.** One feature/change per request, run it, then next. Asking for the whole app in one shot produces an unverifiable 3,000-line lump where bug #1 hides bug #7.
3. **Never merge what you haven't seen run.** AI code *looks* right at a glance — that's precisely its failure mode. Execute the happy path and one edge case, minimum, before moving on.
4. **You own the architecture.** Let the AI propose, but decisions about structure, data model, and dependencies are yours — they're the expensive-to-change parts (see `architecture`). AI defaults optimize for "plausible demo", not "your context".
5. **Keep the repo AI-legible**: a good CLAUDE.md/AGENTS.md (see `templates/claude-project-config.md`), consistent structure, typed code, tests. Everything that helps a new human hire helps the AI — and pays back every single session.

## Writing effective requests

Include (when relevant): the **goal** (user-visible outcome, not implementation steps), **where** (files/modules involved — pointing beats searching), **constraints** (stack, patterns to follow: "like the existing `orders` module", no new dependencies), **what done means** (behavior + edge cases + "tests pass"), and **what NOT to touch**.

- Point at exemplars: "follow the pattern in `src/modules/billing`" transfers your conventions in one line.
- State the *problem*, not just your guessed solution — the AI may know a better path, and stating the goal lets it correct your guess. ("Users see stale prices after checkout" beats "add a cache-clearing call in handler X".)
- Name your quality bar explicitly when it matters: "production quality: input validation, error handling, tests" vs "quick throwaway script — no ceremony".
- For bigger tasks: **plan first, code second.** "Propose an approach and list the files you'd change — don't write code yet." Review the plan (cheap to fix), then approve implementation (expensive to fix).

## The verification loop (non-negotiable)

For each AI-produced change:
1. **Read the diff** — at minimum skim every changed file for: unrequested changes, deleted code that shouldn't be, hardcoded values, new dependencies you didn't approve, silently swallowed errors.
2. **Run it** — the feature itself, not just the compiler. Happy path + one edge + one error case.
3. **Run the tests** — and read new tests skeptically: AI-written tests often assert what the code *does*, not what it *should* do (they'd pass on the bug). Check test inputs/expectations against the spec, not the implementation.
4. Ask the AI to self-review when suspicious: "review this diff for bugs, edge cases, and security issues before we continue" catches a surprising amount.
- Automate the floor: typecheck + lint + tests in a pre-commit/CI gate (see `ci-cd`) so "it doesn't even build" never reaches you.

## Failure modes & countermeasures

| AI failure mode | Countermeasure |
|---|---|
| **Confidently wrong** — plausible code, wrong behavior | Verify by running; never by reading alone |
| **Hallucinated APIs** — methods/packages that don't exist | Typecheck immediately; ask "does this API exist in version X?"; give it docs |
| **Scope creep** — "improved" things you didn't ask about | "Change ONLY X; touch nothing else." Review diffs for stray edits |
| **Reward hacking** — makes the test pass by weakening the test / special-casing the input | Read test diffs like a hawk; state "do not modify tests" when fixing code |
| **Context rot** — long session, forgets early decisions, contradicts itself | Fresh session per task; durable decisions go in CLAUDE.md/spec files, not chat history |
| **Loop of doom** — same fix attempt failing 3+ times | Stop. Reset to last good state, restate the problem fresh with the error output, or investigate yourself — repetition means missing context, and turn 7 of a broken thread wastes everyone's time |
| **Deletes/rewrites working code** to "simplify" | Commit before every AI session (cheap restore points); protect files by saying so |
| **Security naivety** — trusts input, logs secrets, skips authz | Run the `security` skill/checklist against anything touching input, auth, or money |
| **Old-world knowledge** — deprecated APIs, stale versions | Pin versions in the prompt; paste current docs for fast-moving libraries |

## Session & context hygiene

- **One task per session**; start fresh when switching. Long mixed sessions degrade output quality nonlinearly.
- Commit (or checkpoint) before letting an AI make sweeping changes — `git reset` is your undo button for the loop-of-doom.
- Feed errors back **complete**: the full message + stack trace + the command you ran, not "it doesn't work".
- Maintain project memory in files the AI reads every session: CLAUDE.md for conventions ("we use X for Y, never Z"), the spec for the current feature, ADRs for past decisions. Chat history is not memory; files are. When the AI makes the same mistake twice, the fix is a line in CLAUDE.md, not a scolding.

## Calibration: what to delegate

- **Delegate freely**: boilerplate, CRUD, tests for existing behavior, migrations between well-known patterns, one-off scripts, refactors with good test coverage, explaining unfamiliar code.
- **Direct closely**: novel business logic, auth/payments/security-touching code, data migrations, performance-critical paths, public API contracts.
- **Keep for yourself**: the spec, the architecture, dependency choices, the final review, and understanding — never ship code nobody on the team (of one) understands; you'll meet it again at 3am. "Explain this file's logic and its edge cases" is a legitimate AI task that converts generated code into understood code.
