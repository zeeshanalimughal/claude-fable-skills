# Feature Spec: <name>

> Fill this before asking an AI (or anyone) to build a feature. Delete sections that truly don't apply.
> A spec with holes is fine — mark holes with **[TBD]** so they're decided consciously, not accidentally.

## Problem
<!-- Who has what problem? What do they do today instead? Why now? -->
- **User:**
- **Problem:**
- **Current workaround:**

## Goal & success signal
<!-- One sentence of outcome. How will we know it worked? -->
- **Goal:**
- **Success looks like:**

## Solution sketch
<!-- The user-visible behavior, in plain language. Screens/endpoints touched. -->

## Scope
**In scope (must):**
- [ ]

**Should (cut-first under pressure):**
- [ ]

**Explicitly OUT of scope:**
-

## Behavior details
<!-- The decisions the code will otherwise make by accident: -->
- **Empty state (no data yet):**
- **Error state (operation fails):**
- **Loading / slow state:**
- **Large data (1 item vs 10,000):**
- **Permissions (who can see/do this; what do others see):**
- **Concurrent edits / double-submit:**
- **Undo / deletion behavior:**

## Data
<!-- New/changed tables, fields, API endpoints. Contracts before code. -->
- **Schema changes:**
- **API changes (method, path, request/response example):**
- **Migration / backfill needed?**

## Constraints
- **Stack / patterns to follow:** <!-- e.g. "like the existing orders module" -->
- **Do NOT touch:**
- **Performance target:** <!-- e.g. p95 < 300ms; list loads under 1s with 10k rows -->
- **Security notes:** <!-- input validation, authz rule, PII involved? -->

## Done means
- [ ] Acceptance criteria 1 (testable, includes the edge cases above)
- [ ] Tests pass (which kinds?)
- [ ] Docs/changelog updated (if user-facing)

## Open questions [TBD]
-
