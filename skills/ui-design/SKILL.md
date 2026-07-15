---
name: ui-design
description: Visual design craft — typography, spacing, color, hierarchy, and polish that makes interfaces look professionally designed rather than default/AI-generated. Use when styling any interface, choosing colors/fonts, or when something "looks off" or needs to look premium.
---

# UI Design (Visual Craft)

Most "bad-looking" UI is not a talent problem — it's inconsistent spacing, too many competing emphases, and low-contrast hierarchy. Fix those three and anything looks designed.

## Hierarchy — the one skill that is 80% of design

Every screen has one most-important thing. Make importance visible through **size, weight, and contrast** — and de-emphasize everything else. Design is deciding what to whisper as much as what to shout.

- Practical recipe per screen: one large/heavy element (the headline or key number), one medium tier (section titles, primary content), everything else small and muted. If two things compete for attention, demote one.
- De-emphasis toolbox (use more than you think): smaller size, lighter weight, muted color (`gray-500`), lower contrast — secondary info should be *findable*, not *prominent*.
- Labels are secondary to values: `MRR` small and muted, `$12,480` large and dark — not the reverse.
- One **primary button per view** (filled, brand color). Everything else: secondary (outline/soft) or tertiary (text-only). A screen of five filled blue buttons has zero primary actions.

## Spacing — where amateur UI dies

- **Use a scale, only the scale**: 4/8/12/16/24/32/48/64px. Arbitrary values (13px here, 22px there) are what makes UI feel subtly broken.
- **Whitespace is the premium ingredient.** Cramped = cheap. When something looks off, the first fix is: add more space than feels necessary (especially padding inside cards/buttons and margins between sections).
- **Proximity = relationship**: space *within* a group must be smaller than space *between* groups. A label sits close to its own field, far from the previous field. Most "confusing" layouts are proximity bugs.
- Consistent interior padding: a card is 16 or 24px padding on all sides — never 16 top, 9 left.
- Align to a grid. Every edge lines up with something else. Misalignment of 2px reads as sloppiness even when nobody can say why.

## Typography

- **One typeface family** (Inter, system-ui, Geist, and similar carry entire products). Two max (one for headings/display). Never three.
- A type scale, not ad-hoc sizes: e.g. 12 / 14 / 16 / 18 / 24 / 30 / 36 / 48. Body = 16px minimum.
- Hierarchy via **weight and color more than size**: 600/semibold headings, 400 body, muted small captions. Bold gray-900 vs regular gray-500 does more than 4px of size difference.
- Line height: ~1.5 for body text, ~1.1–1.2 for large headings (default line-height on big text looks gapped).
- Line length: 45–75 characters (`max-width: 65ch` on prose). Full-width paragraphs on desktop are unreadable.
- Don't center-align multi-line body text; center only short headings/hero lines. Numbers in tables: right-aligned, `font-variant-numeric: tabular-nums`.

## Color

- Formula that always works: **neutrals do 90% of the work** (a gray scale: 50/100/200/500/700/900 for backgrounds/borders/text tiers) + **one brand/primary color** (buttons, links, active states) + **semantic colors** (green success, red danger, amber warning) used *only* for meaning.
- Never pure black on pure white for large areas — `gray-900` text on `white`/`gray-50` background. Dark mode: never pure black; use `gray-900`-ish surfaces, *desaturated* brand colors (saturated colors vibrate on dark), and reduce shadows in favor of surface-lightness layering.
- Pick shades from a made palette (Tailwind's palette is excellent even without Tailwind) rather than inventing hex values.
- Contrast: 4.5:1 minimum for text — light gray on white fails constantly; check it.
- Depth: subtle borders (`gray-200`) OR subtle shadows, sparingly. Modern default: `border: 1px solid gray-200; border-radius: 8-12px;` and a barely-there shadow on hover/elevation.

## Details that read as "professionally designed"

- Consistent border-radius everywhere (pick 6, 8, or 12px; stick to it. Fully-round pills for tags/avatars).
- Icons: one set, one stroke weight (Lucide/Heroicons), sized to text (16–20px inline), always with a label unless universally understood (search, close).
- Interactive states for *everything*: hover (slight bg/elevation change), focus-visible (ring), active (pressed), disabled (reduced opacity + no pointer). Transitions 150–200ms ease — on colors/transform/opacity only; never `transition: all`, never >300ms for UI feedback.
- Empty states, avatars-fallbacks, image aspect-ratio placeholders — designed, not accidental.
- Realistic content while designing: real-length names, long emails, 0 items, 10,000 items. Lorem ipsum hides every layout bug you'll ship.

## De-generifying (avoiding the template/AI look)

The "AI-generated" tell is: centered hero + three feature cards + gradient text + purple-on-white + emoji icons. To look intentional:
- Commit to a specific mood (e.g. dense-data-professional, warm-editorial, brutalist-mono, soft-consumer) and let it drive type + spacing + color together.
- Asymmetry and one bold decision (oversized type, strong grid line, unusual accent hue) beat timid defaults.
- Restraint elsewhere: one bold move + everything else quiet — not five bold moves.

## Practical workflow

1. Structure first in grayscale (hierarchy, spacing, alignment) — if it works in grayscale, color will only improve it.
2. Steal proportions from products you admire (spacing, sizes, layout rhythm) — taste is legally transferable.
3. Squint test: blur your eyes; the primary action and hierarchy should still be obvious.
4. Tokens over one-offs: define spacing/color/type as variables (CSS custom properties, Tailwind config) so consistency is automatic.
