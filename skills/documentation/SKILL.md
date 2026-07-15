---
name: documentation
description: Writing documentation people actually read — READMEs, API docs, ADRs, comments, changelogs, and technical writing style. Use when writing any docs, README, comments, or explaining a system in writing.
---

# Documentation

Documentation is a product whose users are future developers (including future-you and your AI assistants). Optimize for the reader in a hurry with a problem to solve.

## What to document (and what not)

Document, in priority order:
1. **How to get started** — setup, run, test, in copy-pasteable commands that actually work (test them!). Broken setup docs are the #1 doc failure and the first impression.
2. **Why** — decisions, constraints, rejected alternatives (ADRs), non-obvious invariants. The code shows *what*; only docs preserve *why*.
3. **Contracts** — API shapes, event formats, env vars, config options. Things consumers depend on.
4. **The map** — a short architecture overview: the boxes, the arrows, where things live. One page.
5. **Operations** — how to deploy, roll back, find logs, handle the known failure modes (runbook).

Don't document: what the code plainly says (rot fuel), aspirational process nobody follows, or details that change weekly (link to the source of truth instead — docs that duplicate code/config *will* drift into lies, and a wrong doc is worse than no doc).

## The README (per project)

Minimum viable README, in this order:
```markdown
# Name — one-line what it is and who it's for
## Quickstart      ← the 5 commands from clone to running. Nothing else between the reader and success.
## What it does    ← 3–6 bullets of capability, honest about maturity
## Configuration   ← table of env vars: name, required?, default, meaning
## Development     ← run tests, project layout in 5 lines, where things live
## Deployment      ← how it ships (or link)
```
Full skeleton in `templates/readme-template.md`. Rule: a stranger with the README and 15 minutes should have it running.

## Writing style (technical writing in 8 rules)

1. **Front-load the point.** First sentence = the takeaway; details after. Readers scan — headers, first sentences, and code blocks are all most of them read.
2. One idea per paragraph; 3–5 sentence paragraphs; short sentences (~20 words average).
3. **Concrete over abstract**: "returns within 200ms for payloads under 1MB" beats "is performant". Numbers, examples, commands.
4. Show, then tell: a code example first, prose explanation second. Every example must be runnable as-is (imports included, real values).
5. Active voice, present tense: "the server rejects invalid tokens", not "invalid tokens will be rejected by the server".
6. Name things consistently — one term per concept, the same term the code uses.
7. Write for the reader's task, not your implementation's structure: "How to add an endpoint" beats "The RouterFactory class".
8. Delete throat-clearing: "It should be noted that", "basically", "simply" (if it were simple they wouldn't be reading), "in order to" → "to".

## Comments & docstrings (in-code documentation)

- Comments = **why**, code = what (see `clean-code`). The best comment is a constraint or warning the code can't express: `// Stripe requires idempotency keys < 255 chars`, `// order matters: auth must precede rate-limit for per-user limits`.
- Docstrings on the **public surface** (exported functions, API handlers, library entry points): one-line purpose, params that aren't obvious, error behavior, one example for anything non-trivial.
- Keep them adjacent and terse — a docstring longer than its function is a design smell or an ADR trying to escape.

## ADRs — the highest-ROI doc nobody writes

For every decision that's expensive to reverse (framework, schema shape, provider, protocol): a 1-page record — context, options considered, decision, consequences (template: `templates/adr.md`). Numbered, committed to the repo, immutable (new decision → new ADR that supersedes).

Six months later, "why on earth is it built this way?" has an answer, and the AI assistant reading your repo inherits the reasoning too.

## Changelogs

- Keep one for anything with users (including internal libraries): human-written meaning, not commit-log dumps.
- Group by **Added / Changed / Fixed / Removed / Security**; write entries as user impact ("Fixed: exports over 10k rows no longer time out"), not implementation ("refactored ExportService").
- Breaking changes: top of the entry, bold, with migration steps.

## Docs for AI assistants (CLAUDE.md / AGENTS.md)

Your repo's AI-facing doc is real documentation with a special audience (see `templates/claude-project-config.md`): commands, conventions, gotchas, don't-touch zones. Keep it under ~150 lines, factual, and current — it's loaded every session, so every line taxes every task. Update it when the AI makes the same mistake twice; that's the doc telling you it has a gap.

## Maintenance reality

- Docs near the code they describe (same repo, same PR) get updated; wikis rot. Make "update the docs" part of the definition of done for behavior changes.
- Date or version anything that can go stale ("as of v2.3"); delete dead docs aggressively — a smaller set of true docs beats a large set of maybes.
- The doc test: when someone asks a question the docs should answer, the fix is a doc edit, not just a chat reply.
