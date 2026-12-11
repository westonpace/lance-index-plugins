# Index plugin roadmap

Lance indexes are becoming plugins. The target shape:

- `lance-index-core` holds what `lance` needs in order to manage tables —
  index statistics, fragment bitmaps, and the like. It is `lance`'s side of the
  contract, not the index implementor's toolkit, and it carries no DataFusion.
- `lance-index-utils` holds utilities shared between index implementations:
  bitmaps, result sets, and similar. Primarily arrow. DataFusion is allowed
  here, but only as an optional dependency. `lance` never imports it.
- `lance-index-datafusion` holds the "index as query optimizer" extension
  point, together with stock implementations of it — chiefly a *sargable
  optimizer*, which any index that can accelerate a sargable filter, exactly or
  approximately, can implement. It also holds basic training routines, the work
  the index trainer does today.
- Each index family lives in its own crate (`lance-index-btree`,
  `lance-index-inverted`, `lance-index-vector`, ...), depending on
  `lance-index-utils`, and on DataFusion and `lance-index-datafusion` behind an
  optional feature. Each implements the sargable optimizer trait.
- `lance` depends only on `lance-index-core`. It never names a concrete index.
- Concrete index crates are named only at the final compilation root — the
  Python extension, the JNI library, or a user's own binary — which builds an
  `IndexPluginRegistry` and hands it to the `Session`.

The last point is the one that makes the rest worth doing. Once `lance` only
talks to traits, an index can be added, removed, or replaced without touching
the core, and a future version can load one dynamically behind a stable ABI.

This document records the decisions that shape the migration so each PR does not
re-argue them. It describes a destination, not current behavior.

## Where things stand

`lance-index-core` already holds `Index`, `IndexType`, the metrics and remapping
traits, and most of the scalar surface (`ScalarIndex`, `IndexStore`, `AnyQuery`,
`SearchResult`). `ScalarIndexPlugin` and `IndexPluginRegistry` exist in
`lance-index`, but the registry hard-codes its builtins, the plugin trait lives
next to the implementations it abstracts, and `lance` reaches past the traits
into concrete index internals in roughly thirty files. Vector indexes have no
plugin trait at all.

Measured against the target above, much of that scalar surface is in the wrong
crate. `AnyQuery` and `SearchResult` are query-side, `IndexStore` is
implementation machinery, and `ScalarIndexPlugin` mixes storage, query and
training concerns in a single trait. Shrinking the core is as much of the work
as filling it.

## Decisions

**Storage first, training second, query execution last.** Three stages, not two.
Storage comes first: how an index is written, read, remapped, and described on
disk. Training follows: how an index is built and optimized from data. Query
execution comes last.
Full-text and vector *execution* still live in `lance` (`io/exec/fts/`,
`dataset/scanner/fts*`, `dataset/udtf/hybrid.rs`) and keep a direct dependency on
the index crate that backs them. Moving execution behind plugin-provided planners
is the final phase of this effort, not an abandoned goal — but it needs its own
design round, and doing it last means the trait surface is informed by every
index that already went through the migration.

The shape that phase is aiming at: an index participates in a query as an
*optimizer*. It receives the query plan, decides whether it can improve it, and
returns either a rewritten plan or the plan unchanged. Most indexes answer that
question the same way — the scalar indexes especially — so the expectation is a
single general-purpose scalar index query optimizer rather than one
implementation per index, living in `lance-index-datafusion`. It has a name —
the *sargable optimizer* — and serves any index that can accelerate a sargable
filter, exactly or approximately.
Capability questions that exist only to choose an index for a query, such as
`provides_exact_answer`, belong to that optimizer, and much of the scalar plugin
trait follows them there (see below). This is why index *selection* is out of scope until
then: `IndexCriteria` and the `IndexDescription` surface in
`lance-index/src/traits.rs` answer "which index should serve this query", not
"how is an index stored", so they stay where they are while storage and training
move.

**`lance-index` survives as a facade.** It keeps its name and re-exports the
plugin crates, so out-of-repo code that depends on it keeps compiling. Every
in-repo consumer — `lance`, `python`, `java/lance-jni`, `lance-geo`,
`lance-namespace-impls`, `rust/examples` — moves to the specific crates it needs,
so our own builds stop compiling the facade and we notice immediately if `lance`
regains a dependency it should not have.

**The root populates the registry; `lance` does not.** The requirement is about
dependency direction, not about where the registry lives: `lance` must have no
compile-time dependency on any concrete index crate, so the set of available
indexes is chosen by whoever links the final binary.

A process-global registry satisfies that requirement perfectly well, as long as
the root is what fills it — `lance-index` already has
`register_scalar_index_plugin` and a freeze-on-first-use registration table built
on exactly that idea. What has to go is not the global, but the hard-coded
builtin table inside it.

Passing the registry through `Session` instead buys three things a global cannot:
two tests, or two datasets in one process, can use different plugin sets;
there is no static-initialization-order hazard between registration and first
use; and a future dynamic-loading mode can scope a plugin set to the dataset that
needs it. It costs plumbing through the APIs that open indexes. Which of the two
to adopt is still open — the extraction work is the same either way, and the
choice only has to be settled before the registration move itself.

**`lance-index-core` is defined by its consumer, not by its dependency list.**
Core holds what `lance` needs to manage tables — index statistics, fragment
bitmaps, and the like — and nothing else. That is the test to apply when sorting
a module, and it settles the DataFusion question as a consequence rather than as
a rule of its own: table management does not need a query engine, so core
carries none. `scalar.rs` uses `ScalarValue`, `Expr` and
`SendableRecordBatchStream` today, giving core dependencies on
`datafusion-common`, `datafusion-expr` and `datafusion-execution`. Those go, and
the surface that needs them goes with them, to `lance-index-datafusion`.

This replaces the narrower question lance-format/lance#7106 raised — whether
core should target "roughly just `lance-core`". The target is a role, not a
dependency count. Whether `lance-io` and `lance-select` survive in core follows
from whether the thing using them is table management, decided per module
rather than up front.

The upstream tracking issue for the DataFusion half of this is
[lance-format/lance#7981](https://github.com/lance-format/lance/issues/7981),
"Reduce datafusion dependency in lance-index-core" — open, and not previously
cited here. It wants core "as lightweight as possible, ideally only depending on
Arrow", which agrees with the decision above. It also carries a caveat the
decision does not: *"I'm worried we do not have a good expression language and I
think that might be required."* Removing DataFusion from core entirely may
therefore depend on having an expression language to replace `Expr` and
`ScalarValue` with, which is not scoped anywhere in this plan. Treat full
removal as the direction and the expression language as its open prerequisite.
[#6](https://github.com/westonpace/lance-index-plugins/issues/6) settled which
surface the storage stage touches (see *What core keeps* below), and none of it
needs `Expr`, so the prerequisite does not block the storage stage.

`lance-index-utils` may depend on DataFusion, but as an optional feature that
only the index implementations wanting it turn on. The index crates take the
same shape: `lance-index-btree` and its siblings depend on `lance-index-utils`
unconditionally, and on DataFusion and `lance-index-datafusion` behind a
feature.

**The scalar plugin trait is split, not relocated.** `ScalarIndexPlugin` today
does three jobs at once: the storage side (statistics, fragment bitmaps), the
query side (deciding whether and how an index can serve a plan), and some
training. Those are three crates under the shape above, so the trait does not
move anywhere as a unit — it is replaced, and much of what it does today should
end up behind the sargable optimizer trait in `lance-index-datafusion`. A PR
that relocates `ScalarIndexPlugin` whole, into any crate, is building the wrong
thing.

**What core keeps, for the storage stage.** Weston answered
[#6](https://github.com/westonpace/lance-index-plugins/issues/6) on 2026-12-10:

- **`ScalarIndexPlugin`'s storage remnant is three things:** `name`, loading
  statistics (`load_statistics`), and rendering the details message as JSON
  (`details_as_json`). That is the whole storage-stage surface `lance` needs from
  a plugin. Caching (`get_from_cache`, `put_in_cache`, `cache_snapshot`, ...) is
  a separate trait of its own, and it comes in a phase *after* the storage and
  query stages, not during either one.
- **`ScalarIndex` has no storage-stage part.** None of the trait is part of the
  storage stage. It stays where it is until the query and training stages
  decide its shape.
- **`IndexStore`, `IndexReader` and `IndexWriter` are on the query and training
  paths.** They are not part of the storage stage, so they do not move during
  it.
- **`prefilter` is query-side**, so by the stage test it moves in the query
  stage, not now. Its destination was first given as `lance-index-utils`; #11
  changed it to `lance-index-datafusion` (below).

Two of these collided with measured code, and each got its own gate rather than
being resolved here.

- [#10](https://github.com/westonpace/lance-index-plugins/issues/10), answered by Weston on 2026-12-11: `load_statistics` took an
  `Arc<dyn IndexStore>`, which would have pulled `IndexStore` into core. **The
  core trait's `load_statistics` takes the index UUID instead** (the details
  argument was not in question and stays), and the plugin decides how to do its own I/O. Plugins that
  use `IndexStore`, which is all of them today, are given an `IndexStore` factory
  when they are created and registered. The factory turns a UUID into an
  `IndexStore`, and `lance` builds and caches that store as it does today. A
  plugin can use different I/O entirely. So neither `IndexStore` nor the factory
  (it returns an `IndexStore`) is part of core's storage contract. `IndexStore`
  is in `lance-index-core` today (see *Where things stand*), but nothing new
  depends on it staying there.
  How a registration-time factory gets from a UUID to the right directory is
  gated as [#14](https://github.com/westonpace/lance-index-plugins/issues/14). Opening a store today needs the dataset's
  index-files directory, the object store for the index's base, the metadata
  cache, the file format version and the index's file sizes, and none of these is
  in the UUID.
- [#11](https://github.com/westonpace/lance-index-plugins/issues/11), answered by Weston on 2026-12-11: `prefilter`'s `PreFilter` and
  `FilterLoader` are traits that **`lance` implements** and indexes consume.
  At `lance-format/lance@ca0bfd7` there are ten production impls in
  `lance/src/{index,io/exec}`, referenced from 27 non-test files of `lance`. That
  is the same collision with "`lance` never imports utils" that
  `OrderableScalarValue` hit. **It is resolved by sending neither the traits
  nor their implementations to utils or core.** The prefilter is part of the
  *vector index query interface*. Expect a `StandardVectorIndex` abstraction in
  `lance-index-datafusion`. That abstraction defines the prefilter trait, which
  lives in `lance-index-datafusion` with it. Today's implementations go there
  too: nearly all of them sit in `io/exec`, which is query-engine code. This is
  query-stage work, and the vector query traits may be the last part of that
  stage to be designed. Weston did not single out `NoFilter` or
  `sample_blocked_share`. They travel with the trait unless the query-stage
  design says otherwise.

  Moving `lance`'s `io/exec` impls out of `lance` is part of moving execution
  behind plugin planners (see the staging decision above). It is not a new
  edge from `lance` to `lance-index-datafusion`, and it is decided in that
  design round, not here.

**Order: scalar, then vector, then inverted.** The small scalar indexes prove the
crate template on a surface where a mistake is cheap to correct. Vector comes
next because it needs a new plugin trait and will reshape the core. Inverted is
last: it is the largest index by a wide margin and has the deepest execution
coupling, so it benefits most from a settled template.

## Sequence

Shared scalar infrastructure moves out of `lance-index` before any index does,
but it does not all move to the same place. Sort each module by who needs it:

- `lance-index-core` — what `lance` needs to manage tables. It stays small, and
  "an index implementation needs it" is not a reason to put something here.
- `lance-index-utils` — helper code shared by several index implementations but
  never imported by `lance`.
- `lance-index-datafusion` — anything that exists to make a query faster, plus
  the DataFusion-based training utilities.

So `expression`, `eval`, `lance_format`, `registry`, `seed`, `tuple`, and `zoned`
are not a single batch to relocate; each is sorted by that test. `zoned` looks
like utils rather than core.

**Who needs a module decides where it goes. Its stage decides when it moves.**
Apply both tests. The first answers *where*, the second answers *when*, and
passing the first is no reason to move early.
[lance-format/lance#11804](https://github.com/lance-format/lance/pull/11804)
checked only the first. It moved `optimize` and the `IndexBuildProgress` half of
`progress` into core during the storage stage, on the grounds that `lance`
drives optimization and passes progress callbacks. Weston stopped it on
2026-12-10:

> OptimizeOptions will be part of a datafusion-based training trait. It should
> be moved in a much later phase. The same goes for `IndexBuildProgress`.

So both are **training-stage** work and stay in `lance-index` until that stage
begins. Look at the fields: `OptimizeOptions` carries `retrain`,
`enable_partition_rebalancing`, `num_indices_to_merge` and the row budgets. These
are build and merge knobs, not things that describe how an index is stored, and
the struct embeds an `Arc<dyn IndexBuildProgress>`, which is why the two travel
together. Their destination is the DataFusion-based training trait, not core.
How `lance` reaches them once it depends only on `lance-index-core` is a question
for the training stage's design round, not this one.

The 2026-12-02 split of `progress` measured something that is still true, and the
training stage will need it. `stage_until_first_batch` is built on
`datafusion_physical_plan` and is called only by `scalar::{bitmap, btree,
label_list}` and `lance-geo`'s rtree, never by `lance`. Its tests reach into
`scalar::{bitmap, label_list, registry, zonemap}`.

`prefilter` is destined for `lance-index-datafusion`, behind the vector index
query interface, and moves in the query stage (see #11 under *What core keeps*
above).

Extraction order then follows the dependency graph between indexes. Only
`btree`, `ngram`, `zonemap`, `bloomfilter`, and `fm` depend on no sibling index.
`btree` goes first, because three other indexes reach into it.

`bitmap` and `listelement` depend on `btree`, but for different reasons, and the
difference decides how each is handled. `bitmap` borrows two general-purpose
helpers, `OrderableScalarValue` and `filter_keeps_nothing`, which are not
btree-specific; lifting them out of `btree` is an early prerequisite and leaves
`bitmap` independent. The two go to different places.

**`OrderableScalarValue` goes to `lance-datafusion`** (Weston, answering
[#7](https://github.com/westonpace/lance-index-plugins/issues/7), 2026-12-10).
`lance` imports it itself, in production code (see *The mem-WAL index subsystem*
below), so utils is ruled out: it would give `lance` a dependency on utils on day
one. Core is ruled out too, because the type wraps a DataFusion `ScalarValue`.
`lance-datafusion` is the existing home for Lance's DataFusion utilities. `lance`
and `lance-index` both already depend on it, so the move adds no dependency edge
and does not wait for the mem-WAL B-tree to leave `lance`. The type is
self-contained: it needs only `ScalarValue`, `std` and `lance_core::deepsize`.
`bitmap` and `btree` use it unconditionally, so they depend on DataFusion
unconditionally wherever it lives. That cost already existed and does not
depend on the choice of crate.

**`filter_keeps_nothing` goes to `lance-index-utils`.** It is `pub(super)`,
reaches only `scalar::{bitmap, btree}`, and its `OldIndexDataFilter` parameter
already lives in `lance-index-core`. `listelement` genuinely composes a
btree — it trains and loads through `BTreeIndexPlugin` and merges through
`BTreeIndex::merge_segments` — so it stays downstream of `btree` and the extracted
`lance-index-listelement` depends on `lance-index-btree`. Plugin crates may
depend on each other; only `lance` may not depend on any of them.

`labellist` needs `bitmap`, and `btree` in its tests. `json` needs `bitmap`,
`btree`, `ngram`, and `inverted`; `minhashlsh` needs `inverted`. So those last
two wait for the inverted extraction despite being small.

Read these edges from the imports, not from the module paths. Several are written
as `super::{..., btree::{...}}`, which a search for `scalar::btree` does not find.

Vector is split into its shared machinery (quantization, k-means, storage, graph)
and then the index families built on it.

Registration moves out last, once there is something to register.

## Conventions for each extraction

A crate extraction is a move, not a rewrite. File moves, re-exports, and
dependency edits belong in one PR; behavior changes belong in another. A PR that
does both is not reviewable as either.

Each index crate owns its own protobuf details message, its plugin
implementation, and its tests. It registers itself through a constructor the
embedder calls — the core registry has no table of known index names.

## Measured ground truth

Taken at kickoff, 2026-12-01. Re-measure before relying on it.

| Area | LOC |
|---|---|
| `lance-index` total | 241,721 |
| `scalar/` | 161,619 |
| `scalar/inverted/` | 82,366 |
| `vector/` | 73,261 |
| `lance-index-core` | 2,613 |

`lance` reaches past the plugin traits into concrete index internals: 348
`lance_index::scalar::` references, 265 of them to `inverted`, across roughly 30
non-test files.

`lance-index-core` depends today on `datafusion-common`, `datafusion-expr`,
`datafusion-execution`, `lance-io`, `lance-select`, `arrow-array`,
`arrow-schema`, `arrow-select`, `bytes`, `futures`, `prost-types`, `roaring`,
`serde`, `serde_json`, and `tokio` — well beyond what table management needs.
(lance-format/lance#7106 framed the target as "roughly just `lance-core`"; the
2026-12-02 decision replaces that framing with the role test above, but this is
the same list that has to shrink.)

## Scalar index dependency graph

Measured by matching `\b<name>::`, not `scalar::<name>` — several edges are
written `super::{..., btree::{...}}` and a module-path search misses them.

| Index | Depends on |
|---|---|
| `btree`, `ngram`, `zonemap`, `bloomfilter`, `fm` | nothing |
| `bitmap` | `btree` only by path: `btree::OrderableScalarValue`, a re-export of `lance_datafusion::OrderableScalarValue`. `filter_keeps_nothing` now comes from `lance-index-utils`. Re-measured at `acfb096`, 2026-12-10. |
| `list_element` | `btree` (`BTreeIndexPlugin`, `BTreeIndex::merge_segments`) |
| `label_list` | `bitmap`; `btree` in tests |
| `json` | `btree`, `bitmap`, `ngram`, `inverted` |
| `minhash_lsh` | `inverted` |
| `inverted` | nothing |

An apparent `inverted` → `json` edge is a false positive: it is `lance_arrow::json`
and inverted's own `json` submodule, not the JSON index.

## The mem-WAL index subsystem

`lance` does not only consume indexes. The mem-WAL maintains in-memory indexes
mirroring the base table's, and builds the on-disk index when a memtable
flushes. A significant amount of code implements them — B-tree, HNSW and
full-text, plus a skiplist arena and a primary-key index — behind a second
plugin system of its own (`MemIndexParams`, `MemIndex`, `PrimaryKeyIndex`,
`MemIndexPlugin`) living inside `lance`.

A mem index does three things, not one:

1. **Build and maintain.** It is created when a memtable opens and indexes
   every row written into it, reporting its resident bytes to the flush
   trigger's memory budget.
2. **Search.** It answers ranked queries over rows not yet flushed, and
   filters through a query parser it supplies.
3. **Produce the on-disk index at flush.** Either by handing rows to the
   regular index builder as training data, or by writing the on-disk index
   itself and returning the metadata to record.

Each implementation is therefore a second implementation of its index family,
and reaches into that family's internals to do it — the full-text mirror builds
through the inverted index's own builder, the HNSW mirror through the vector
crate's graph, quantizer and IVF storage.

**The mem-WAL contracts become additional traits an index plugin provides.** An
index crate that ships one owns its in-memory implementation next to its on-disk
one, the same way it owns its details message, its storage implementation and
its tests. `lance` keeps the trait definitions, the registry, and the memtable
machinery that drives them — the same relationship it has with the storage and
query traits.

**Providing them is optional, and the mem-WAL handles plugins that do not.** An
index kind with no in-memory implementation is left unmaintained in the fresh
tier: queries over unflushed and freshly flushed rows fall back to a scan, and
the write still succeeds. Introducing an index kind upstream must never make a
table unwritable, so this is the permanent behaviour, not a transitional one.

**The contracts cannot name `Dataset`.** A plugin crate cannot depend on
`lance`, so the context types a mem index receives carry the values it needs and
a narrow trait for reading its base index's parameters. Narrowing them comes
before any implementation moves.

The in-memory B-tree is built on `OrderableScalarValue`, which is why `lance`
imports that type in production code today. The type lives in
`lance-datafusion`, which `lance` and the index crates can both depend on, so
moving the B-tree mirror places no constraint on it, and it places none on the
B-tree mirror.

The order follows the extraction order above: B-tree, then vector, then
inverted.

The flush contract today covers both ways of producing the on-disk index —
handing over training data, and writing the index file directly. Whether both
survive in the final contract is settled in the training stage, alongside the
rest of how an index is built.
