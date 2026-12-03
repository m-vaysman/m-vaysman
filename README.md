<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/workbench-dark.png">
  <img src="assets/workbench-light.png" alt="A desktop window comparing a trade blotter with broker confirmations in three panes. One trade is selected. It was paired on its trade ID, and its quantity is 3,000 in one file and 3,100 in the other.">
</picture>

<sub>The results workbench from RecMerge Pro, in its sample host, on generated data. The selected trade was paired on its ID and still fails: the quantity is 3,000 in one file and 3,100 in the other. The engine calls that a break. The panel underneath gives the reason.</sub>

# Michael Vaysman

**Senior C# / .NET engineer · financial systems · agentic AI engineering**

Seventeen years of trading, risk and P&L systems at Balyasny, Alphadyne, Ellington, Avenue Capital, Western Asset, Société Générale and Merrill Lynch, in C#, .NET, WPF, SQL Server and Excel-DNA.

I am building a platform for turning what a firm knows about its own data into a reviewed, versioned, testable artifact, and for checking that knowledge deterministically. Today it sits in scripts, spreadsheets and people's heads, or is asked of a model again on every run.

The first demonstrated application is reconciliation: two datasets that record the same trades, cash or positions are compared, and every difference is explained. That engine is public: [RecDiffy.NET](https://github.com/m-vaysman/recdiffy.net). [Try it in the browser](https://m-vaysman.github.io/recdiffy.net/try/).

## Data Theories as Code

Two systems record the same activity, and each writes it its own way. The rules that relate the two are a theory about the data: how each file is read, which rows describe the same thing, and how closely their values must agree. By analogy with Infrastructure as Code and Policy as Code, I write that theory as a declarative JSON file, called a profile, and treat it as source.

**A profile is a theory. Running it is an experiment.**

- **Agents propose.** A model investigates two datasets and writes its hypotheses as rules in a profile.
- **A deterministic engine tests.** The same rows, profile and engine version give the same result: what agrees, what was paired and still disagrees, what has no counterpart, and why.
- **A person approves** the profile before anyone relies on it.
- **The profile is the durable artifact.** It can be diffed, reviewed, regression-tested and run in CI, and it does not depend on the model that found it. It refers to rules by name, so the engine can correct a rule without any profile changing.
- **Failures are kept.** A failed prediction or a rejected theory is knowledge about the data.

```mermaid
flowchart TD
    A["Agent investigates two data sources<br/>and proposes rules"] --> P["Profile (declarative JSON)"]
    P -- "trial runs" --> T["Deterministic engine"]
    T -- "evidence" --> A
    P --> H{"Human review<br/>and approval"}
    H -- rejected --> A
    H -- approved --> E["Deterministic engine run"]
    E --> V["Evidence: agreed, breaks,<br/>unmatched, and why"]
    V -- "the theory fails" --> A
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/review-profile-dark.png">
  <img src="assets/review-profile-light.png" alt="A read-only Review profile window. It describes in plain English what the profile does, lists the checks made before approval, and has an Approve this profile button.">
</picture>

<sub>A theory under review in RecMerge Pro. The window restates the profile in plain English. Approving records the SHA-256 of the profile and of both files, so the approval stops holding if any of the three changes. Approving runs nothing.</sub>

**Where this stands.** The engine and the profile language are released. Agents have built profiles without the answer keys, in the experiments below. RecMerge Pro imports, explains and approves a profile. Running an approved profile inside the application is written and not merged: it failed independent verification twice, and the corrected version awaits re-verification. Standing theories that watch incoming data are a design direction and not yet software.

The aim is that a firm stops paying a model to rediscover how its data works, and accumulates its own versioned body of knowledge about that data.

→ [Data Theories as Code in full](docs/data-theories-as-code.md)

## The platform

| Component | Visibility | What it is |
|---|---|---|
| [RecDiffy.NET](https://github.com/m-vaysman/recdiffy.net) | Public | The deterministic engine and the profile language. .NET 8 and 10, on NuGet. |
| RecDiffy.Bulk | Private | Runs the unmodified engine over large inputs by partitioning both files, for profiles it can partition. Its tests check the output byte for byte against a whole-file run. |
| recdiffy.agentic | Private | A command-line harness through which a coding agent builds a profile: read the column headers, validate, run, read a summary of the result, at most ten runs. |
| RecMerge Pro | Private, local only | A Windows desktop application (WPF): compare two files, investigate every difference, review and approve a profile. In development. No AI inside it yet. |
| RecMerge.Pro.Management | Private | Specifications, acceptance criteria, verification records and integration decisions. |

```mermaid
flowchart TD
    APP["RecMerge Pro"] --> W["Engine worker (separate process)"]
    W --> BULK["RecDiffy.Bulk"]
    BULK --> ENG["RecDiffy.NET engine (public)"]
    APP --> ENG
    AG["recdiffy.agentic"] --> ENG
    APP -. planned .-> AG
```

Reconciliation is the first demonstrated application. The [other uses](#where-it-could-apply) the design is meant to reach are hypotheses so far. Private components are described here and are not published.

## What has been measured

Three separate experiments on one question: can an agent that has not seen the answers work out how two datasets relate? They are not one performance claim.

| Experiment | Result | What it does not show |
|---|---|---|
| **Blind profile discovery, round 1.** One agent, 8 synthetic pairs of files, answer keys hidden. | All 8 scored 100%. Two profiles got there by listing record IDs in lookup tables, 640 per file in one case. | The score could not tell a rule from a list of answers. [#547](https://github.com/m-vaysman/recdiffy.net/issues/547) |
| **Round 2.** 10 synthetic pairs, separate generator, builder and auditor agents, such tables forbidden. | 10 of 10, with row pairings identical to the hidden reference. | Every pair was solvable by design. The record is on an open pull request, [#554](https://github.com/m-vaysman/recdiffy.net/pull/554). |
| **A public bank cash benchmark.** 32,048 bank lines. Agents without the answers look for rules on the lines two tuned passes left unmatched. | Correctly matched lines rose from 84.01% to 93.23%, with 99.85% of matches correct, as the agent's script. Restated afterwards as engine runs: 92.39% and 93.42%, by two ways of pairing repeated rows. | One file. The starting passes were tuned against the answers. The engine restatement was not blind and needs a column extracted before the engine reads the file. Record not yet public. |

The third experiment tests the idea most directly. Rules an agent found were restated as engine runs and scored about the same. In that form they can be read, reviewed, versioned and run again without the agent.

→ [The experiments: method, scoring and limits](docs/experiments.md)

## One decision, traced

The engine is functional-first: its stages are pure, its results immutable, and mutation is confined to local builders. That makes it deterministic and checkable. It also holds both files in memory, and one million rows a side took about 18 GB.

The ways out were to port the engine, to change types that are closed once shipped, or to leave the engine alone and feed it pieces. I asked an agent what the large data systems do, since the problem could not be new. Its survey pointed to partitioning by key, as databases have done since the Grace hash join of the early 1980s. From there I proposed cutting the input into batches of a size the engine already handles well, so that the engine stays unchanged and only a wrapper around it is new. My version for unsorted files cut by position, which gives wrong answers. The agent's correction, to route each row by a hash of its key, is the textbook algorithm.

RecDiffy.Bulk is the result. It partitions both inputs by key, runs the unmodified engine on each bucket, and merges. The test is that its output equals a whole-file run byte for byte, which only a deterministic engine makes possible. At one million generated rows a side, under the same settings: 77.6 s and 3.8 GB against 220.1 s and 16.0 GB, with identical output. The first byte-identical million-row run came three days after the limit was measured.

→ [The decision in full, and how the design differs from a textbook Grace hash join](docs/bounded-memory.md)

The same pattern recurs: a decision in this work usually has a counterpart established elsewhere.

| Decision | Established counterpart |
|---|---|
| Pure stages, immutable results, mutation confined | Functional programming, which I first met in Matthias Felleisen's introductory course at Northeastern University |
| Partition by key and run the unchanged engine on each part | The Grace hash join. In record matching, blocking |
| No agent certifies its own work | Separation of duties in financial institutions |
| Hidden answer keys, a protocol written before the run, a held-out half, an agent whose job is to refute | Experimental method |
| A profile is diffed, reviewed and versioned like source | Infrastructure as Code |

## How it is built

The software is written by AI agents under one rule, which financial institutions call **separation of duties**. No agent certifies its own work. A passing test suite is evidence, not permission to merge.

1. **Challenge the code.** Reviewers read the change looking for defects.
2. **Challenge the reviewers.** Skeptic agents try to refute each finding.
3. **Challenge the tests.** Faults are planted in the code on purpose. One that no test catches is a hole in the suite.
4. **Challenge the implementation as a whole.** Another vendor's model, in a separate session on a clean checkout, verifies the result against the specification.

Then I decide whether it is merged.

**One case.** An implementation arrived with 2,150 of 2,150 tests passing. A separate audit of the tests passed the suite and recommended merging. Independent verification then wrote five further tests, each demonstrating a defect the suite had missed, and returned a fail. I rejected the integration. The first correction passed the test audit again and failed verification again. As of 30 November 2026 the corrected feature awaits re-verification and is not merged.

The agents work under written rules that keep a change small enough to check: shipped code is [extended, not edited](https://github.com/m-vaysman/skills-and-prompts/blob/main/skills/extend-not-edit-4/SKILL.md), a specification outranks the code, and nothing is merged without my decision. The rules are also written as one portable skill, [C# seam architecture](skills/csharp-seam-architecture/SKILL.md). Roles are assigned by hand. This is a human-directed process, not an autonomous one.

→ [The method, the roles, the rules and the case in full](docs/engineering-method.md)

## Where it could apply

Hypotheses about where the architecture is useful. Not delivered features, and not evidence of demand.

- **Certifying that a change preserved the economics**, after a system migration or a change of fund administrator.
- **Checking what an agent says it did**, against the bank, ledger or database records.
- **Finding what tolerances hide**: differences that each pass and together form a pattern.
- **Evidence that can be run again**: inputs, approved profile, result and review, packaged for re-execution.

→ [Potential applications](docs/applications.md)

## Background and other work

On trading desks: took over an orphaned $1B total-return swap book, and turned 80,000 lines of front-office code into a maintainable C# add-in. On engineering teams: release pipelines, data warehousing, and the move of a 15-year SVN repository onto Bitbucket and TeamCity, which cut deployment time by 70%.

| Repository | What it is |
|---|---|
| [MarketData.DB](https://github.com/m-vaysman/MarketData.DB) | SQL Server warehouse for prices, quotes, ETF holdings, 13F filings and Treasury curves: range partitioning, clustered columnstore, In-Memory OLTP, a SQL CLR aggregate. |
| [omsloans](https://github.com/m-vaysman/omsloans) | Order management for syndicated loans in WPF and .NET 8, with LLM extraction of agent-bank notices under human review. |
| [options-as-types](https://github.com/m-vaysman/options-as-types) | Black-Scholes with every symbol as its own C# type, so that swapping volatility for the rate does not compile. [Writeup](https://m-vaysman.github.io/options-as-types/) |

---

Fairfield, CT · [mvaysman@pm.me](mailto:mvaysman@pm.me)
