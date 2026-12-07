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

- Lance is **not attached** to the routine environments. Attach it only once you
  know you have work: `add_repo(owner="lance-format", repo="lance", access=…)`,
  `"read"` to inspect and `"push"` only when you intend to open a PR. See the
  skill's `references/cloud-environment.md` for the rest of the sandbox's rules —
  GraphQL is blocked there and every `gh` call must go through REST.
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

## Routines

As measured 2026-12-07. **This colony runs on one routine, not two** — the
worker polls hourly and runs the decision procedure itself. The dispatcher
exists but is disabled and has not fired since 2026-12-02.

| Routine | ID | Enabled | Schedule | Environment | Model |
|---|---|---|---|---|---|
| worker | `trig_015y3hZU9f5K73hTG5mvYx9d` | **yes** | `59 * * * *` (hourly) | `env_01KFXdaEJuyXFBcsdT9wY7dh` (lancedb-big-ones) | Opus 5 |
| dispatcher | `trig_011EmvFkoWAxYT45kq5nLuwY` | no | `59 * * * *` if re-enabled | `env_01WJDhFAgFLg5yugtmrQyBn9` (Default) | Sonnet 5 |

Managed at <https://claude.ai/code/routines>. Add `hold` to #1 to stop the loop
without touching the routines themselves.
