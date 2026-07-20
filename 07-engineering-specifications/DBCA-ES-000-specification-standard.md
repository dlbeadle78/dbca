# Engineering Specification Standard

| Field | Value |
|---|---|
| Document ID | DBCA-ES-000 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | All DBCA engineering specifications |
| Dependencies | STD-009; ADR-007 |
| Related ADRs | ADR-006, ADR-007, ADR-009, ADR-010 |
| Related documents | [Document template](../10-templates/document-template.md) |
| Principles supported | Contract driven; testable; implementation independent |

## Purpose

Define the minimum content and interpretation of a DBCA engineering specification.

## Main specification

A specification MUST contain responsibility, non-responsibilities, dependencies, canonical inputs and outputs, preconditions, postconditions, invariants, states or lifecycle, error taxonomy, recovery, observability, security and privacy considerations, versioning and behaviour tests.

Normative terms are MUST, SHOULD and MAY. Requirements receive stable identifiers in the form `[document-ID]-R[number]`. Tests MUST trace to one or more requirements. An implementation conforms only when all applicable MUST requirements pass or an explicitly approved exception exists outside constitutional controls.

Contracts describe semantics, not classes or transport. Examples are non-normative unless labelled as tests. A breaking semantic change requires major-version increment, impact analysis and trust revalidation for affected capabilities.

## Boundaries and non-responsibilities

Specifications must not include executable application code, live prompts, secrets or vendor lock-in.

## Risks and failure considerations

Ambiguous words such as “appropriate” require stated decision factors. Excess detail that dictates an implementation violates separation.

## Future development

Machine-readable contract mirrors may be generated from the approved human-readable source.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial standard. |

