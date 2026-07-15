---
name: ux-design
description: User experience design — flows, usability heuristics, forms, feedback, and interaction states. Use when designing any user-facing flow, screen, form, or interaction, before and while building UI.
---

# UX Design

UX is not how it looks; it's whether the user accomplishes their goal without thinking about the interface. The best interface is the one users don't notice.

## The laws that do the work

- **Don't make me think** (Krug): every moment a user pauses to figure out what to do is a defect. Obvious beats clever, always.
- **Recognition over recall**: show options; don't make users remember codes, syntax, or where things were.
- **Match the user's mental model**, not the database schema. Users think "cancel my order", not "set order.status = CANCELLED" — name and group things in their language.
- **Hick's law**: more choices = slower decisions. Fewer, clearer options; progressive disclosure for the advanced 10% (visible basics, expandable "advanced").
- **Fitts's law**: frequent actions get big, close targets. Minimum touch target 44×44px. Destructive actions get distance and friction.
- **Jakob's law**: users spend most of their time on *other* apps. Standard patterns (cart top-right, logo→home, settings under avatar) are free usability; novelty in navigation is a tax you charge users.
- **Consistency is a feature**: same action = same word, same place, same behavior everywhere in the app. An inconsistent interface must be re-learned per screen.

## Every interaction needs the feedback loop

Within 100ms, every action visibly responds. Design **all five states** for every view — the happy path is one of five:

1. **Empty** — first use, zero data. Never a blank void: explain what goes here + the one action that fills it. (Most-seen state for new users; least-designed state in most apps.)
2. **Loading** — skeleton screens > spinners > nothing. For operations >1s, show progress; >3s, entertain or allow leaving (do it async, notify when done).
3. **Content** — the happy path. Also design its extremes: 1 item, and 10,000 items.
4. **Error** — in human language: what happened + what to do next ("Couldn't save — you're offline. We'll retry automatically."). Never raw error codes, never a dead end.
5. **Success** — confirm completion visibly (toast, checkmark, updated state). Users repeat actions they aren't sure worked — that's how double-charges happen.

## Forms — where UX goes to die

- Every field you remove increases completion. Fight for every removal; ask for information *when it's needed*, not upfront (signup = email + password; the profile can wait).
- Labels **above** fields (not placeholder-as-label — it vanishes on focus and fails accessibility).
- Validate inline on blur, not only on submit; reward with checkmarks, don't just punish with red. Error messages say *how to fix*: not "invalid input" but "phone number needs 10 digits".
- On submit failure: keep everything the user typed (destroying typed input is the cardinal sin), scroll to the first error, list all errors at once.
- Correct input types on mobile (`email`, `tel`, `number` keyboards); autocomplete attributes on; paste always allowed (especially passwords!).
- Multi-step for genuinely long forms, with progress shown and back-navigation that preserves data.
- Defaults do the work: pre-select the common choice, remember previous answers, infer what's inferable (country from locale).

## Destructive & irreversible actions

- **Undo beats confirmation.** Confirmation dialogs get muscle-memoried into uselessness; "Deleted. [Undo]" (10-second window) is both safer and faster.
- Reserve real confirmation for truly irreversible bulk acts, and make it engage the brain: "Type the project name to delete it".
- Never put the destructive button where the safe button usually lives. Never make it the default/Enter action.

## Flows

- Map the flow before the screens: entry point → steps → success state, and every exit/error branch. Count the steps; then cut steps.
- One primary action per screen. If everything is a big blue button, nothing is.
- Momentum: after each step, the next step is obvious (the "what now?" moment after saving is a flow bug).
- Dead ends are banned: every error, empty result, and 404 offers a way forward (retry, go back, search, contact).
- Respect the back button (web): it must always work, never lose data, never trap.

## Accessibility — baseline, not bonus

- Everything doable by mouse is doable by keyboard (tab order follows visual order; focus is always visible; no keyboard traps).
- Real `<button>`, `<a>`, `<label>` elements — a `div onclick` is invisible to keyboards and screen readers.
- Color contrast ≥4.5:1 for text; color is never the *only* signal (error = red + icon + text).
- Alt text for meaningful images; labels for every input; announce dynamic changes (aria-live) for async results.
- Respect `prefers-reduced-motion`.

## Microcopy

- Buttons say what they do: "Save changes", "Send invoice" — never "OK"/"Submit"/"Yes".
- Talk like a helpful human, not a system: "We couldn't find that page" > "Error 404: resource not found".
- Sentence case, active voice, ruthless brevity. Every word must earn its screen space.

## Process reality

- Sketch the flow (paper/text is fine) before building; walking through a sketch costs minutes, rebuilding costs days.
- Watch one real person try to use it without your narration. Where they hesitate is your bug list, and it will humble you every single time.
