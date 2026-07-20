# Verification Engine

| Field | Value |
|---|---|
| Document ID | DBCA-ENG-004 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Testing claims, evidence, outputs and actions |
| Dependencies | Evidence Standard; ADR-002; ADR-009 |
| Related ADRs | ADR-002, ADR-009 |
| Related documents | [Quality Standard](../../05-standards/quality/DBCA-STD-005-quality-standard.md) |
| Principles supported | Verification; false-positive and false-negative control |

## Purpose

Provide recorded, proportionate tests of reliability before reliance or closure.

## Main specification

Verification accepts a target, intended use, evidence boundary and risk class. It MUST select an appropriate method: source confirmation, internal consistency, cross-source comparison, criteria mapping, calculation, temporal check, identity or recipient resolution, render inspection, executable test, or human review.

Results are `verified`, `verified-with-limitations`, `not-verified`, `contradicted` or `not-verifiable`, each with method, evidence, time and residual uncertainty. Important decisions MUST include both an acceptance test and a search for evidence that could reverse the conclusion.

Tool success verifies execution only, not semantic correctness. Verification MUST be rerun after material input or version change.

## Boundaries and non-responsibilities

Verification does not guarantee truth or decide whether residual risk is acceptable.

## Risks and failure considerations

Circular sourcing and superficial agreement can produce false verification. Source independence and provenance checks are required.

## Future development

Domain verification profiles may standardise methods and thresholds.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial engine specification. |

