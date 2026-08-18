# Contributing

Organization-wide default. A repository with its own `CONTRIBUTING.md`
supersedes this file — check for one there first.

## Branching model

Three tiers, always in this direction:

    feature/<name>  -->  development  -->  main

- **`feature/<name>`** — one branch per unit of work, cut from `development`.
  Name it for the work, not the person: `feature/ledger-sync-server`,
  `feature/fix-timeout-handling`.
- **`development`** — the integration branch. Feature branches merge here by
  pull request once the repository's own checks pass. Day-to-day work lands
  here first and gets exercised together before anything ships.
- **`main`** — always green, always what a release is cut from. It only moves
  forward by merging a proven state of `development` in, done deliberately
  rather than on every merge into `development`. Nothing is committed to
  `main` directly.

A repository too small for this — a one-off script, a single-purpose
config repo — can skip the `development` tier and merge feature branches
straight to `main`. Introduce the third tier once there is enough concurrent
work in flight to need an integration point.

## Commits

Subject line in the imperative, under about 72 characters, then a body
explaining **why** — the diff already shows what changed. Keep a commit to
one logical change.

## Pull requests

Fill in the repository's pull request template. Say what changed, why, and
how it was verified. Every pull request needs at least one approval from a
code owner, and the repository's checks must pass before merging.
