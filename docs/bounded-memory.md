# One decision, traced: keeping the engine and bounding its memory

[← Profile](../README.md)

This page follows one design decision from the constraint behind it to the measurement that tested it, and records who contributed what.

The engine's own figures are public and linked. The design session of 15 November 2026 and everything about RecDiffy.Bulk are from private records, reported as recorded.

## A functional-first engine

I studied computer science for several semesters at Northeastern University, and my introductory course in functional programming was taught by Matthias Felleisen. What stayed with me was a habit: keep data immutable, build behaviour by composing functions, and treat every piece of mutable state as a cost.

RecDiffy.NET is built that way. Its [first specification](https://github.com/m-vaysman/recdiffy.net/blob/main/RecDiffy.NET/docs/ARCHITECTURE-SPEC.md), since superseded, says: "Each stage reads an immutable batch and returns a new batch plus diagnostics. Rules are pure." The result model is immutable, and side effects sit at the edges.

It is functional-first and not strictly functional. The engine's [agent instructions](https://github.com/m-vaysman/recdiffy.net/blob/main/AGENTS.md) say "lean functional where it stays readable", and allow the exceptions that performance requires: "Local mutation inside a helper is acceptable when it remains unobservable", and "Use loops, builders, or spans when justified by algorithmic constraints or measured performance." When immutable updates inside a loop turned out to copy a path through a tree on every commit, they were replaced by builders that stay inside their method and return the same immutable value ([PR #417](https://github.com/m-vaysman/recdiffy.net/pull/417)).

I adopted the style to help me read the code. It turned out to help the agents as well. A pure function can be checked from its inputs and outputs.

The style has one consequence that this whole page depends on. The engine is deterministic: the same rows in any order, with the same profile and engine version, give the same result. A result that depends only on its inputs can be computed a second way and compared.

## The limit

The engine keeps both files in memory, together with everything a result needs in order to explain itself. On the engine's public capacity run that came to about 10 kB of heap per input row ([CAPACITY.md](https://github.com/m-vaysman/recdiffy.net/blob/main/RecDiffy.NET/docs/CAPACITY.md), 13 November 2026, an older two-socket server, narrow synthetic records):

| Rows a side | Time | Peak heap |
|---:|---:|---:|
| 100,000 | 24.7 s | 2.14 GB |
| 1,000,000 | 297.9 s | 18.27 GB |
| 1,000,000, heap capped at 8 GB | Out of memory after 110.7 s | |

On a desktop the same million-row run took 15 to 18 GB.

## The alternatives

- **Port the engine to another language.** The working session described below was opened to assess a port to Rust, and the assessment was set aside almost at once. When I returned to the question after the design was settled, the agent's estimate was that the language might gain a factor of two and a different data layout a factor of ten or more. Those are estimates, not measurements. No port was built.
- **Change the data layout inside the engine.** Rows held as flat binary data and not as objects would cut the memory at its source. It means changing types that are shipped, which under [extend, not edit](engineering-method.md#extend-not-edit) needs an explicit CHANGE ticket or a rewrite. That is a larger and riskier change than a wrapper.
- **Leave the engine alone and feed it pieces.** Run it unchanged, through its public interface, on inputs of a size it already handles well.

## How the design was reached

The design took shape in about an hour and a quarter of one session with an AI agent, two days after the limit was measured. The steps, in order:

| Step | From me | From the agent |
|---|---|---|
| 1 | A narrower idea: write each committed match to a fast disk as it is made, so that only unmatched rows stay in memory. My brief asked what happens when few rows match, and required the result to equal the in-memory result exactly. | As proposed it frees almost nothing, because a committed match only points at rows the result keeps to the end. It suggested partitioning rows by the fields every matching pass shares, as a change inside the engine. |
| 2 | A question: what do the large data systems do? The problem could not be new. I named no algorithm. | A survey. Two approaches stood out: hold rows as flat data, and partition by key, spilling partitions to disk, as databases have done since the Grace hash join. |
| 3 | I chose the second direction, and proposed sorting both files externally on their keys, so that they can be streamed. | This is how mainframe reconciliation worked. It is exact only if the sort is on normalized keys and the passes share key fields. |
| 4 | Write both files as one, each row tagged with its side, sorted by key. | A full sort is not needed. Rows with equal keys only have to sit together, so hash the key and append each row to one of a few hundred partition files. |
| 5 | Cut the input into batches of about 20,000 rows, the size the engine already handles in seconds, and reconcile each batch as an ordinary run. | Then the engine can run unchanged, through its public interface. |
| 6 | The consequence for scope: if the engine only ever sees a size at which it is already proven, only the wrapper around it has to be made production grade. | The wrapper then owns what the engine cannot see from inside a batch: cutting, whole-file rules, merging in single-run order, completeness, failure. |
| 7 | The same idea on unsorted files: take 20,000 rows at a time by position, recursively. | Wrong in that form. A row's partner may be anywhere in the other file, so answers can differ from a single run, and memory is not bounded. Recurse on the key, not the position: route every row by a hash of its key before any matching starts. This is the textbook Grace hash join. |

The scope was mine: an unchanged engine, fed bounded pieces, with all the new risk in a wrapper. So was the requirement that the result be exactly equal to a single run. Hash partitioning in place of sorting, the conditions under which partitioning is exact, and the name of the algorithm came from the agent.

After the first measurements I set one more rule: at most 128 bucket files open at once.

Five other models reviewed the first working version the next day. They were asked for improvements and were told the algorithm's name, so they are not independent evidence of the route to it.

## The established idea

The Grace hash join comes from the GRACE database machine project at the University of Tokyo in the early 1980s. To join two tables too large for memory, partition both by a hash of the join key into files on disk. Rows with equal keys land in the same partition on both sides. Then join each pair of partitions in memory, one pair at a time. A partition that is still too large is partitioned again.

Record matching has a related idea called blocking, which limits comparisons to rows that share a key.

## What was built, and how it differs

RecDiffy.Bulk reads both inputs once, appends each row to a bucket file chosen by a hash of its key, runs the engine on each bucket as an ordinary small reconciliation, and merges the results.

It is not a textbook Grace hash join, because the step inside each bucket is a whole reconciliation and not a join.

| | Textbook Grace hash join | RecDiffy.Bulk |
|---|---|---|
| Work per partition | Build a hash table on one side and probe it with the other | A full run of the unmodified engine: normalize, consolidate, match in several passes, compare, explain |
| The key | The join column as stored | Computed from normalized values, which only the engine can produce. Each chunk of rows is first run through the engine against an empty other side, and the canonical values are read back. Rows are therefore normalized twice. |
| Number of keys | One join key | Several matching passes, each with its own key. The bucket key is the set of fields every pass shares, so no pass could have paired two rows that sit in different buckets. |
| No common key | Does not arise | Rows are linked when any one pass gives them the same key. Each connected group stays in one bucket. A run whose largest group is too big is refused. |
| Rows without a partner | Dropped, in an inner join | Every row is accounted for: unmatched, ambiguous and set-aside rows are all in the result. A check confirms that each input row appears exactly once. |
| Row order within a partition | Not significant | Kept as in the input, so that each bucket's result is written exactly as a whole-file run would write it |
| Output | Any order | Byte-identical to a whole-file run, whatever the number of buckets or workers. Each result line carries its original position, and the merge restores input order. |
| Overflow | Partition again | Kept: an oversized bucket is split on further digits of the hash. A bucket holding a single key cannot be split and runs whole. |
| Applicability | Any equality join | Refuses profiles it cannot prove safe to partition, among them lifecycle consolidation, packages, and profiles with no declared row key |
| Other | | A run that stops can be continued. Buckets are matched on several threads, which pays mainly under .NET's server garbage collector. |

The engine was not changed. Bulk uses it only as a published package, pinned to one version, and identical output holds against that version only.

## The test

One rule decides whether the design is right. For any input that fits in memory, a whole-file run and a bucketed run must write the same three output files, byte for byte. Both are written through the same code, so a difference in the files is a difference in the result. The project calls this the referee.

The referee exists because of the first section of this page. Only a deterministic engine has a single right answer for a partitioned run to reproduce.

- **The first run failed.** Seven of 22 tests failed, all where buckets were split. The cause was a file left open, not the design. After the fix all 22 passed.
- **The test was tested.** The bucket key was made too fine on purpose, so that partners would land in different buckets. Thirteen tests failed. The comparison does catch a wrong key.

## The timeline

| Date, November 2026 | Event |
|---|---|
| 13 | The limit is measured: 18.27 GB at one million rows a side |
| 15 | The design session |
| 16 | The first bucketed run passes its 22 tests, on fixture data of about 300 rows a side. The same day, million-row runs on the desktop and one server give byte-identical output. |
| 17 | Whole-file comparisons on a second server, other shapes of data, and runs of 3 and 5 million rows a side |

## Measurements

One million generated rows a side, nine text columns, about 71 bytes a row. Bucketed runs used 8 workers. Both runs in each row used the same garbage-collector settings.

| Machine | Whole file | Bucketed | Identical output |
|---|---|---|---|
| Desktop, 16 cores, 64 GB | 93.4 s | 33.5 s, 3.7 GB | Yes |
| Server, 20 cores, 64 GB | 231 s | 79.4 s, 4.1 GB | Yes |
| Server, 16 cores, 256 GB | 220.1 s, 16.0 GB | 77.6 s, 3.8 GB | Yes |

With one worker and the default collector, the bucketed run on the desktop was slower than the whole-file run: 174.9 s against 129.8 s, at 254 MB against about 17 GB. Partitioning buys memory first. Time comes from running buckets in parallel.

Other shapes of data, on the 256 GB server, all byte-identical:

| Shape | Whole file | Bucketed | Faster by |
|---|---:|---:|---:|
| 30 columns | 390.1 s | 162.4 s | 2.40x |
| 10% of rows on one key | 1,217.2 s | 1,110.6 s | 1.10x |
| Passes that share no key | 231.5 s | 173.3 s | 1.34x |

Above one million rows, on the 64 GB server: 3 million rows a side in 224.7 s at 2.7 GB peak, and 5 million in 392.3 s at 3.1 GB. The rate held. No whole-file run was made at those sizes, so identical output was not checked there.

## What this does not show

- All three machines are mine. Almost every figure is a single run. One configuration was repeated three times: 78.0, 80.0 and 78.4 s.
- The rows are synthetic.
- Byte-identical output is established up to one million rows a side and no further.
- A key that holds a large share of the rows defeats partitioning. With 10% of rows on one key the gain was 1.10x.
- Not tested: a real process kill, ambiguous matches at scale, inputs above 5 million rows a side.
- RecDiffy.Bulk is private. Nobody outside the project has reproduced these figures.

## What the sequence shows

Three days passed between measuring the limit and a byte-identical million-row run, and one day between the design session and that run.

Three things the run depended on were in place before the session began: an engine whose result depends only on its inputs, a rule that shipped code stays closed, and the requirement that a new path give exactly the old answer. The session itself went on the choice of design and the conditions under which it is exact. Writing the code took a day.
