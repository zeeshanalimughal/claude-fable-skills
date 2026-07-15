---
name: ci-cd
description: CI/CD pipelines — fast reliable builds, deployment strategies, feature flags, and rollback. Use when setting up GitHub Actions or any pipeline, designing deploys, or fixing slow/flaky CI.
---

# CI/CD

CI answers "is this change safe?" in minutes; CD makes shipping boring. The enemies are slowness (people stop waiting), flakiness (people stop believing), and big-bang deploys (people stop sleeping).

## CI principles

- **The pipeline is the merge gate.** Green = mergeable, no human judgment required for the mechanical parts. Anything a reviewer manually checks every time (lint, format, types, tests) belongs in CI instead.
- **Under 10 minutes for the PR loop**, ideally under 5. Beyond that, developers context-switch and batch changes — both increase defect rates. Speed levers, in order:
  1. **Cache dependencies** keyed on the lockfile hash (`actions/cache` / `setup-node` cache option).
  2. **Parallelize independent jobs**: lint ∥ typecheck ∥ unit tests ∥ build.
  3. Run only what changed where safe (path filters for monorepos; full suite still runs on main).
  4. Shard slow test suites across runners.
- Fail fast and loud: cheapest checks first (lint/typecheck before e2e); a red main is a stop-the-line event — fix or revert within the hour, and **revert is the default** (re-land later; nobody debugs under a blocked team).
- CI must be **hermetic**: pinned tool versions, lockfile-installed deps (`npm ci` not `npm install`), no reliance on network resources that drift, no shared mutable state between runs. "Works in CI sometimes" = a hidden dependency on ordering, time, or the network.
- Flaky tests: quarantine same-day, fix same-week (see `testing`). Auto-retrying the whole suite to green is institutionalized lying.

## Reference GitHub Actions shape

```yaml
name: ci
on:
  pull_request:
  push: { branches: [main] }
concurrency:                      # newer push cancels the stale run
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run lint && npm run typecheck
      - run: npm test -- --coverage
      - run: npm run build          # a PR that doesn't build must not merge
```

- Least-privilege `permissions:` block; secrets via GitHub Secrets/OIDC (never echoed — they leak via `set -x` and error dumps).
- Pin third-party actions to a SHA for supply-chain safety (`uses: some/action@<sha>`), or at least a major version of trusted ones.
- Build artifacts **once**, promote the same artifact through stages — rebuilding per environment means you test one binary and ship another.

## Deployment strategies (pick by blast-radius tolerance)

| Strategy | How | Use when |
|---|---|---|
| **Rolling** | Replace instances gradually behind LB | Default for most services |
| **Blue-green** | Full parallel env, flip traffic, old env = instant rollback | Easy rollback matters; can afford 2x infra briefly |
| **Canary** | Route 1→10→100% of traffic to new version, watching metrics | High-traffic, high-stakes |
| **Feature flags** | Deploy dark, enable per user/percent at runtime | Decouple deploy from release — the biggest single de-risker |

- **Deploy ≠ release.** Deploying code with the feature off, then ramping the flag, turns launches from cliff-jumps into dials. Flags also enable instant "rollback" without redeploying. (Pay the tax: retire stale flags monthly, or accrue a config-combinatorics swamp.)
- Every deploy needs an automated health gate (error rate, latency, `/ready`) and an **automatic or one-click rollback**. If rollback is a 40-minute manual runbook, you don't have rollback, you have archaeology.
- Rollback-safety rule: code must be compatible with the *previous* schema and the *next* one (expand–migrate–contract, see `database-design`) — otherwise rolling back the code breaks against the migrated DB.
- Deploy frequently, small, on weekday mornings-to-afternoons. Ten small deploys are safer than one big Friday-evening one — smaller diff = smaller suspect list when metrics twitch.

## Versioning & releases

- Tag releases (semver for libraries; date or build number for apps); generate changelogs from conventional commits.
- The pipeline, not humans, stamps versions and publishes — manual release steps are where "how did prod get this?" mysteries come from.

## Observability of the pipeline itself

- Track: PR-loop duration, main-branch red time, deploy frequency, rollback rate. Rising loop time and rising flake rate are maintenance debts with compounding interest.
- Failed-deploy postmortems feed new pipeline gates: every incident that a check could have caught becomes that check.
