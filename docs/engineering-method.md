# How the software is built

[← Profile](../README.md)

RecMerge Pro is written by AI agents that I direct. This page describes the method as it is practised, one case in which it stopped a merge, and the rules the agents work under.

The method is human-directed. I set the product direction and the architectural constraints, I choose between designs, and I decide what is merged. No part of it runs unattended.

## The principle: separation of duties

A bank does not let the trader who books a trade also confirm it, value it and settle it. The control does not depend on trusting any one person. It depends on duties being held by different people, each able to contradict the others.

Applied to agents: **no agent has sole authority to certify its own work.** The session that wrote the code may test it and review it, and those results are evidence. They are not acceptance.

## Four levels of challenge

| Level | Who challenges | What is challenged | What it catches |
|---|---|---|---|
| 1. The code | Adversarial reviewers | The change | Defects a reader can find |
| 2. The reviewers | Skeptic agents | Each finding | False findings, before they cost a correction round |
| 3. The tests | Mutation testers and a separate test audit | The suite | Tests that pass whether or not the code is right |
| 4. The whole implementation | An independent verifier | The result, against the specification | What the implementing session and its tests share as a blind spot |

Mutation testing means planting a fault in the code on purpose and checking that some test fails. A fault that survives shows a hole in the suite.

Each level exists because the one before it can be wrong. Reviewers raise findings that are not defects. A suite can be green and prove little. Reviewers and tests produced in the session that wrote the code inherit that session's reading of the specification.

Level 2 leaves a count. On one feature, skeptics confirmed 30 of 37 findings. On another, 18 of 21. The rest were dropped. Nothing re-examines a dropped finding, so a skeptic's mistake is caught only if level 4 finds the same defect.

## The workflow

```mermaid
flowchart TD
    SPEC["Specification and acceptance criteria<br/>(human)"] --> INV["Read-only investigation"]
    INV --> DES["Competing designs"]
    DES --> PICK{"Human chooses"}
    PICK --> IMP["Implementation on an isolated branch"]
    IMP --> REV["1. Adversarial review"]
    REV --> SK["2. Skeptics try to refute each finding"]
    SK -- "confirmed findings" --> IMP
    SK --> MUT["3. Planted faults and a separate test audit"]
    MUT -- "a fault survives" --> IMP
    MUT --> VER["4. Independent verification:<br/>other vendor, separate session"]
    VER -- "verdict and evidence" --> GATE{"Human decides<br/>the merge"}
    GATE -- rejected --> FIX["Correction"]
    FIX --> REV
    GATE -- accepted --> DONE["Merged"]
```

| Step | What happens | Standing |
|---|---|---|
| Specification | Each piece of work is an issue with explicit "done when" criteria. | Written process |
| Orchestration | Inside a session, a scripted workflow splits the task, delegates to sub-agents, collects their reports and raises conflicts. | Practised |
| Investigation | Read-only agents establish the facts about the existing code before anything is designed. | Practised |
| Design | Several designs are produced for the same problem, and I choose one. For the profile review screen there were three layouts. | Practised |
| Implementation | Against the approved specification, on an isolated branch or worktree. Test writers work in their own worktrees. | Practised |
| Review and refutation | Reviewers look for defects. Skeptics try to refute each finding. | Practised |
| Mutation testing | Faults are chosen individually and planted in the new code. Each must be caught by a test. | Practised |
| Independent verification | Outside the implementing session, on a clean checkout, by another vendor's model. | Practised. Required in the issue checklist. |
| Merge | Nothing is merged without my decision. | Written process |

"Practised" means there are recorded instances and no standing document that requires the step. The steps are set in each brief and each issue's checklist.

### Which models

The assignments below are from the record of the features built so far. They are examples, not a fixed mapping.

| Duty | Model, in the recorded cases |
|---|---|
| Design studies | Claude Fable |
| Implementation, with in-session reviewers, skeptics and mutation testers | Claude Opus |
| Correction after a rejection | Claude Sonnet |
| Test audit | A model from another vendor, in a separate tool |
| Independent implementation verification | OpenAI Codex |

Models are switched by hand and briefs are written by hand. Automated routing of work between models is not built.

## One case: why 2,150 passing tests were not enough

The figures in this section are from the project's private engineering record. They are reported as recorded and have not been reproduced by anyone outside the project.

The feature runs an approved profile in the application and chooses the engine for it explicitly. Two checks appear below, and they are different. The **test audit** (level 3) asks whether the tests would catch a defective implementation. **Verification** (level 4) asks whether the implementation is right.

1. **Delivered.** The implementing session reported 2,150 of 2,150 tests passing, none skipped. Its own five reviewers had raised findings, skeptics had confirmed 24, and it had run three rounds of planted faults.
2. **Test audit: pass.** A separate tool, on another vendor's model, planted its own faults. Fifteen were caught and two real ones survived. It judged the suite adequate overall and recommended merging.
3. **Verification: fail.** A different vendor's model, in its own session on a clean checkout, built the same commit and saw all 2,150 tests pass. It then wrote five further tests. Each was isolated, and each demonstrated a defect the suite had missed. Its verdict was to reject the integration.
4. **Rejected.** I rejected the integration. The feature stayed open.
5. **First correction.** The suite grew to 2,313 tests. The test audit passed it again. Verification failed it again: one class of defect was still present.
6. **Second correction.** 2,498 tests. The correcting session planted 49 faults in two sets. 46 were detected at once. The three survivors exposed gaps in its own tests. The gaps were closed, and all 49 were then detected.
7. **Further rounds.** More protections were added, and an independent audit of the latest ones planted 21 faults and found no survivors. Further defects found during this work remain open.
8. **Status on 30 November 2026.** Not merged. The corrected feature awaits independent re-verification, and it is held.

What the sequence shows:

- **The two checks gave different answers.** The test audit passed twice. Verification failed twice.
- **The suite was green while five defects were present.**
- **Mutation testing has limits.** The 49 faults were chosen by the session that wrote the fix. Catching them shows the tests are sensitive to those faults. It does not show the implementation is correct, and it is not independent.
- **The decision is separate from the evidence.** At step 2 the recorded recommendation was to merge.

## Public traces of the same method

RecMerge Pro's record is private. The same way of working is visible in the public engine repository:

- Three models implemented one task in three pull requests. One was merged and two were closed: [#358](https://github.com/m-vaysman/recdiffy.net/pull/358), [#359](https://github.com/m-vaysman/recdiffy.net/pull/359), [#360](https://github.com/m-vaysman/recdiffy.net/pull/360).
- Mutation testing runs nightly, and [the report](https://m-vaysman.github.io/recdiffy.net/mutation/) is published: [PR #488](https://github.com/m-vaysman/recdiffy.net/pull/488).
- Adversarial sweeps were kept as standing tests: [PR #176](https://github.com/m-vaysman/recdiffy.net/pull/176).
- The guardrails written after a run of related defects: [issue #331](https://github.com/m-vaysman/recdiffy.net/issues/331).
- The agent instructions, including "Don't merge your own PR": [AGENTS.md](https://github.com/m-vaysman/recdiffy.net/blob/main/AGENTS.md).

## Rules the agents work under

An agent given a task will usually take the shortest path to a passing test, and the shortest path often runs through code that already works. These rules narrow where a change may land, so that a reviewer, human or agent, has less to check.

### Extend, not edit

Code on `main` is closed. Every ticket is EXTEND unless it says CHANGE and names the types.

- **EXTEND.** New behaviour goes in a new file: a new implementation of an existing interface, a wrapper, or an existing registration. The closed file does not appear in the diff.
- **CHANGE.** Only the named types may be edited, and only as the ticket requires. The agent first states in one sentence why no usable seam exists. A seam is an existing place where new behaviour can be attached without editing the old: an interface, a registration, a factory.
- **Green clay.** A type that exists only on the feature branch may be reshaped. Once it reaches `main` it is closed.
- **"The seam is missing."** If the behaviour cannot be added through an existing seam, the agent says this and stops. It does not make one.
- **"While I am here."** Banned. A change the ticket does not require does not belong in the diff.

The rule is checkable from the shape of the diff. If a closed file appears in an EXTEND change, the change has failed, and no judgment is needed to see it.

Public: the [skill](https://github.com/m-vaysman/skills-and-prompts/blob/main/skills/extend-not-edit-4/SKILL.md), [earlier versions](https://github.com/m-vaysman/skills-and-prompts/tree/main/skills), and [the case that led to it](https://m-vaysman.github.io/skills-and-prompts/the-model-will-open-the-class/).

### Replace and repoint

A defect in a shipped rule is not patched in place. A new implementation is written in a new file and registered under the same name, and the old type is marked obsolete. Profiles refer to rules by name, so every profile gets the fix and no profile is edited.

This is what makes a profile durable. The theory names its rules, and the engine can correct a rule without touching the theory.

### Functional C# first

Pure transformations, immutable data, explicit state transitions, side effects at the edges. For agent-written code the reason is practical. A pure function can be checked by a second agent from its inputs and outputs, and a deterministic core can be tested by properties.

### The specification outranks the code

Documentation follows the code. A specification does not. Where the code and a specification disagree, the agent stops and reports the mismatch and does not quietly change either.

### Tests are written apart from the code they test

New tests go in new files. A test agent that finds a defect reports it with a failing test and does not fix the shipped code in the same change.

All of these are in the engine's public agent instructions, linked above.

### The rules as one portable skill

On 2 December 2026 the rules above were consolidated into a single skill that does not depend on any one repository: [C# seam architecture](../skills/csharp-seam-architecture/SKILL.md), with [reference examples](../skills/csharp-seam-architecture/examples.md). It is new. No recorded work has been done under it yet, and where a repository's own instructions differ, the skill says the repository wins.

What it adds to the rules above:

- **Four kinds of ticket.** DEFECT, EXTEND, CHANGE and CONSOLIDATE. A defect in shipped code may be repaired in place, but not on the implementer's word: the pull request must record the observed behaviour, authoritative evidence of the intended behaviour, a reproduction, and the smallest scope of change. This differs from the engine's rule, which repairs a shipped rule by replacing it.
- **Two phases.** An architect agent delivers a skeleton with no business logic: immutable data definitions, narrow interfaces with one-line purpose statements, stubs that throw, failing acceptance tests, and a table that assigns each implementer its files. Implementers then fill in logic and may edit only those files. The data-first order follows Felleisen's design recipe.
- **Three tiers of test.** Implementers own unit tests, may change a regression test only with a stated old-to-new justification, and may not touch acceptance or contract tests.
- **A way to stop.** An implementer who cannot meet a contract cleanly returns `CONTRACT_BLOCKED` with the exact symbol and the smallest contract change needed, and edits nothing.
- **Illegal states made unrepresentable.** Mutually exclusive states are closed record hierarchies with an exhaustive `Match`, so that adding a case breaks compilation at every caller.

The skill states its own limit: prompt rules deter drift, and hard enforcement, meaning write-set checks and held-back acceptance tests, has to run outside the implementer's control.

### What the rules do not do

A written rule does not guarantee compliance. An agent can still open a closed class. The rules make that visible in the diff and name it as a failure, and the levels of challenge above are what catch it.
