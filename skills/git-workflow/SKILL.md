---
name: git-workflow
description: Git mastery — commits, branching, history hygiene, undoing mistakes, and collaboration workflows. Use for any git operation, commit message, merge conflict, rebase, or "I broke something in git" recovery.
---

# Git Workflow

Git is a time machine and a communication medium. Good history answers "why is the code like this?" years later; bad history is an append-only junk drawer.

## Commits

- **One logical change per commit.** "Fix login bug" and "reformat user module" are two commits — mixed commits can't be reverted, cherry-picked, or understood independently.
- Message format:
  ```
  <type>: <imperative summary ≤72 chars>

  <why this change, what it affects, anything non-obvious.
   The diff shows WHAT changed; the message exists for WHY.>
  ```
  Conventional prefixes (`feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`) are a cheap, greppable convention — use them consistently. Imperative mood: "add rate limiting", not "added"/"adds".
- The body earns its keep on non-obvious changes: the bug's root cause, the alternative you rejected, the ticket link. Six months from now, `git blame` → this message is the only documentation that's definitely still attached to the code.
- Commit early and often locally (checkpoints are free); shape history before sharing (squash the "wip", "fix typo", "actually fix" chain into the real story).
- Never commit: secrets (see `security` — a pushed secret is a burned secret), generated artifacts, `node_modules`, `.env`, editor droppings. Maintain `.gitignore` from day one.

## Branching (the workflow that fits most teams)

- Trunk-based-ish: short-lived feature branches (`feat/checkout-retry`) off `main`, merged via PR within days, not weeks. `main` is always deployable — protected, CI-gated.
- **Small PRs win**: <~400 lines reviews well; 2,000 lines gets rubber-stamped. Split by: refactor-then-feature, backend-then-frontend, flag-off-then-enable.
- Long-lived branches rot: rebase (or merge main in) frequently; a week-old branch is a merge-conflict farm.
- Incomplete features on main: hide behind a feature flag rather than living on a 3-week branch.

## Rebase vs merge (settle it)

- **Rebase your own unshared branch** to stay current and to clean history (`git rebase main`, `git rebase -i` to squash/reword before PR).
- **Never rebase shared/public history** (anything others may have pulled) — it rewrites commits others built on.
- Merging the PR: squash-merge for a tidy one-commit-per-PR main (default recommendation), merge-commit if the branch's internal history is genuinely valuable.
- `git pull --rebase` (set `pull.rebase = true`) avoids the pointless "Merge branch 'main' into main" noise commits.

## Undo — the disaster table

| Situation | Fix |
|---|---|
| Wrong commit message (not pushed) | `git commit --amend` |
| Forgot a file in last commit (not pushed) | stage it → `git commit --amend --no-edit` |
| Undo last commit, keep changes staged | `git reset --soft HEAD~1` |
| Undo last commit entirely (not pushed) | `git reset --hard HEAD~1` ⚠️ destroys work |
| Undo a **pushed** commit | `git revert <sha>` — new inverse commit, history intact. Never reset/force-push shared branches |
| Discard uncommitted file changes | `git restore <file>` (⚠️ unrecoverable) |
| Unstage without losing changes | `git restore --staged <file>` |
| Committed to wrong branch | `git branch correct-branch` → `git reset --hard origin/main` (on the wrong one) |
| Need one commit from elsewhere | `git cherry-pick <sha>` |
| Merge/rebase going badly | `git merge --abort` / `git rebase --abort` — full do-over |
| "I've lost commits" | **`git reflog`** — every HEAD position for ~90 days. `git reset --hard HEAD@{n}` or `git branch rescue <sha>`. Committed work is almost never truly lost |
| Which commit broke it | `git bisect start; git bisect bad; git bisect good <sha>` — binary search, optionally automated with `git bisect run <test-cmd>` |

- `git stash` for quick context switches (`stash push -m "why"`, `stash pop`) — but stashes rot; prefer a WIP commit on a branch for anything overnight.
- Force-push only your own branches, only as `--force-with-lease` (refuses if someone else pushed meanwhile).

## Merge conflicts without fear

1. Conflicts mean two truths touched the same lines — the job is choosing/combining *intent*, not making markers disappear.
2. Read both sides with their commits' context (`git log --merge`, blame). When unsure whose change wins, ask the other author — guessing silently reverts someone's fix.
3. After resolving: build + run tests **before** concluding the merge. Compiling is not resolved; passing is.
4. Repeated conflicts in one file = a hotspot begging for restructuring (split the file) or coordination.

## Daily quality-of-life

```bash
git log --oneline --graph -20        # where am I
git diff --staged                    # review before committing (always)
git blame -w -C <file>               # who/why, ignoring whitespace & moves
git log -S "functionName" --oneline  # when did this string appear/vanish (pickaxe)
git worktree add ../hotfix main      # second working copy — no stash dance for urgent fixes
```
- Review your own diff before every commit (`git diff --staged`) — catches debug prints, stray files, accidental deletions. The 30-second habit with the highest bug-catch rate in this file.
