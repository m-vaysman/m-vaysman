# Data Theories as Code

[← Profile](../README.md)

An architectural approach I am developing. The name is by analogy with Infrastructure as Code and Policy as Code: something that was tacit becomes a file that is versioned, reviewed and tested.

## The problem

A firm's systems describe the same reality in different ways. The order system and the broker both record a trade. The ledger and the bank both record a payment. They differ in identifiers, formats, granularity and timing, and somebody has to know how one maps to the other.

That knowledge usually lives in three places: a script, a spreadsheet, or a person. A fourth place has appeared recently, which is a language model asked to work it out again on each run. None of the four can be reviewed like source, and none says what was tried and found wrong.

## The premise

The rules that relate two datasets are a **theory**. They make predictions: these rows are the same trade, these amounts agree to the cent, nothing on this side lacks a counterpart. A theory can be wrong, and the data can show it.

**A profile is a theory. Running it is an experiment.**

This is where the analogy with Infrastructure as Code stops. An infrastructure file prescribes a state, and the tooling makes it so. A data theory describes a state that already exists, and the tooling reports whether the description holds for this run.

## What a profile is

Reconciliation products have long kept matching rules as configuration. What is developed here is the treatment of that configuration: written or proposed by an agent, held in version control, tested by a deterministic engine, and approved against a hash of its exact contents.

A profile is a declarative JSON document. It names the fields, says how each file is read and normalized into those fields, how rows are paired, and how closely each value must agree. It refers to rules by name and contains no code.

A fragment, from the engine's public [profile examples](https://github.com/m-vaysman/recdiffy.net/blob/main/RecDiffy.NET/docs/PROFILE-EXAMPLES.md): a ledger and a bank statement that write dates differently.

```json
{
  "fields": [
    { "name": "Invoice", "type": "Symbol", "role": "Key" },
    { "name": "Amount", "type": "Decimal", "scale": 2, "role": "Economic" },
    { "name": "DueDate", "type": "Date", "role": "Economic" }
  ],
  "normalization": {
    "left":  { "parse": [ { "rule": "date.parse", "from": "Due",   "to": "DueDate", "formats": ["yyyy-MM-dd"] } ] },
    "right": { "parse": [ { "rule": "date.parse", "from": "DueOn", "to": "DueDate", "formats": ["MM/dd/yyyy"] } ] }
  }
}
```

Every profile on that page is read by a test, run, and compared with the output printed beside it. A change to the engine that alters a result fails the test before it makes the page wrong.

## What a run returns

The engine keeps two questions apart. Matching asks which rows belong together. Comparison asks whether their values agree. A matched row can still be a break, and the screenshot on the profile page shows one: a trade paired on its ID whose quantity differs by 100.

Each entry in a result carries its reason: which pass paired it, on what key, which field failed, and against what tolerance. Rows that a rule could not read are set aside and reported, not matched.

The engine is deterministic. The same rows in any order, with the same profile and engine version, give the same result.

## Division of labour

| Who | Does | Does not |
|---|---|---|
| The agent | Investigates the data, forms hypotheses, writes rules, reads the evidence, revises | Decide what is true. Certify its own profile. |
| The engine | Evaluates the rules and returns the same evidence every time | Guess. Interpret. Tolerate what the profile does not say. |
| The person | Reviews the theory and the evidence, and approves or rejects | Reverse-engineer a script to find out what was assumed |

The profile is the durable artifact. Because it is a file and not a script an agent wrote for one run, it can be:

- **diffed and peer-reviewed**, like a YAML workflow definition;
- **regression-tested**, by keeping the rows and the expected result beside it;
- **run in CI**. The engine's public repository reconciles public FINRA and US Treasury data [on a schedule](https://m-vaysman.github.io/recdiffy.net/) and publishes the result;
- **used without the model that found it**.

A script can also be reproducible. The difference is that a profile is declarative and inspectable: a reviewer reads what is claimed and does not have to trace how it is computed.

## What counts as evidence

Three cautions shape the design.

- **A clean result is not proof.** A theory that reconciles everything may be right, or may have been fitted to this file. [One experiment](experiments.md#round-1-a-perfect-score-from-a-lookup-table) produced exactly that.
- **Agreement is not correctness.** Two systems that agree may both be wrong in the same way.
- **Corroboration needs independent witnesses.** Two systems fed by the same upstream source are one witness that appears twice.

Failed predictions, counterexamples and rejected theories are kept. They say what the data is not, and they stop the same wrong theory being proposed again.

## The lifecycle

```mermaid
flowchart TD
    S["Two data sources"] --> A["Agent investigates and proposes rules"]
    A --> P["Profile (declarative JSON)"]
    P -- "trial runs" --> T["Deterministic engine"]
    T -- "evidence" --> A
    P --> G["Version control and review"]
    G --> H{"Human approval"}
    H -- rejected --> A
    H -- approved --> E["Deterministic engine run"]
    E --> V["Evidence: agreed, breaks, unmatched, and why"]
    V -- "the theory fails" --> A
```

While it works, the agent runs the engine many times on its own drafts. The human sees the profile after that. The pieces of this loop exist today in separate places, and they are not yet one product:

| Step | State on 30 November 2026 |
|---|---|
| Engine and profile language | Released. [RecDiffy.NET](https://github.com/m-vaysman/recdiffy.net), public. |
| An agent proposing a profile | Demonstrated in experiments with coding agents working through a restricted harness. See [the experiments](experiments.md). |
| Review and approval | Built in RecMerge Pro. The review restates the profile in plain English, and the approval is bound to a hash of the profile and of both files. |
| Running an approved profile in the application | Written, and not merged. It failed independent verification twice, and the corrected version awaits re-verification. See [the case](engineering-method.md#one-case-why-2150-passing-tests-were-not-enough). |
| An agent inside the application | Not built. Planned for a later milestone. |
| Profiles validated in CI | In the engine's own repository, for its examples and for the public-data demonstration. Not yet a product feature. |

## The proposed laboratory

The direction is a local laboratory in which theories stand and data arrives. Nothing in this section is built.

```mermaid
flowchart TD
    D["Incoming data"] --> W["Standing theories run"]
    W -- "predictions hold" --> R["Evidence recorded"]
    W -- "a prediction fails" --> I["Agents investigate<br/>competing explanations"]
    I --> X["Each explanation is tested<br/>by the deterministic engine"]
    X --> H{"Human examines the evidence"}
    H -- "revision approved" --> T["Theory revised, new version"]
    H -- "rejected" --> K["Recorded: tried and failed"]
    T --> W
    K --> M["Body of knowledge: accepted theories,<br/>failed predictions, counterexamples, decisions"]
    T --> M
    R --> M
```

When a prediction fails there are several possible reasons: the data is wrong, the theory was always wrong, or the systems changed. Each is an explanation that can be stated as a profile and tested. The person sees the competing explanations and their evidence, and approves a revision or rejects it. What was tried, what failed, what was accepted and what remains unestablished are all kept.

## Why it matters

A firm that asks a model to reconcile its data pays for discovery every time, and owns nothing afterwards. A firm that keeps its theories owns a versioned body of knowledge about its own data: what each feed means, how it relates to the others, where it has been wrong before.

Financial data is the first application, because that is where I have worked. The problem is general: any two systems that describe the same thing.
