---
name: css-ui
description: CSS implementation — modern layout (flexbox/grid), responsive design, custom properties, and common CSS bugs. Use when writing CSS/Tailwind, fixing layout issues, centering things, or making designs responsive.
---

# CSS & Layout Implementation

Modern CSS is good now. Most CSS pain comes from using 2012 techniques, fighting the cascade instead of using it, and not knowing which layout tool fits which job.

## Layout decision table

| Need | Tool |
|---|---|
| Row/column of items, sized by content, wrapping | **Flexbox** |
| Two-dimensional layout, explicit tracks, overlap | **Grid** |
| Page-level app shell (header/sidebar/main/footer) | **Grid** with `grid-template-areas` |
| Uniform card grid | `grid-template-columns: repeat(auto-fill, minmax(250px, 1fr))` — responsive with zero media queries |
| Center anything | Flex/grid `place-items: center` on the parent |
| Sticky header/sidebar | `position: sticky; top: 0` (fails silently if an ancestor has `overflow: hidden`!) |
| Overlays/dropdowns/modals | `position: absolute`/`fixed` — or better, the Popover API / `<dialog>` |

Key flexbox facts that end confusion:
- `justify-content` = main axis, `align-items` = cross axis (axes flip with `flex-direction`).
- Flex children have `min-width: auto` — they **refuse to shrink below content size**, causing overflow. Fix: `min-width: 0` on the child (the #1 flexbox bug).
- `gap` works in flex and grid — never use margins between siblings again.
- `flex: 1` = grow/shrink from zero basis (equal columns); `flex: none` = rigid.

Key grid facts:
- `fr` distributes *remaining* space; `minmax(0, 1fr)` when children overflow their track (same min-content issue as flex).
- Name areas for app shells — readable and rearrangeable per breakpoint:
  ```css
  grid-template-areas: "sidebar header" "sidebar main";
  ```

## Sizing & spacing

- `box-sizing: border-box` globally (every reset does this; verify yours does).
- Avoid fixed heights — content defines height; fixed heights cause overflow the moment text wraps or fonts load differently. Use `min-height` when you must.
- Constrain line length and page width: `max-width: 72rem; margin-inline: auto; padding-inline: 1rem` for shells; `max-width: 65ch` for prose.
- Spacing scale via custom properties (`--space-1..8`); margins push *between* sections, padding breathes *inside* boxes; prefer `gap` over sibling margins.
- Units: `rem` for font sizes/spacing (respects user settings), `px` for borders/fine detail, `%`/`fr`/`ch` for fluid, viewport units sparingly (`dvh` not `vh` on mobile — `100vh` overflows behind mobile browser chrome).

## Responsive

- **Mobile-first**: base styles = small screen; `@media (min-width: ...)` adds complexity as space grows. The reverse (desktop-first with max-width overrides) doubles your override count.
- Breakpoints at ~640 / 768 / 1024 / 1280px — but let content decide: add a breakpoint where the layout *breaks*, not where a device list says.
- Prefer intrinsically responsive patterns needing no media queries: `auto-fill/minmax` grids, `flex-wrap`, `clamp()` for fluid type: `font-size: clamp(1rem, 0.8rem + 1vw, 1.25rem)`.
- Container queries (`@container`) when a component must adapt to its *container*, not the viewport (sidebar vs main placement).
- Test at 320px width, and with 200% browser zoom — both are real users.
- Touch targets ≥44px; hover-only affordances need a touch alternative.

## Architecture (keeping CSS sane)

- **Custom properties as the token layer**: colors, spacing, radii, shadows defined once on `:root`, themed by overriding on `[data-theme="dark"]`. Components consume tokens, never raw hex.
- Keep specificity flat: single class selectors; avoid IDs and deep descendant chains (`.card .header .title a`). When you're writing `!important`, you've lost a specificity war — refactor the selector. (`:where()` wraps reduce specificity to zero for defaults.)
- Co-locate styles with components (CSS Modules / scoped styles / Tailwind). Global CSS for tokens, reset, and typography only.
- Tailwind notes (if using): it's the token system + colocation solved — but extract a component when the same 15-class string appears 3+ times; don't build string-concatenated dynamic class names (`bg-${color}-500` gets purged — use complete class names in a map).
- Never style via layout-coincidence (`.sidebar > div:nth-child(2)`) — semantic classes survive refactors.

## The recurring bugs, solved

- **Unexplained horizontal scrollbar**: something exceeds viewport width — usually a fixed-width element, an unwrapped long word (`overflow-wrap: break-word`), or 100vw + scrollbar. Find it: `outline: 1px solid red` on `*`, or devtools → inspect what sticks out.
- **`overflow: hidden` side effects**: kills `position: sticky` descendants and clips dropdowns/shadows. Check ancestors when those break.
- **Z-index not working**: z-index only competes within the same *stacking context* (created by transforms, opacity <1, filters, position+z-index...). Fix the context hierarchy; a `z-index: 99999` arms race means the contexts are wrong.
- **Margin collapse**: adjacent/parent-child vertical margins merge unexpectedly — flex/grid children don't collapse (another reason to use `gap`).
- **Image layout shift**: always set `width`/`height` attributes or `aspect-ratio`; `object-fit: cover` for filling containers.
- **Text overflow**: single line: `text-overflow: ellipsis; white-space: nowrap; overflow: hidden`. Multi-line: `-webkit-line-clamp`. Long URLs/ids: `overflow-wrap: anywhere`.
- Transitions: animate only `transform` and `opacity` (compositor-cheap); animating width/height/top causes layout thrash. `transition: all` catches properties you didn't intend — name them.

## Accessibility hooks in CSS

- `:focus-visible` ring on every interactive element (never `outline: none` without replacement).
- `@media (prefers-reduced-motion: reduce)` — disable nonessential animation.
- `@media (prefers-color-scheme: dark)` as default signal + a manual toggle override.
- Hide accessibly: visually-hidden class (clip pattern) for screen-reader-only text; `display: none` removes from a11y tree too (sometimes wanted, sometimes a bug).
