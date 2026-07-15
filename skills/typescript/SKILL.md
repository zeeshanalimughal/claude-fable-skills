---
name: typescript
description: TypeScript best practices — strict config, type design, narrowing, generics, and common pitfalls. Use when writing or reviewing TypeScript/TSX code, designing types, or fixing type errors.
---

# TypeScript

TypeScript's value is making invalid states unrepresentable and refactors mechanical. Used loosely (`any` everywhere), it's just slow JavaScript.

## Non-negotiable config

```jsonc
{
  "compilerOptions": {
    "strict": true,                        // the whole point
    "noUncheckedIndexedAccess": true,      // arr[i] is T | undefined — because it is
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "verbatimModuleSyntax": true,          // explicit `import type`
    "skipLibCheck": true
  }
}
```

`strict: false` codebases accumulate type lies until the checker is decoration. If inheriting one, ratchet: enable flags one at a time, fix, commit.

## Type design

- **Model states as discriminated unions, not flag soup**:
  ```ts
  // BAD — permits { loading: true, data: X, error: Y } nonsense
  type State = { loading: boolean; data?: User; error?: Error };
  // GOOD — invalid states unrepresentable
  type State =
    | { status: "idle" }
    | { status: "loading" }
    | { status: "success"; data: User }
    | { status: "error"; error: Error };
  ```
  Switch on `status` and TS narrows each branch. Add exhaustiveness insurance:
  ```ts
  default: { const _exhaustive: never = state; throw new Error(`unhandled: ${_exhaustive}`); }
  ```
- `interface` for object shapes you might extend/merge, `type` for unions, intersections, and everything else — but consistency beats the distinction.
- **Derive, don't duplicate**: `keyof typeof config`, `ReturnType<typeof fn>`, `z.infer<typeof schema>`, `Pick`/`Omit`/`Partial` off a source-of-truth type. Two hand-maintained copies of a shape will drift.
- String unions over enums: `type Role = "admin" | "editor" | "viewer"` — zero runtime cost, better inference. If you need runtime values: `const ROLES = ["admin", "editor"] as const; type Role = typeof ROLES[number];`
- Branded types when primitives get confused: `type UserId = string & { __brand: "UserId" }` — stops passing an `orderId` where a `userId` goes. Worth it for IDs and money.
- Accept wide, return narrow: parameters typed as the minimal interface you need (`Iterable<T>`, `Pick<User, "id">`); return types precise.

## `any` discipline

- `any` disables checking *and infects everything it touches*. Budget: zero in new code.
- `unknown` is the legal alternative for "I don't know yet" — it forces narrowing before use. External data (API responses, JSON.parse, catch variables) is `unknown` until validated.
- **Validate at boundaries with a schema library (zod et al.)** — `as User` on a fetch response is a lie that type-checks:
  ```ts
  const User = z.object({ id: z.string(), email: z.string().email() });
  const user = User.parse(await res.json());   // runtime-checked, type inferred
  ```
- `as` casts: each one is a place you overruled the checker. Legitimate: narrowing after a check TS can't follow, test fixtures. Illegitimate: silencing errors you don't understand. `as unknown as X` = stop, rethink.
- `catch (e)`: it's `unknown`. Narrow: `e instanceof Error ? e.message : String(e)`.

## Narrowing & control flow

- TS narrows via `typeof`, `instanceof`, `in`, equality, truthiness, and discriminant checks — structure code so narrowing flows naturally (guard clauses narrow for the rest of the function).
- Custom type guards for reusable checks: `function isOk<T>(r: Result<T>): r is Ok<T> { return r.ok; }`
- Truthiness traps: `if (count)` skips `0`; `if (name)` skips `""`. Use `!= null` (catches both null and undefined) when zero/empty are valid.
- `??` (nullish) over `||` for defaults — `0 || 10` is `10` (bug), `0 ?? 10` is `0`.
- Optional chaining returns `undefined` deep: `a?.b?.c` — fine for reads; don't chain past places that *shouldn't* be null (that hides bugs — assert instead).

## Generics — just enough

- Write the concrete version first; generalize when the second real use appears.
- A type parameter must appear in **at least two positions** (two params, or param + return) to be useful, and should constrain what it needs: `function prop<T, K extends keyof T>(obj: T, key: K): T[K]`.
- If callers always specify the type argument explicitly, inference failed — reshape the signature.
- Avoid clever conditional/recursive mapped types in app code; they belong in libraries. If a type needs a comment to explain, simplify it.

## Everyday sharp edges

- `noUncheckedIndexedAccess` reality: `array[0]` is `T | undefined` — handle it or use `.at(0)` and handle it anyway.
- Arrays: prefer `readonly T[]` in signatures (accepts both, promises no mutation).
- `structuredClone` for deep copies (not `JSON.parse(JSON.stringify(x))` — loses Dates, undefined, Maps).
- `satisfies` to validate a value against a type *without widening it*:
  ```ts
  const routes = { home: "/", user: "/u/:id" } satisfies Record<string, string>;
  routes.home // still typed as "/" — literal preserved
  ```
- Dates are mutable and timezone-cursed; treat as UTC instants, convert at display (or use a lib like date-fns/Temporal).
- Exhaustive object updates: prefer spread-with-override `{ ...user, name }` and typed helpers over mutation.
- Type errors incomprehensible? Read the *last* line of the error first (the actual mismatch), then hover intermediate expressions to find where inference diverged from intent.
