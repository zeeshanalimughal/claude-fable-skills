---
name: clean-code
description: Rules for writing readable, maintainable code — naming, function design, comments, and code smells. Use when writing or editing any code, or when asked to "clean up", "improve", or "make code readable".
---

# Clean Code

Code is read 10x more often than it is written. Optimize for the reader.

## Naming

- Names should answer: **what is this, and why does it exist?** If you need a comment to explain a name, the name is wrong.
- Length proportional to scope: `i` is fine in a 3-line loop; a module-level variable needs a full descriptive name.
- Booleans read as assertions: `isValid`, `hasAccess`, `shouldRetry` — never `flag`, `check`, `status` (ambiguous).
- Functions are verbs (`fetchUser`, `validateInput`); classes/types are nouns (`UserRepository`, `PaymentResult`).
- Symmetry: `open/close`, `add/remove`, `create/destroy`, `begin/end`. Never mix pairs (`open/release`).
- No abbreviations except universally known ones (`id`, `url`, `db`, `max`). `usrMgrSvc` is banned.
- Same concept = same word everywhere. Don't alternate between `fetch`/`get`/`retrieve` for the same operation in one codebase.
- Include units and qualifiers in names where ambiguity kills: `timeoutMs`, `sizeBytes`, `priceInCents`, `createdAtUtc`.

## Functions

- One function does **one thing at one level of abstraction**. If you describe it with "and", split it.
- Aim for functions that fit on a screen. Extract when a block needs its own comment header — the comment becomes the function name.
- Max 3–4 parameters. More? Pass an options object/struct with named fields.
- No boolean parameters that change behavior: `render(true)` is unreadable. Use two functions (`renderCompact()` / `renderFull()`) or a named option (`render({ compact: true })`).
- **Guard clauses first, happy path last.** Return early on invalid input instead of nesting the whole body in `if` blocks. Target ≤2 levels of nesting.
- Command–query separation: a function either *does something* (returns void/result of the action) or *answers something* (pure, no side effects). Never both hidden together — `getUser()` must not create the user if missing without the name saying so (`getOrCreateUser`).
- Pure functions by default. Push side effects (I/O, mutation, time, randomness) to the edges — this is also what makes code testable.

## Comments

- Comments explain **why**, never **what**. If the code needs a "what" comment, rewrite the code.
- Good comments: non-obvious constraints ("must run before X because Y"), workaround references ("see issue #123"), warnings ("O(n²) — fine for n<100, revisit if list grows"), legal/spec citations.
- Delete commented-out code. Git remembers.
- TODO comments must carry an owner or ticket, otherwise they're permanent lies.
- Keep docstrings/JSDoc on public API surfaces; skip them on private helpers whose name says everything.

## Structure & smells — recognize and fix

| Smell | Fix |
|---|---|
| Duplicated logic (3rd occurrence) | Extract function/module. (Two occurrences may be coincidence — don't abstract prematurely.) |
| Long parameter list | Options object; or the params want to be a class/struct |
| Feature envy (function mostly touches another object's data) | Move the function to that object/module |
| Primitive obsession (`string` for email, money as float) | Introduce small types: `Email`, `Money` (integer cents) |
| Shotgun surgery (one change touches 10 files) | Consolidate the concept into one place |
| Deep nesting | Guard clauses, extract functions, invert conditions |
| Magic numbers/strings | Named constants with units: `const MAX_RETRIES = 3` |
| God class/module | Split by responsibility; each unit has one reason to change |
| Boolean blindness (`(true, false, true)` call sites) | Enums or named options |
| Dead code / unused exports | Delete. Now. |

## Principles with judgment

- **DRY applies to knowledge, not text.** Two functions that look identical but represent different business rules should stay separate — they'll diverge.
- **YAGNI**: don't build for imagined future requirements. Add the abstraction when the second real use case arrives.
- **Principle of least surprise**: match the conventions of the surrounding codebase over your personal preference. Consistency beats local perfection.
- **Make invalid states unrepresentable** where the type system allows: prefer a union `{ status: 'loading' } | { status: 'done', data: T }` over `{ loading: bool, data?: T, error?: E }` (which permits nonsense combinations).
- Immutability by default: `const` everywhere, avoid mutating arguments, return new values. Mutate only in hot paths with a comment saying why.

## When editing existing code

1. Match the file's existing style, naming, and idiom — even if you'd write it differently.
2. Leave the code slightly better than you found it (boy-scout rule), but **don't mix refactoring with behavior changes** in one commit.
3. Don't reformat untouched lines; it destroys diff/blame.
