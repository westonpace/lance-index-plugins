# Automation

Two cloud routines run this effort. They outlive any terminal session.

| Routine | ID | Schedule | Environment | Model |
|---|---|---|---|---|
| dispatcher | `trig_011EmvFkoWAxYT45kq5nLuwY` | `59 * * * *` (hourly) | Default | Sonnet 5 |
| worker | `trig_015y3hZU9f5K73hTG5mvYx9d` | none (fired on demand) | lancedb-big-ones | Opus 5 |

Manage them at <https://claude.ai/code/routines>.

## Why two

The dispatcher is deliberately cheap. It clones only this repo, never Lance,
never builds, and never reads code. It answers one question — *is there work?* —
and if the answer is yes it fires the worker exactly once.

The worker is the expensive one: it clones Lance, builds, and opens PRs. It only
runs when there is something to do, so an idle week costs almost nothing.

## What the dispatcher checks

1. Issue #1 carries the `hold` label → stop immediately.
2. Any open `claude/idxplugin-*` PR in `lance-format/lance` with an unresolved
   review thread or a failing check → triage work exists.
3. Fewer than 3 such PRs open **and** at least one issue here that is
   unassigned and labelled neither `gate:human` nor `blocked` → build work exists.

A `gate:human` issue is never work. The dispatcher will not fire the worker for
one and will not remove the label.

Every run appends one line to issue #1, including runs that fire nothing.

## Stopping it

Add the `hold` label to issue #1. Both routines check it first. To stop them
permanently, disable them at <https://claude.ai/code/routines>.

## Firing it by hand

Run the dispatcher (it will decide as usual), or run the worker directly to skip
the decision. Both from the routines page, or from a Claude Code session with
the remote-routine tool.

## Not yet wired: event triggers

The routine API supports webhook triggers that fire a routine from a GitHub
event — an issue comment, a PR review, a push. That would replace polling for
the reactive half of the loop: a comment on an issue here, or a review on an
effort PR, would wake the worker within seconds instead of up to an hour.

The hourly dispatcher would still be worth keeping as the floor, for work that no
event announces (a stale claim, a newly unblocked issue).
