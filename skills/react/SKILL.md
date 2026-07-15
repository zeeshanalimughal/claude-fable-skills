---
name: react
description: React patterns — component design, hooks, state management, effects discipline, and rendering performance. Use when writing or reviewing React/Next.js components, managing state, or debugging re-renders and effects.
---

# React

React is simple if you respect its one idea: **UI = f(state)**. Most React bugs come from fighting that — syncing state manually with effects instead of deriving it.

## State — the discipline that prevents 80% of bugs

1. **Derive, don't store.** If it can be computed from existing state/props, compute it in render:
   ```tsx
   // BAD: redundant state + effect to sync it (this is the #1 React antipattern)
   const [fullName, setFullName] = useState("");
   useEffect(() => { setFullName(first + " " + last); }, [first, last]);
   // GOOD
   const fullName = `${first} ${last}`;   // useMemo only if measurably expensive
   ```
2. **Colocate**: state lives in the lowest component that needs it. Lifting everything to the top causes app-wide re-renders and prop-drilling; global stores are for genuinely global things (session, theme, cart).
3. **Single source of truth per fact**: don't mirror props into state (`useState(props.value)` receives the *initial* value once and never updates — a classic bug). Either fully controlled (parent owns it) or fully uncontrolled (child owns it).
4. Model exclusive states as one union, not parallel booleans: `status: "idle" | "loading" | "success" | "error"` — not `isLoading` + `isError` (which permits both true).
5. Updates are async and batched: next-state-from-previous uses the function form `setCount(c => c + 1)`; never read state right after setting it.
6. **Server data is not client state.** Fetch/cache/refetch belongs to a query library (TanStack Query / SWR / RSC loaders) — hand-rolled `useEffect` fetching with loading flags reinvents (badly): caching, deduping, races, retries, staleness. If you must hand-roll, handle the race: ignore stale responses (an `ignore` flag in the effect cleanup).

## Effects — use almost never

`useEffect` is for **synchronizing with external systems** (DOM APIs, subscriptions, analytics, non-React widgets). It is not for:
- Transforming data for render → compute during render.
- Reacting to state changes with more state changes → derive, or set both in the event handler.
- Handling user events → event handlers.

Rules when you genuinely need one:
- Every effect returns a cleanup if it subscribes/creates anything (listener, interval, observer, socket).
- Dependencies are honest (lint rule on, never suppressed) — if the dep array fights you, the design is wrong: move the logic into the handler, or wrap unstable functions.
- Effects run twice in dev StrictMode *by design* — if that breaks your effect, the effect has a cleanup bug, not React.

## Component design

- **Components are functions: small, named by what they render, extracted when they need a comment.** Extract by *responsibility*, not by size alone.
- Props: destructure at the top; accept the narrowest data (`user={user}` not the whole store); `children` for composition over configuration-props explosion. When a component takes 10+ props, it wants to be composed: `<Card><Card.Header/>...</Card>`.
- **Keys**: stable IDs, never array index when the list can reorder/insert/delete (index keys make React reuse the wrong DOM/state — the "my input jumped rows" bug). Key changes also *reset* a component — useful deliberately: `<Form key={userId}>` remounts per user.
- Conditional rendering traps: `{items.length && <List/>}` renders a literal `0`. Use `{items.length > 0 && ...}` or ternaries.
- Controlled inputs need `value` + `onChange` together; a `value` without `onChange` is frozen.
- Lists/loading/error/empty: render all four states (see `ux-design`). Suspense + error boundaries where the framework supports them; at minimum, one error boundary above every route.

## Hooks rules & custom hooks

- Hooks at top level only — never inside conditions/loops/callbacks (order must be stable).
- Custom hooks for **reused stateful logic** (`useDebounce`, `useLocalStorage`, `useMediaQuery`) — name says what it returns; hooks that just group unrelated state are false abstraction.
- `useRef` for values that persist without triggering render (timers, previous values, DOM nodes). Mutating a ref never re-renders — that's the point.

## Performance — profile first

Re-renders are usually *fine* — React diffs cheaply. Optimize when the Profiler shows actual jank:
1. First fix: **colocate state** (move it down) or **lift content up** (`children` don't re-render when the wrapper's state changes — the composition trick that beats memo).
2. Then: `memo` on expensive pure subtrees — but it's void if props include fresh object/array/function literals each render; pair with `useMemo`/`useCallback` on those props.
3. `useMemo` for expensive *computations*; not for every object (measure!).
4. Long lists (>~500 rows): virtualize (`@tanstack/react-virtual`).
5. Heavy rarely-used components: `lazy()` + route/interaction-based code splitting.
6. Input-driven expensive work: `useDeferredValue` / debounce.

## Next.js / RSC notes (if applicable)

- Server Components by default; `"use client"` only at interactive leaves — push it as far down the tree as possible.
- Data fetching on the server (async components / loaders); mutations via server actions or route handlers; client gets hydrated results, not fetch-waterfalls.
- Never expose secrets via `NEXT_PUBLIC_` unless truly public.

## Smells checklist

- `useEffect` + `setState` synchronizing two pieces of state → derive.
- `eslint-disable react-hooks/exhaustive-deps` → design bug, not lint noise.
- `JSON.parse(JSON.stringify(...))`, index keys, prop-drilling 5 levels (→ composition or context), a 900-line component, `useState` for a form with 15 fields (→ form library or reducer), fetching in effects without cleanup.
