# Colony

Configuration for the [stigmergy](https://github.com/westonpace/stigmergy) loop.
The protocol — roles, claiming, the PR cap, the hard rules, the dispatcher's
decision procedure — lives in that skill. This file holds only what is specific
to the index-plugin refactor.

## Identity

| | |
|---|---|
| Coordination repo | `westonpace/lance-index-plugins` — this one. Plan and queue; no Lance source. |
| Target repo | `lance-format/lance` — where code PRs land. |
| Branch prefix | `claude/idxplugin-` — only these count toward the PR cap. |
| Open PR cap | 3 |
| Loop-control issue | [#1](https://github.com/westonpace/lance-index-plugins/issues/1) |
| Upstream tracking issue | [lance-format/lance#7106](https://github.com/lance-format/lance/issues/7106) |

## Plan documents

Read these at the start of every run:

- [ROADMAP.md](ROADMAP.md) — the architecture and the order the work happens in.
  It describes a destination, not current behaviour. Agents do not argue with it.
- [DECISIONS.md](DECISIONS.md) — what was decided, when, and what it ruled out.

## Labels

| Label | Meaning |
|---|---|
| `gate:human` | Blocked on Weston. Never work it; never remove the label. |
| `blocked` | Blocked on another issue in this repo. The body names which. |
| `hold` | On #1 only: stop the loop. |
| `stage:storage`, `stage:training`, `stage:query` | Which of the three stages the task belongs to. |
| `kind:core` | Touches the core surface or the plan rather than one index. |
| `loop-control` | #1 only. |

## Working in lance-format/lance

- Workers run on the rex devbox (see *Loop*), where `gh` and `git` over HTTPS
  are already authenticated per repository owner. GraphQL and `gh` porcelain
  work; `references/cloud-environment.md` does not apply. A command run outside
  a checkout that needs a token takes it explicitly:
  `GH_TOKEN="$(devbox-github-token lance-format)" gh …`.
- Clone Lance only once you know you have work, under `/workspace`. Do not
  clone it into the coordination repo's checkout.
- **Box limits, as of 2026-12-10.** The shared mbx build cache is unusable:
  `~/.mbx` and `~/.cargo/registry` are root-owned, so plain `cargo` fails with
  `Permission denied`. Until that is fixed, build with `~/.cargo/bin/cargo` and
  a `CARGO_HOME`/`CARGO_TARGET_DIR` under `/workspace` (reuse an existing one
  rather than starting cold). `protoc` lacks the `google/protobuf` includes, so
  `substrait` will not build for `lance --tests`. The box's token cannot re-run
  Actions jobs, so a transient CI failure is re-triggered with an empty commit.
- End replies on review threads with `_Addressed by an automated agent_` so a
  human reviewer knows what they are talking to.
- Verify with `cargo check --workspace`. Do **not** run
  `cargo test -p lance --tests` or `--benches` across targets — link-heavy
  builds exhaust memory.
- Three lockfiles must stay in sync: the root `Cargo.lock`,
  `python/Cargo.lock`, and `java/lance-jni/Cargo.lock`.
- Read dependency edges from the imports, not the module paths. Many are written
  `super::{..., btree::{...}}`, which a search for `scalar::btree` will not find.
- Follow the repo's own `AGENTS.md` files for style and testing.

## Escalate on

In addition to the skill's triggers, open a `gate:human` issue for anything that:

- changes a persisted format or a public API,
- changes the plugin trait surface, or
- contradicts something in `ROADMAP.md`.

Measure first. Ask only what measurement cannot answer — `ROADMAP.md` records
measured ground truth precisely so a question can be settled by counting instead
of guessing.

## Loop

As of 2026-12-11. **The loop runs on [rex](https://www.superlogical.com/rex/docs/what-is-rex)
on Weston's devbox**, in the shape of the skill's `references/rex.md`: a
long-lived dispatcher in one window of a rex session, and every worker a new
window in that session. The dispatcher is started by hand with
`/stigmergy:stigmergy westonpace/lance-index-plugins` and keeps running until
`hold` or Ctrl-C.

| | |
|---|---|
| Worker working directory | `/workspace` — the worker clones what it needs there |
| Worker command | `claude --dangerously-skip-permissions -p "<worker prompt>"` (the box runs as uid 1000, so the flag is accepted) |
| Workers at once | one |
| Worker window label | `worker-<issue or PR>` — never a bare number |
| Worker prompt | the skill's, plus one line naming the worker, so it recognises the loop-control line that fired it as its own |
| Wait bound | 45 minutes per worker |
| Poll interval | 10 minutes |
| Heartbeat | 6 hours, edited in place while idle |
| Consecutive-failure limit | 3 |

The scheduled cloud routines that ran this colony until 2026-12-07 —
worker `trig_015y3hZU9f5K73hTG5mvYx9d` and dispatcher
`trig_011EmvFkoWAxYT45kq5nLuwY` — **no longer exist** (both 404 as of
2026-12-11). Do not recreate one alongside the rex loop: two loops firing on
the same queue race for the same work.

Add `hold` to #1 to stop the loop between runs. To stop a running worker too,
kill the rex session.
