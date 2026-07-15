# PR template

> Write the description **after** re-reading your own diff top-to-bottom (the 30-second habit
> with the highest bug-catch rate). A reviewer with only this description and the diff should
> need zero questions.

```markdown
## What
<!-- 1–3 sentences: the change, in user/system-visible terms. -->

## Why
<!-- The problem or ticket this solves. Link the issue. If a bugfix: the root cause in one sentence. -->

Closes #NNN

## How
<!-- Only the non-obvious: the approach, the alternative you rejected and why,
     anything a reviewer would otherwise have to reverse-engineer. Skip if trivial. -->

## Testing
<!-- Be concrete — "tested manually" is not information. -->
- [ ] Unit/integration tests added/updated: <which behaviors>
- [ ] Manually verified: <exact steps + what you observed>
- [ ] Edge cases checked: <empty / error / permission / concurrent — which apply>

## Risk & rollout
<!-- Delete section if trivially low-risk. -->
- **Risk:** <what could break, blast radius>
- **Migration:** <backwards-compatible with running code? reversible?>
- **Rollback plan:** <revert PR / disable flag `X` / restore ...>
- **Flag:** <feature flag name, default state>

## Screenshots / recordings
<!-- UI changes: before & after. Delete otherwise. -->

## Notes for reviewer
<!-- Where to start reading; known ugliness and why it's deferred; specific feedback wanted. -->
```
