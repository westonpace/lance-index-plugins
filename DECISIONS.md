# Decision log

Newest first. Each entry says what was decided and what it rules out. The
reasoning lives in [ROADMAP.md](ROADMAP.md); this is the index to it.

---

### 2026-12-11 — The loop runs on rex, not in the cloud
**Weston, in the dispatcher's terminal (2026-12-10).** The loop runs as a rex
dispatcher on the devbox, firing one worker at a time into windows of the same
rex session. Rex sessions outlive any one client, which meets the original
requirement that the loop outlive a session. The cloud routines are deleted.
Supersedes *Loop runs hourly in the cloud* (2026-12-02). Rules out running a
cloud routine alongside the rex loop. Details are in [COLONY.md](COLONY.md#loop).

### 2026-12-11 — `prefilter` goes to `lance-index-datafusion`, with the vector query interface
**Weston, answering [#11](https://github.com/westonpace/lance-index-plugins/issues/11).** The prefilter belongs to the query interface
for a vector index. Expect a `StandardVectorIndex` abstraction in
`lance-index-datafusion`. It defines the prefilter trait, which lives there too,
and today's implementations follow it there. Nearly all of them are in `lance`'s
`io/exec`, which is query-engine code. This is query-stage work, possibly the last part designed.

Rules out all three options #11 posed: `PreFilter`/`FilterLoader` in core,
`prefilter` in `lance-index-utils`, and with it any relaxation of "`lance` never
imports utils". That rule stands as #7 left it. Supersedes the `prefilter` half
of the 2026-12-10 "What core keeps" entry, which sent it to utils and ruled out
`lance-index-datafusion`. Rules out moving any of `prefilter` before the query
stage. Changes no open task: nothing queued depends on `prefilter`.

### 2026-12-11 — `load_statistics` takes the index UUID, not an `IndexStore`
**Weston, answering [#10](https://github.com/westonpace/lance-index-plugins/issues/10) (option 2).** The storage-stage core trait's
`load_statistics` is given the index UUID and leaves I/O to the plugin. Plugins
that use `IndexStore` get an `IndexStore` factory when they are created and
registered. The factory turns a UUID into a store, which `lance` builds and
caches as it does today.

Rules out `IndexStore`, or a factory that returns one, in the core storage
trait's signatures. The narrower parameter is the UUID, which rules out the
core-defined byte-source or file-handle that #10 gave as option 2's example. Rules out leaving `load_statistics` off the storage trait
(#10 option 3). How a session-scoped factory resolves a UUID to the dataset's
index directory is open as [#14](https://github.com/westonpace/lance-index-plugins/issues/14). [#13](https://github.com/westonpace/lance-index-plugins/issues/13) is now
blocked on #14 rather than #10.

### 2026-12-10 — Mem-WAL contracts are optional plugin traits
**Weston, reviewing [#8](https://github.com/westonpace/lance-index-plugins/pull/8).**
The mem-WAL's in-memory index implementations are index-family code living in
`lance`. The contracts they implement become additional traits an index plugin
provides, alongside the storage and query traits, and each implementation moves
into the index crate that owns the family it mirrors. `lance` keeps the trait
definitions, the registry, and the memtable machinery.

Providing them is **optional**. Rules out requiring every index crate to ship an
in-memory implementation, and makes "leave the index unmaintained in the fresh
tier" the permanent answer for a kind that has none, rather than a transitional
one: introducing an index kind upstream must never make a table unwritable.

Prerequisite it creates: the mem-WAL context types cannot name `Dataset`, so
narrowing them to what a plugin actually needs comes before any implementation
moves. Leaves to the training stage whether a plugin writing its own on-disk
index file at flush stays in the contract.

### 2026-12-10 — What core keeps for the storage stage
**Weston, answering [#6](https://github.com/westonpace/lance-index-plugins/issues/6).** The storage-stage surface `lance` needs from
a scalar plugin is `name`, `load_statistics` and `details_as_json`. Caching is a
separate trait that comes after the storage and query stages. No part of
`ScalarIndex` is storage-stage. `IndexStore`, `IndexReader` and `IndexWriter`
are query- and training-path. `prefilter` goes to `lance-index-utils`
(superseded 2026-12-11 by #11: it goes to `lance-index-datafusion`).

Rules out moving `ScalarIndex`, `IndexStore`/`IndexReader`/`IndexWriter`, or any
caching hook into or out of core during the storage stage. Rules out a
storage-stage core trait that carries more than those three methods. Rules out
`lance-index-datafusion` as `prefilter`'s home (reversed by #11). Two collisions with measured code
are open as gates: [#10](https://github.com/westonpace/lance-index-plugins/issues/10) (`load_statistics` takes an `IndexStore`) and
[#11](https://github.com/westonpace/lance-index-plugins/issues/11) (`lance` implements `PreFilter`). New task: [#13](https://github.com/westonpace/lance-index-plugins/issues/13), blocked
on #10.

### 2026-12-10 — `OrderableScalarValue` goes to `lance-datafusion`
**Weston, answering [#7](https://github.com/westonpace/lance-index-plugins/issues/7):** "Yes, use `lance-datafusion`." It is the
existing crate for Lance's DataFusion utilities, and `lance` and `lance-index`
already depend on it.

Rules out `lance-index-utils` and `lance-index-core` as its home, and with them
the 2026-12-02 line "`OrderableScalarValue` goes to utils because it wraps a
DataFusion type". Rules out sequencing the move behind the mem-WAL B-tree
leaving `lance`. [#5](https://github.com/westonpace/lance-index-plugins/issues/5) is unblocked and narrowed to this type.
`filter_keeps_nothing` still goes to utils, now as [#12](https://github.com/westonpace/lance-index-plugins/issues/12).

### 2026-12-10 — `optimize` and `progress` are training-stage, not storage
**Weston, on [lance-format/lance#11804](https://github.com/lance-format/lance/pull/11804#issuecomment-7590010934).**
`OptimizeOptions` will be part of a DataFusion-based training trait and moves in
a much later phase. So does `IndexBuildProgress`. A module that passes the "who
needs it" test still waits for its stage.

Rules out moving either of them into `lance-index-core` during the storage
stage, and with it lance#11804 as written. Rules out reading "`lance` uses it"
as "move it now". Supersedes the 2026-12-02 re-scope of
[#3](https://github.com/westonpace/lance-index-plugins/issues/3) to `optimize`
and `progress`. #3 becomes training-stage work.

### 2026-12-02 — Four crates, sorted by who needs the code
**Weston, answering [#4](https://github.com/westonpace/lance-index-plugins/issues/4).**
The split is not core-versus-utils with a dependency budget. It is four crates
with distinct jobs, and a module is sorted by which job it serves.

- `lance-index-core` — only what `lance` needs to manage tables: index
  statistics, fragment bitmaps, and the like. No DataFusion.
- `lance-index-utils` — utilities shared between index implementations
  (bitmaps, result sets). Primarily arrow, with DataFusion allowed as an
  optional dependency.
- `lance-index-datafusion` — the "index as query optimizer" extension point,
  stock implementations of it (the *sargable optimizer*, for any index that
  accelerates sargable filters exactly or approximately), and basic training
  routines such as the index trainer's.
- `lance-index-btree`, `lance-index-inverted`, ... — depend on
  `lance-index-utils`, and on DataFusion / `lance-index-datafusion` behind an
  optional feature. Each implements the sargable optimizer trait.

Rules out "core holds every trait an index implementation needs" — that was the
previous framing of the target and it is wrong under this one; an index
implementation's toolkit is `lance-index-utils`. Rules out moving
`ScalarIndexPlugin` anywhere as a unit: it mixes storage, query and training
concerns, and this split replaces it rather than relocating it. Rules out
answering lance-format/lance#7106's "roughly just `lance-core`" as a yes or no —
`lance-io` and `lance-select` live or die per module, by whether the thing using
them is table management.

Unblocks [#5](https://github.com/westonpace/lance-index-plugins/issues/5):
`lance-index-utils` is confirmed, and `OrderableScalarValue` belongs to it.
Re-scopes [#3](https://github.com/westonpace/lance-index-plugins/issues/3) to
`optimize` and `progress`; `prefilter` is query-side and waits on the
core-surface gate.

### 2026-12-02 — The roadmap lives here, not in the Lance tree
**Weston.** Roadmap, task queue, open questions, and agent rules live in this
repo and **only** here. There is no in-tree copy to keep in sync.

[lance-format/lance#11710](https://github.com/lance-format/lance/pull/11710),
which would have added `rust/lance-index-core/ROADMAP.md`, was closed unmerged
for this reason. Its review is preserved: the decisions below dated 2026-12-02
and the corrected dependency graph in `ROADMAP.md` all came out of it.

Rules out: mirroring the roadmap into Lance, and treating a Lance PR as the
place to review a plan change. Plan changes are reviewed here.

### 2026-12-02 — Agents split by role, not by PR
**Weston.** One agent triages CI and reviews across all open PRs; one or two
open new work. Rule that falls out: once a PR is open, Triage owns its branch
and no builder touches it.

### 2026-12-02 — Loop runs hourly in the cloud
**Weston.** The loop must outlive any one session, so it runs as a scheduled
cloud agent rather than a terminal loop.

**Superseded 2026-12-11** by *The loop runs on rex, not in the cloud*.

### 2026-12-02 — `lance-index-utils` joins `lance-index-core`
**Weston, reviewing the roadmap (lance-format/lance#11710, since closed).** Shared code is sorted by who
uses it: `lance-index-core` for what concrete indexes **and** `lance` use —
the plugin contract, kept small — and `lance-index-utils` for helpers shared
between index implementations but never imported by `lance`. Rules out moving
shared scalar infrastructure as one batch. `zoned` looks like utils;
`OrderableScalarValue` goes to utils because it wraps a DataFusion type.

### 2026-12-02 — `lance-index-core` must shed DataFusion
**Weston, reviewing the roadmap (lance-format/lance#11710, since closed)**, restating
[lance-format/lance#7106](https://github.com/lance-format/lance/issues/7106).
The plugin contract should be expressible without a query engine. This is
removal work, not an invariant: core depends on `datafusion-common`,
`datafusion-expr` and `datafusion-execution` today through `ScalarValue`,
`Expr` and `SendableRecordBatchStream` in `scalar.rs`. `lance-index-utils` may
depend on DataFusion as an optional feature.

**Settled 2026-12-02** by the four-crate split above, which replaces the
question rather than answering it as posed: the target is a role, not a
dependency count.

### 2026-12-02 — Indexes will participate in queries as optimizers
**Weston.** An index receives the query plan, rewrites it if it can help, and
otherwise returns it unchanged. Expect one general-purpose scalar index query
optimizer rather than one per index, in a DataFusion-specific crate outside
`lance`. Selection capabilities such as `provides_exact_answer` belong there.
Rules out moving `lance-index/src/traits.rs` during the storage work:
`IndexCriteria`, `FtsPrewarm*` and `IndexDescription` answer "which index
serves this query", not "how is an index stored".

### 2026-12-02 — Registry location left open
**Weston, reviewing the roadmap (lance-format/lance#11710, since closed).** The requirement is dependency
direction — `lance` must not depend on a concrete index crate at compile time —
not where the registry lives. A process-global registry satisfies that as long
as the root fills it; the hard-coded builtin table is what must go. Whether to
pass it through `Session` instead is deferred to the registration move.

### 2026-12-01 — Staging is storage, then training, then query execution
**Weston.** Three stages, not two.

### 2026-12-01 — `lance-index` survives as a facade
**Weston.** It keeps its name and re-exports the plugin crates for out-of-repo
users. Every in-repo consumer moves off it, so our own builds stop compiling it.

### 2026-12-01 — Registration happens at the final compilation root
**Weston.** Python, JNI, or a user's binary chooses the index set. `lance` stays
generic. Rules out `lance` feature-gating a builtin set.

### 2026-12-01 — Extraction order: scalar, then vector, then inverted
**Weston.** Small scalars prove the crate template cheaply; vector needs a new
plugin trait; inverted is largest and most exec-coupled, so it goes last.
