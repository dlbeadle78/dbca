# Temporal Architecture

| Field | Value |
|---|---|
| Document ID | DBCA-ARC-009 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Time, sequence, validity and change |
| Dependencies | World Model; Object Model |
| Related ADRs | ADR-001, ADR-002, ADR-004 |
| Related documents | [Calibration Engine](../../03-core-engines/calibration/DBCA-ENG-009-calibration-engine.md) |
| Principles supported | Temporal truth; version awareness; traceability |

## Purpose

Prevent old, future or superseded information from being treated as current fact.

## Main specification

DBCA distinguishes event time, effective time, recorded time, verified time and expiry time. Material assertions MUST state applicable temporal meaning. A current view is derived at a stated `as-of` time and MUST preserve historical versions.

Future commitments, plans and deadlines are not current states. Relative time expressions MUST resolve against an explicit date and timezone. Current or unstable external facts require verification proportionate to likelihood and impact of change.

Late-arriving evidence MUST trigger impact analysis on decisions whose validity interval overlaps it.

## Boundaries and non-responsibilities

The architecture does not define a calendar integration or scheduling implementation.

## Risks and failure considerations

Timezone ambiguity, silent expiry and retroactive overwrite are prohibited. Unknown time reduces confidence and may block reliance.

## Future development

Domain profiles may define standard validity windows for specific evidence types.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

