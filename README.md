# AI Skills Library

A curated library of expert-level engineering skills, written as dense, actionable instructions that any AI coding assistant (Claude Code, Cursor, Windsurf, Copilot, ChatGPT, etc.) can load as context to produce senior-engineer-quality work.

Every skill lives in `skills/<name>/SKILL.md` using the standard Agent Skills format (YAML frontmatter + markdown body), so the whole library is plug-and-play with Claude Code and readable by anything else.

## How to use

### Claude Code (auto-triggering skills)
Copy the skill folders into your personal or project skills directory:

```powershell
# Personal (available in every project)
Copy-Item -Recurse .\skills\* "$env:USERPROFILE\.claude\skills\"

# Per-project (committed with the repo)
Copy-Item -Recurse .\skills\* .\your-project\.claude\skills\
```

Claude Code reads each skill's `description` and automatically loads the skill when a task matches it. You can also invoke one explicitly: `/debugging`, `/api-design`, etc.

### Cursor / Windsurf / other IDE agents
Point a rule at a skill file, or paste the body of the relevant `SKILL.md` into your rules file (`.cursor/rules/`, `.windsurfrules`). The content is plain markdown — no adaptation needed.

### Any chat AI
Paste the relevant `SKILL.md` at the start of your conversation: *"Follow these rules for this task: <paste>"*. The skills are written to work as standalone system-prompt material.

### Vibe-coding workflow (recommended)
1. Before starting a feature, fill in `templates/feature-spec.md` — 5 minutes of spec saves hours of rework.
2. Give your AI the spec + the 2–3 relevant skills (e.g. `api-design` + `testing` + `security`).
3. After it builds, run the relevant checklist from `checklists/` as a final review prompt.

## Library map

### Thinking & design (before any code)
| Skill | What it gives your AI |
|---|---|
| [problem-solving](skills/problem-solving/SKILL.md) | First-principles reasoning, tradeoff analysis, decision-making |
| [product-thinking](skills/product-thinking/SKILL.md) | Turning vague ideas into buildable requirements; scoping; MVPs |
| [planning-estimation](skills/planning-estimation/SKILL.md) | Breaking down work, sequencing by risk, honest estimates |
| [ux-design](skills/ux-design/SKILL.md) | Flows, forms, feedback states, usability laws, accessibility |
| [ui-design](skills/ui-design/SKILL.md) | Visual craft: hierarchy, spacing, typography, color, polish |

### Core engineering discipline
| Skill | What it gives your AI |
|---|---|
| [clean-code](skills/clean-code/SKILL.md) | Naming, function design, code smells, comment rules |
| [debugging](skills/debugging/SKILL.md) | Systematic root-cause methodology instead of guess-and-check |
| [code-review](skills/code-review/SKILL.md) | How to review a diff like a staff engineer |
| [testing](skills/testing/SKILL.md) | Test strategy, patterns, what to test and what not to |
| [refactoring](skills/refactoring/SKILL.md) | Safe, incremental refactoring workflow + smell catalog |
| [legacy-code](skills/legacy-code/SKILL.md) | Reading unfamiliar codebases and changing them without fear |
| [error-handling](skills/error-handling/SKILL.md) | Errors, retries, timeouts, logging that helps at 3am |
| [documentation](skills/documentation/SKILL.md) | READMEs, ADRs, comments, changelogs that people read |

### Building systems
| Skill | What it gives your AI |
|---|---|
| [api-design](skills/api-design/SKILL.md) | REST/JSON API design: resources, errors, pagination, versioning |
| [database-design](skills/database-design/SKILL.md) | Schema design, indexing, migrations, query optimization |
| [architecture](skills/architecture/SKILL.md) | System design, boundaries, when (not) to split services |
| [security](skills/security/SKILL.md) | Practical OWASP: injection, authn/z, secrets, validation |
| [performance](skills/performance/SKILL.md) | Measure-first optimization, caching, N+1, frontend perf |
| [concurrency](skills/concurrency/SKILL.md) | Race conditions, idempotency, queues, locks, async pitfalls |

### Languages & frameworks
| Skill | What it gives your AI |
|---|---|
| [typescript](skills/typescript/SKILL.md) | Type-level best practices, narrowing, generics, strict config |
| [nestjs](skills/nestjs/SKILL.md) | Modules, DI, DTO validation, guards/filters, testing |
| [mongodb](skills/mongodb/SKILL.md) | Mongoose schemas, embed-vs-reference, indexes, aggregation |
| [react](skills/react/SKILL.md) | Component design, hooks, state, rendering performance |
| [css-ui](skills/css-ui/SKILL.md) | Layout, responsive design, and visual polish that doesn't look AI-generated |
| [nodejs-backend](skills/nodejs-backend/SKILL.md) | Node server patterns: structure, async, config, graceful shutdown |
| [sql](skills/sql/SKILL.md) | Writing correct, fast SQL; window functions; common traps |

### Delivery & operations
| Skill | What it gives your AI |
|---|---|
| [git-workflow](skills/git-workflow/SKILL.md) | Commits, branching, rebase, disaster recovery |
| [docker](skills/docker/SKILL.md) | Production Dockerfiles, compose, image hygiene |
| [ci-cd](skills/ci-cd/SKILL.md) | Pipelines that are fast, reliable, and fail loudly |

### Working with AI
| Skill | What it gives your AI (and you) |
|---|---|
| [ai-pair-programming](skills/ai-pair-programming/SKILL.md) | How to direct an AI coder: specs, scoping, verification — the vibe-coding playbook |
| [prompt-engineering](skills/prompt-engineering/SKILL.md) | Writing prompts and system prompts that get reliable results |
| [llm-integration](skills/llm-integration/SKILL.md) | Building LLM features into apps: structured output, RAG, agents, evals |

### Templates (`templates/`)
- `feature-spec.md` — fill this before asking an AI to build a feature
- `claude-project-config.md` — starter CLAUDE.md / AGENTS.md for any repo
- `pull-request.md` — PR description template
- `adr.md` — Architecture Decision Record
- `bug-report.md` — reproducible bug report
- `readme-template.md` — project README skeleton

### Checklists (`checklists/`)
- `pre-deploy.md` — before anything ships
- `security-audit.md` — periodic security pass
- `code-review.md` — quick reviewer pass
- `new-project.md` — day-zero project setup
- `production-readiness.md` — before real users touch it

## Design principles of this library
1. **Dense over long** — every line is a rule, a pattern, or an example. No filler.
2. **Opinionated defaults** — an AI needs one good answer, not a survey of options.
3. **Failure-driven** — rules exist because of specific, common failure modes.
4. **Portable** — plain markdown, no tool lock-in.
