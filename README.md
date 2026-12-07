# lance-index-plugins

Coordination repo for an ongoing refactor of [lance-format/lance](https://github.com/lance-format/lance):
making Lance's secondary indexes **plugins**.

No Lance source lives here, and no copy of this roadmap lives there. This repo
is the only home for the plan, the task queue, and the open questions. Code
changes land as pull requests against `lance-format/lance`; plan changes are
reviewed here.

## The goal

- `lance-index-core` holds every trait and type an index implementation needs,
  and nothing specific to any one index.
- Each index family lives in its own crate (`lance-index-btree`,
  `lance-index-inverted`, `lance-index-vector`, ...).
- `lance` depends only on `lance-index-core` and never names a concrete index.
- Concrete index crates are named only at the final compilation root — the
  Python extension, the JNI library, or a user's own binary — which builds the
  plugin registry.

Once `lance` only talks to traits, an index can be added, removed, or replaced
without touching the core, and a later version can load one dynamically behind a
stable ABI.

Tracking issue in the Lance repo: [lance-format/lance#7106](https://github.com/lance-format/lance/issues/7106).

## How to read this repo

| File | What it holds |
|---|---|
| [ROADMAP.md](ROADMAP.md) | The architecture and the order the work happens in |
| [DECISIONS.md](DECISIONS.md) | Decision log — what was decided, when, and why |
| [COLONY.md](COLONY.md) | The config for this effort: repos, branch prefix, labels, routines |
| [AGENTS.md](AGENTS.md) | A pointer to the protocol, which lives outside this repo |

## How it is run

The loop itself is not described here. It is
[stigmergy](https://github.com/westonpace/stigmergy), a plugin for running an
effort as a series of short agent sessions that coordinate only through a
repository like this one — roles, claiming, the PR cap, the human gates, and the
cheap-dispatcher/expensive-worker pair of cloud routines.

This repo is one colony of that kind. `COLONY.md` is what points the loop at
Lance; everything else about how agents behave is general and lives in the
plugin.

## How to steer it

The agents read this repo every time they run. To change what they do, change
what is written here:

- **Answer a blocked question** — comment on the issue labelled
  `gate:human`, then remove that label. Removing it is the signal: the next run
  folds your answer into `ROADMAP.md` and `DECISIONS.md` and re-plans the queue
  around it. Answer as broadly as you like; reshaping the architecture in a
  reply is expected.
- **Reprioritise** — reorder, close, or edit the task issues.
- **Change the architecture** — edit `ROADMAP.md` (directly or by PR). It is the
  source of truth; agents do not argue with it.
- **Stop everything** — add the `hold` label to the issue titled *Loop control*.

## Status

Open task issues are the live state. Start at the
[issue list](../../issues) sorted by label.
