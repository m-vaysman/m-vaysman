# The experiments

[← Profile](../README.md)

Four experiments, reported separately. Each section says what was done, what was scored, what the result was, and what it does not establish. Where the record is public it is linked. Where it is not, that is stated.

The question behind the first three: can an agent that has not seen the answers work out how two datasets relate, and can what it finds be written as a profile?

## Round 1: a perfect score from a lookup table

**Record:** public. [Issue #547](https://github.com/m-vaysman/recdiffy.net/issues/547), draft PRs [#545](https://github.com/m-vaysman/recdiffy.net/pull/545) and [#546](https://github.com/m-vaysman/recdiffy.net/pull/546). The harness and the results are on unmerged branches.

**Setup.** Eight synthetic pairs of CSV files, each a complete reconciliation written two ways, with no planted errors. One fresh agent built a profile for all eight pairs through a small harness. It could not see the hidden answer keys and never opened the files. The harness did show it a sample of up to 12 rows and lists of the values in each column.

**Score.** Exact entries divided by matched entries.

**Result.** All eight pairs reached 100%. Two got there through workarounds.

In one pair, 640 rows a side, one file wrote trade IDs as `TRD-000001` and the other as `trd1`. The agent worked out correctly that these are the same integer. The engine had no rule that could say so: nothing rewrote key text with a pattern, changed case or stripped padding. So the agent wrote a lookup table of 640 entries for each file, one per record. A second pair, where values differed by a factor of 1,000, was handled the same way.

**What it exposed.**

- **A missing capability.** The profile language could not express a pattern the agent had found.
- **A weak score.** Exact over matched gave 100% to a profile that lists every record. Such a profile says nothing about the next file.
- **A harness that showed too much.** The table was possible only because the harness had listed every ID. With an open-ended ID scheme the pair would have stayed unmatched.
- **The difference between fitting and discovering.** A reusable rule and a memorised answer scored the same.

**What changed.** Two rules were added to the engine and merged: `text.regex`, which rewrites a key with a pattern ([PR #549](https://github.com/m-vaysman/recdiffy.net/pull/549)), and `decimal.scale`, which multiplies by a constant before rounding ([PR #552](https://github.com/m-vaysman/recdiffy.net/pull/552)). The next round forbade any table whose entries are record identifiers or whose size grows with the number of rows.

**Not done.** The blind rerun of the two pairs with the new rules is not on record. The issue is still open.

## Round 2: generator, builder, auditor

**Record:** public. [Issue #553](https://github.com/m-vaysman/recdiffy.net/issues/553) and [PR #554](https://github.com/m-vaysman/recdiffy.net/pull/554). The pull request is open and unmerged, so the artifacts are on a branch.

**Roles.** Three, held by separate agents.

| Role | What it did |
|---|---|
| Generator | Wrote 10 seeded pairs of about 1,000 rows, each a perfect reconciliation written two ways, with a key and a reference profile kept outside the repository during the run. |
| Builder | One fresh instance per pair, each alone. Built a profile using three harness commands: read the headers, validate, run. |
| Auditor | One per pair. Checked the builder's actual tool calls against the rules. |

**Builder's rules.** No reading a data file. No scripts. No table of record identifiers. No access to the hidden folder, other branches or other workspaces. The documentation and the engine source were open.

**Score.** Each final profile was run on its full pair and its row pairings were compared with those of the hidden reference. A pair counted only if the audit was clean, the reconciliation was complete with no breaks, and the builder's stated confidence was right.

**Result.** 10 of 10. None was handed to a human, and none was wrong while confident. The run used about 2.4 million tokens.

**What it does not show.**

- Every pair was solvable by design. Whether an agent says "not confident" when it should is untested.
- The difficulty is bounded by what the generator thought to write.
- The rules were checked afterwards from transcripts. They were not enforced by a sandbox. The first transcript listing truncated long calls. It was rebuilt in full and every command was scanned.
- Builders saw sample values through the engine's own reports, not only headers.
- The auditors were models. This is not independent third-party validation.
- The data is synthetic. Nothing here is a claim about arbitrary datasets.

**Proposed next.** [Issue #555](https://github.com/m-vaysman/recdiffy.net/issues/555) proposes a third round in which the engine may lack the rule a pair needs, and the agent may answer that it cannot solve it. No result of that round as specified is published. The cash benchmark work below began under it.

## A public bank cash benchmark

**Record:** not public. The files are in a local working folder and have not been committed. The baseline figures appear publicly in [issue #559](https://github.com/m-vaysman/recdiffy.net/issues/559). Everything else in this section is reported from my own record of a run on 23 November 2026.

**Data.** BenchRec, a public benchmark for bank cash reconciliation: one account in one currency, 37,123 ledger rows and 32,048 bank lines, of which 31,836 have a true match.

**Score.** Precision is correct lines divided by predicted lines. Match rate is correct lines divided by the bank lines that have a true match. The bar was 99.8% precision for the whole result.

**Setup.** Two engine passes already matched 84.01% of lines at 99.89% precision. Agents were then asked to find rules for the lines those passes left open. Three worked blind, with no answers and no scorer, so each had to estimate from the data alone whether its rules would hold the bar. Two more were given labelled examples, as a comparison. Each wrote a prototype script and a list of rules. Afterwards a separate agent scored every hand-in with a frozen scorer and tried to refute each rule. The protocol was written before any agent started.

**Result, on the whole file.**

| | Predicted | Correct | Precision | Match rate |
|---|---:|---:|---:|---:|
| The two starting passes | 26,777 | 26,747 | 99.89% | 84.01% |
| Plus a blind agent's rules, as its script | 29,728 | 29,682 | 99.85% | 93.23% |
| The same rules restated as engine runs, variant 1 | 29,458 | 29,414 | 99.85% | 92.39% |
| The same rules restated as engine runs, variant 2 | 29,786 | 29,740 | 99.85% | 93.42% |

**All three blind hand-ins**, on the half of the open lines held out for scoring: 95.49% match rate at 99.78% precision, 93.62% at 99.84%, and 93.62% at 99.85%. The first added riskier rules and fell below the bar, so by the protocol it is not a result. The agent whose rules were restated in the engine is the third. It was chosen after scoring, as one of the two that held the bar.

The core rule was found by every agent independently. Both files carry a reference code inside their free text, and the starting passes ignored it.

**What the comparison means.** The small differences between the rows are not the finding. The finding is that rules an agent discovered could be restated as engine runs and score about the same. In that form they are explicit, and they can be reviewed, versioned and run again without the agent.

**The engine restatement was not blind, and it is not identical to the script.**

- It was done after the experiment, outside the protocol, by the session that ran the experiment and held the scorer.
- The reference code is extracted into a column before the engine reads the file. That step sits outside the engine.
- Three of the script's guards were not carried over.
- Repeated identical rows were handled two ways, and both are reported: merged and matched on totals (variant 1), or paired in order (variant 2).
- A first scored run matched about 100 lines, because open rows were not carried correctly from one run to the next. The driver program was changed and the run repeated.

**What it does not show.**

- **It is not fully blind.** The two starting passes had been tuned against this file's answers in an earlier session. The agents were blind to the answers for the open lines, and they started from a system already fitted to this file.
- **One file.** One account, one currency, about four months. No dataset has been held back that nobody tuned on.
- **Three agents.** The two that held the bar share nearly all their correct lines. They are close to one result found twice.
- **No claim of generalization** to unseen datasets, and none about production use.
- **The scoring rule** follows the benchmark's description as I had it. I have not confirmed it at the source.

## Scale

**Record:** private, in the RecDiffy.Bulk repository. The engine's own figures are public in [BENCHMARKS.md](https://github.com/m-vaysman/recdiffy.net/blob/main/RecDiffy.NET/docs/BENCHMARKS.md) and [CAPACITY.md](https://github.com/m-vaysman/recdiffy.net/blob/main/RecDiffy.NET/docs/CAPACITY.md).

**Question.** Can the engine reconcile large inputs at flat memory without being changed?

**Method.** RecDiffy.Bulk partitions both inputs into bucket files by key, runs the unmodified engine on each bucket, and merges the results. For inputs that fit in memory, its tests require the merged output to equal the whole-file output byte for byte. It refuses profiles it cannot partition.

**Result.** 1 million generated rows a side, nine columns, a 16-core desktop.

| Run | Time | Peak memory |
|---|---:|---:|
| Whole file, engine alone | 130 to 138 s | 15 to 18 GB |
| In buckets, 1 worker | 159 s | 0.26 GB |
| In buckets, 8 workers, server garbage collector | 33.5 s | 3.7 GB |

The 8-worker output was compared with a whole-file run and was byte-identical.

**What it does not show.** One machine, one run per bucketed configuration, narrow synthetic rows. The whole-file run fitted in memory, so no input larger than memory was run. Flat memory at larger sizes is the design aim, and here only the 0.26 GB figure supports it. These are measurements, not guarantees. The engine's public benchmarks were taken on a different machine and should not be compared with this table.

## What would strengthen all of this

- A dataset that nobody has tuned on, reserved before any agent sees it.
- Pairs that cannot be solved with the rules available, to test whether an agent says so.
- Pairs with genuine planted errors, to test whether a profile lets one through.
- Publication of the cash benchmark run.
