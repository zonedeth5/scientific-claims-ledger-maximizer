# TLS-ORTHO-001 — strict hostname-control outcome classification
**Class:** PROGRAMMATIC  
**Status:** INTAKE_ONLY / PROPOSED_ADAPTATION / NOT_TESTED / NOT_PROMOTED  
**Originating module:** `zonedeth5/Lovense-Multi-Game-Companion` — `TASK-POC-TLS-001`
**Originating turn:** Run 2 / Global Cycle 98 / Turn 30 / Stage 2 of 9  
**Source artifact:** `poc/tls-diagnostic/research/ORTHOGONAL-FAIL-SAFE-DEFAULTS-2026-12-15.md`
**Source commit:** `d02aef0bb06fce75d875067d3d76938798d87ab2`

## Candidate
Keep the raw TLS/policy observation separate from the negative-control test's expected outcome. Count the negative hostname control as PASS only when a certificate was presented, strict validation rejected it, and captured `SslPolicyErrors` includes `RemoteCertificateNameMismatch`. A timeout, pre-validation transport failure, protocol failure, missing certificate, or rejection without name-mismatch evidence must not count as a successful negative control.

## Mechanism and expected benefit
Avoids false-positive reporting where a generic connection failure is mistaken for proof that hostname validation is active. This is a proposed classification invariant, not a measured improvement.

## Preregistered evaluation
- Primary metric: negative-control classification correctness across enumerated policy and transport states.
- Required cases: each known non-zero policy flag; combinations; unknown non-zero flags; no certificate; transport failure before callback; explicit hostname mismatch; rejection without mismatch evidence.
- Acceptance: `SslPolicyErrors.None` is the only accepted positive TLS policy state; negative-control PASS requires explicit captured hostname-mismatch evidence; generic failures never count as hostname-control PASS.
- Evidence class: DERIVATION / PROPOSED_TEST_SPECIFICATION.
- Tests: NOT_RUN.
- Windows/.NET behavior: NOT_RUN.
- Promotion: NOT_ELIGIBLE pending test implementation and independent review.

## Stage position
Stage 1 intake only. Next gate action is Stage 2 provenance/source lock, followed by preregistration. Do not treat this intake record as an approval or instruction to implement outside the originating module's approved plan.
