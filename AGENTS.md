# Agents

This repo is a **stigmergy colony**: the plan and the task queue live here, the
code lives in `lance-format/lance`, and agent sessions coordinate only through
this repository — never with each other.

The protocol is not written here. It is the
[stigmergy](https://github.com/westonpace/stigmergy) skill: roles, claiming, the
PR cap, the hard rules, the dispatcher's decision procedure, and how a run ends.

**Every run reads, in this order:**

1. The stigmergy skill — `/stigmergy`, or install it with
   `/plugin marketplace add westonpace/stigmergy`.
   If the plugin is unavailable in your environment, read
   [`skills/stigmergy/SKILL.md`](https://github.com/westonpace/stigmergy/blob/main/skills/stigmergy/SKILL.md)
   and its `references/` directly from that repo. Do not improvise the protocol.
2. [COLONY.md](COLONY.md) — the repos, the branch prefix, the labels, the PR cap,
   and the rules for working in the Lance tree.
3. [ROADMAP.md](ROADMAP.md) and [DECISIONS.md](DECISIONS.md) — the plan.

Then take exactly one role and do one run.
