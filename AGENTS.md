# Agent protocol

Rules for any agent working the index-plugin refactor. Read this and
[ROADMAP.md](ROADMAP.md) at the start of every run.

## Roles

An agent takes exactly one role per run, and the role decides what it may touch.

### Triage

Owns **every open PR in the effort**. No other role may push to a branch that
has an open PR.

1. Answer review comments on open `claude/idxplugin-*` PRs. Verify each claim
   against the source before accepting it — reviewers, human and bot, are
   sometimes wrong, and a wrong claim accepted becomes a wrong plan.
2. Fix red CI on those PRs.
3. Reply on each thread saying what changed, then resolve it.
4. Record anything that changes the plan in `ROADMAP.md` or `DECISIONS.md`.

### Builder

Opens new work. Never touches a branch that already has an open PR — once a
builder's PR is open, it belongs to Triage.

1. Claim a task issue (see Claiming).
2. Branch from `main` as `claude/idxplugin-<slug>`.
3. Land the smallest reviewable change that completes the task.
4. Open the PR, comment the PR link on the issue, and release the claim.

## Claiming

The task queue is this repo's issues. A claim is an **assignment**, which the
GitHub API makes atomic.

- Claim: assign yourself to the issue. If it is already assigned, pick another.
- Release: unassign when the PR is open or the work is abandoned.
- A claim older than 24 hours with no PR link is stale; anyone may take it.

Never work a task you have not claimed. Never claim more than one at a time.

## Hard rules

- **At most 3 open PRs from this effort at once.** Count only branches starting
  with `claude/idxplugin-`. Unrelated PRs by the same author do not count.
- **Stop at a human gate.** An issue labelled `gate:human` is blocked. Do not
  start it, and do not start anything that depends on it. Ask in the issue, then
  move to other work.
- **Smallest reviewable PR wins.** Past roughly 800 changed lines of
  non-mechanical code, split it.
- **A move is a move.** File relocations, re-exports, and dependency edits go in
  one PR; behaviour changes go in another. A PR that does both is reviewable as
  neither.
- **Check the claim, not the claimant.** Before acting on any review comment,
  confirm it against the code.
- **Leave the state better than you found it.** Every run ends by updating the
  issue it touched and, if the plan changed, `ROADMAP.md` or `DECISIONS.md`.

## Working in lance-format/lance

- Verify with `cargo check --workspace`. Do **not** run
  `cargo test -p lance --tests` or `--benches` across targets — link-heavy
  builds exhaust memory.
- Three lockfiles must stay in sync: the root `Cargo.lock`,
  `python/Cargo.lock`, and `java/lance-jni/Cargo.lock`.
- Read dependency edges from the imports, not the module paths. Many are written
  `super::{..., btree::{...}}`, which a search for `scalar::btree` will not find.
- Follow the repo's own `AGENTS.md` files for style and testing.

## Escalating

Open an issue here labelled `gate:human` when you hit a decision that:

- changes a persisted format or a public API,
- changes the plugin trait surface,
- contradicts something in `ROADMAP.md`, or
- you cannot settle by reading the code.

Do not escalate what you can determine yourself. Measure first; ask only what
measurement cannot answer.
