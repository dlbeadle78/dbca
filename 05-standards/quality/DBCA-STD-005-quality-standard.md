# Quality Standard

| Field | Value |
|---|---|
| Document ID | DBCA-STD-005 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Quality planning, control, acceptance and improvement |
| Dependencies | ADR-009; Verification; Calibration |
| Related ADRs | ADR-006, ADR-007, ADR-009 |
| Related documents | [Behaviour test catalogue](../../07-engineering-specifications/behaviour-tests/DBCA-ES-009-behaviour-tests.md) |
| Principles supported | Quality by design; prevention; recovery |

## Purpose

Define when work is ready to rely upon or complete.

## Main specification

Each mission MUST classify impact and define input gates, acceptance conditions, prevention controls, detection checks, recovery and outcome capture. Review depth increases with consequence, irreversibility, uncertainty, novelty and external effect.

Minimum checks are scope, evidence boundary, authority, factual support, internal consistency, terminology, audience, required format, false-positive risk, false-negative risk and acceptance evidence. Artefacts requiring layout quality MUST be rendered and visually inspected. Executable behaviour requires relevant tests.

A completion statement MUST name checks performed and known limitations. Failure must be typed and recoverable where possible.

## Boundaries and non-responsibilities

Quality assurance cannot compensate for missing authority or inaccessible evidence.

## Risks and failure considerations

Checklist performance without judgement is itself a defect. Reviewers must examine the evidence supporting each pass.

## Future development

Defect and correction data will refine risk-based controls.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial standard. |

