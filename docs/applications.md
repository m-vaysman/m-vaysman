# Potential applications

[← Profile](../README.md)

Reconciliation is the application that has been demonstrated. The architecture underneath is more general: a theory about how datasets relate, a deterministic test of it, and a record of the outcome.

Everything on this page is a hypothesis about where that is useful. None of it is a delivered capability unless the text says so, and none of it is evidence of customer demand.

## Proving that a change preserved the economics

**Migration and cutover certification.** A firm moves from one order, portfolio or accounting system to another, or changes fund administrator. The question on cutover day is whether positions, accruals, fees and balances survived. A profile states what "the same" means for each pair of extracts. The run produces the evidence a reviewer or auditor would ask for, and it can be run again after each rehearsal. A plausible first commercial application.

**Private-credit and fund operations.** Trustee and servicer tie-outs, waterfall verification and middle-office controls are the same problem at a smaller scale: two parties' records of one deal, compared under stated rules.

## Checking what was claimed

**A proof layer for AI agents.** An autonomous finance or operations agent reports that it posted the entries, matched the payments or cleared the queue. A profile tests that report against the ERP, bank or database records it was supposed to change. The agent that did the work is not the one that certifies it. This is the same separation of duties used to [build the software](engineering-method.md).

**Red-team profile auditing.** Given an approved profile, construct the smallest counterexample that would let a genuine economic error pass as Exact or WithinTolerance, then demonstrate it by running the engine. A profile that survives is stronger. One that does not is corrected before it is relied on.

**Independent-evidence auditing.** Two systems that agree are not two witnesses if both copy the same upstream source. The task is to tell genuine corroboration from apparent agreement, and to say when another independent source is needed before a conclusion can stand.

## Finding what tolerances hide

**Contract-to-cash leakage and silent drift.** A conventional tolerance asks whether each difference is small. It does not ask whether the small differences share a direction. Vendor overbilling, missed rebates and accumulated rounding can each sit inside tolerance, row by row. A theory can state the pattern and test for it.

## Evidence that can be run again

**Replayable audit evidence.** Package the input hashes, the approved profile, the result and the review, so that a later reader re-executes the run and does not have to take it on trust. The engine is already deterministic, and RecMerge Pro already binds an approval to the SHA-256 of the profile and of both files. Signed evidence bundles and byte-exact replay are to be investigated.

**A local workbench for sensitive files.** Diligence in an acquisition or a quality-of-earnings review works on data-room files that should not leave the machine. RecMerge Pro runs locally, and the current build contains no network code of its own. That has been checked in the source and has not been confirmed by capturing network traffic, and the planned AI features would send data off the machine only with the user's agreement. Air-gapped operation is therefore a direction, not a claim.

**Evidence procurement.** When two theories both fit the data on hand, identify the smallest additional authorized observation or source that would decide between them.

**Institutional memory.** Keep the approved theories, failed predictions, counterexamples, evidence and decisions as a versioned body of knowledge that the firm owns. This is the purpose of [Data Theories as Code](data-theories-as-code.md).
