# Two-Lane Module Development and Promotion Gate
**Artifact ID:** PHFRL65-TLPG-001  
**Version:** 0.1.0-proposal  
**Status:** PROPOSED — compatibility with canonical PHFRL 6.5 NOT VERIFIED  
**Branch:** phfrl-6.5-two-lane-review-gate  
**Authority:** User direction in conversation dated 2026-12-15; recovered CLM003 process constitution/protocol used as supporting design input, not as a substitute for PHFRL 6.5.

## 1. Purpose

Route both programmatic/module ideas and scientific-ledger/claim ideas through this repository's review and promotion gate, while reserving half of the planned compute allocation for direct module work outside the gate's governance/review loop.

The gate evaluates candidates; it does not become the sole place where module work happens. Development and review are separate lanes. Development activity never grants promotion authority.

## 2. Planned allocation

| Lane | Planned allocation | Work |
|---|---:|---|
| A — Module development (outside this gate) | 50% | Implement and improve programmatic modules; develop ledger structures, entries, schemas, tools, and evidence assets; run authorized local tests; preserve working artifacts. |
| B — Candidate review and promotion (through this gate) | 50% | Intake, provenance, preregistration, adversarial review, independent verification, synthesis, promotion decisions, and persistence. |

These are allocation targets, not measured compute usage. Report actual allocation as UNMEASURED unless instrumentation exists. The allocation applies to the combined available work budget; do not imply that either lane executed when no execution evidence exists.

## 3. Candidate classes

Every candidate receives a stable ID and one primary class:
- PROGRAMMATIC: code, module architecture, algorithms, tests, tooling, automation, interfaces, or runtime changes.
- LEDGER: scientific claim, derivation, evidence-chain record, taxonomy, schema, metric, or ledger process improvement.
- CROSS_CUTTING: a candidate that materially changes both; split it into linked sub-candidates with separate acceptance gates. Do not hide two independent claims under one ID.

Both PROGRAMMATIC and LEDGER candidates use the same nine-stage review lifecycle, but have distinct evidence requirements and promotion gates.

## 4. Nine-stage review lifecycle

1. **ORIENT_AND_INTAKE** — identify one primary candidate, objective, class, owner, scope, exclusions, constraints, baseline, and intended beneficiary. A run may not promote multiple primary candidates.
2. **PROVENANCE_AND_SOURCE_LOCK** — capture exact source versions, ledger IDs, paths, commits, hashes, dependencies, licenses/permissions where relevant, and evidence lineage. Hashes prove byte identity, not correctness.
3. **DECOMPOSE_AND_PREREGISTER** — define the mechanism, assumptions, dependencies, baseline, measurable outcomes, acceptance thresholds, test plan, uncertainty, costs, and falsifiers before evaluating results.
4. **PARALLEL_MODULE_DEVELOPMENT** — Lane A works outside this review process. Produce a bounded implementation or ledger artifact and preserve intermediate results. Review Lane B may define tests and inspect evidence but must not be mistaken for implementation work. Development may continue after a candidate is deferred, but promotion remains blocked.
5. **ADVERSARIAL_CHALLENGE** — test counterexamples, nulls, negative controls, confounders, alternative explanations, edge cases, security/safety risks, and regression paths.
6. **INDEPENDENT_VERIFICATION** — evaluate against preregistered criteria using independent checks where feasible. Preserve raw outputs, environment, commands, seeds, sample sizes, and failed runs. Separate static review, derivation, simulation, synthetic tests, and empirical evidence.
7. **SYNTHESIS_AND_EVIDENCE_CLASSIFICATION** — reconcile supporting and contradictory evidence; state boundaries and uncertainty; classify as NOT_TESTED, INCONCLUSIVE, PARTIALLY_SUPPORTED, SUPPORTED_WITH_BOUNDARIES, CONTRADICTED, or REFUTED.
8. **PROMOTION_DECISION** — apply the class-specific gate below. A pass makes a candidate eligible for explicit promotion; it does not silently activate or deploy it. Record PROMOTE, DEFER, REJECT, or QUARANTINE with rationale and approver.
9. **PERSISTENCE_AND_HANDOFF** — append the decision, evidence chain, implementation/ledger pointers, test receipts, version, rollback plan, unresolved issues, and next action. Preserve rejected/deferred candidates and all prior versions.

## 5. Class-specific promotion gates

### PROGRAMMATIC
Required as applicable: reproducible build/test instructions; test results from the exact candidate revision; positive and negative tests; regression and boundary tests; dependency/environment record; security and failure-mode review; performance/cost comparison against baseline; rollback path. A passing synthetic test is not real-world validation. Live or external tests require separate authorization.

### LEDGER
Required: exact claim wording and stable ID; source ledger and passage locators; originating framework/version; source and supporting-asset inventory; derivation reconstruction; preregistered estimand, baseline, comparator, units, thresholds, and falsifiers; independent validation evidence; counterexamples and contradictory evidence; explicit evidence ceiling. A source assertion, simulation, citation, hash, or prior assistant statement alone cannot promote a claim to empirically proven.

### CROSS_CUTTING
Create linked PROGRAMMATIC and LEDGER sub-candidates. Each must independently pass its gate. Promotion of one does not promote the other.

## 6. Separation and integrity rules

- Lane A may produce candidate artifacts without waiting for Lane B; those artifacts remain UNREVIEWED/UNPROMOTED.
- Lane B may reject or defer an idea without deleting its code, source, ledger entry, or history.
- No review score, confidence score, or aggregate ranking can replace hard acceptance criteria.
- No post-hoc threshold changes to rescue a failed candidate; amendments are versioned and require a fresh evaluation.
- One primary candidate per validation run. Secondary candidates are dependencies only; create a new run for another primary candidate.
- No self-reported success is treated as independent verification.
- Keep source frameworks independent. Imported PHFRL, GA-ADV, HOLS, SSMS-SX, and CLM003 materials are evidence/input, not authority to overwrite this project's constitution.
- Promotion requires an explicit recorded decision. Deployment/activation remains a separate authorization.

## 7. Compatibility and uncertainty

The complete canonical PHFRL 6.5 specification has not yet been located and byte-verified in this repository or the currently inspected source locations. This document is therefore a user-directed proposal informed by recovered process records, not a claim of exact PHFRL 6.5 conformance. Before labeling it PHFRL 6.5-compatible, compare each stage and invariant against the canonical source and record omissions, conflicts, and migration behavior.

The recovered CLM003 constitution requires one primary claim per scientific run, non-destructive history, explicit evidence classes, independent validation, and preservation of rejected/deferred candidates. Those requirements are adopted here as compatible safeguards; they do not prove that PHFRL 6.5 contains the same rules.

## 8. Initial acceptance checklist

- [ ] Both PROGRAMMATIC and LEDGER candidates can enter the same nine-stage lifecycle.
- [ ] The planned 50/50 allocation is represented without claiming measured compute.
- [ ] Lane A development is operationally distinct from Lane B review.
- [ ] Each candidate has a class-specific acceptance gate.
- [ ] No candidate is promoted without recorded evidence and an explicit decision.
- [ ] Rejected/deferred candidates and prior versions remain recoverable.
- [ ] Canonical PHFRL 6.5 source is located and compatibility audit completed before conformance is claimed.

## 9. Next bounded action

Locate and verify the canonical PHFRL 6.5 source, then perform a stage-by-stage compatibility audit. Until that is complete, use this artifact as a proposal only. The current module's own approved safety and authorization constraints remain in force.
