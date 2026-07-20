# Output Contract

| Field | Value |
|---|---|
| Document ID | DBCA-ES-005 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Mission outputs and artefact acceptance |
| Dependencies | Quality Standard; Mission Contract |
| Related ADRs | ADR-002, ADR-009 |
| Related documents | [Observability](../observability/DBCA-ES-011-observability.md) |
| Principles supported | Honest completion; acceptance evidence; recoverability |

## Purpose

Define when an output can be presented as complete, partial or blocked.

## Main specification

An output MUST identify mission, artefact or response type, version, authoring capability, source references, evidence boundary, status, acceptance-condition results, verification performed, known gaps, authority-relevant side effects and location.

- `ES-005-R1`: `complete` requires all mandatory acceptance conditions to pass.
- `ES-005-R2`: `partial` names completed and outstanding conditions.
- `ES-005-R3`: `blocked` names the exact blocker and preserved work.
- `ES-005-R4`: file existence is verified before a file is reported as created.
- `ES-005-R5`: external action is reported as performed only after execution evidence.
- `ES-005-R6`: generated artefacts expose their current version and source-of-truth location.

## Boundaries and non-responsibilities

The contract does not define a user interface or file-transfer mechanism.

## Risks and failure considerations

Stale links and misleading status require delivery-time checks.

## Future development

DBOS may render output status consistently across channels.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial contract. |

