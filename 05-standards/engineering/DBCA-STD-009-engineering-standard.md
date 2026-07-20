# Engineering Standard

| Field | Value |
|---|---|
| Document ID | DBCA-STD-009 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | DBCA specification and DBOS conformance engineering |
| Dependencies | Engineering Principles; ADR-007; ADR-010 |
| Related ADRs | ADR-006, ADR-007, ADR-009, ADR-010 |
| Related documents | [ES-000](../../07-engineering-specifications/DBCA-ES-000-specification-standard.md) |
| Principles supported | Contract driven; implementation independent; observable |

## Purpose

Set mandatory engineering qualities without choosing a technology stack.

## Main specification

Specifications MUST define responsibilities, dependencies, inputs, outputs, preconditions, postconditions, invariants, state, failures, recovery, observability, security and behaviour tests. Interfaces MUST use canonical objects and stable versioning. Breaking contract changes require impact analysis and a major version.

DBOS MUST declare the DBCA version it conforms to and MUST not silently weaken constitutional controls. Secrets, personal data, implementation code and live application prompts do not belong in DBCA. Side effects must be explicit, authorised, idempotent where feasible and auditable.

Every failure path SHOULD preserve evidence and recoverability. Tests MUST cover normal, boundary, negative, stale-evidence, insufficient-authority and changed-capability cases.

## Boundaries and non-responsibilities

The standard does not prescribe languages, vendors, hosting or repository platform.

## Risks and failure considerations

Passing tests can still miss contract gaps. Traceability and impact review remain required.

## Future development

DBOS may automate conformance checks against machine-readable mirrors.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial standard. |

