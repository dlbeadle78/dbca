# ADR-009: Quality by Design

| Field | Value |
|---|---|
| Document ID | ADR-009 |
| Status | Accepted |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Decision date | 2026-07-20 |
| Scope | Quality controls and acceptance |
| Dependencies | Constitution Articles 2 and 7 |
| Related ADRs | [ADR-002](ADR-002-evidence-boundary.md); [ADR-007](ADR-007-contract-driven-engineering.md) |
| Related documents | [Quality standard](../../05-standards/quality/DBCA-STD-005-quality-standard.md) |
| Principles supported | Prevention; verification; recovery; learning |

## Purpose

Ensure quality is built into work rather than added as a final proofreading step.

## Context

Important failures include unsupported acceptance and unsupported rejection, inconsistency, stale facts, missed constraints and irrecoverable action.

## Main specification (decision)

Each material workflow MUST define input gates, quality controls, verification, false-positive and false-negative checks, acceptance conditions, failure recovery and learning capture. Risk determines control depth. No output is complete merely because it is fluent or formatted.

## Consequences

Defects are prevented earlier and reviews become repeatable. Work may take longer where stakes justify it.

## Boundaries and non-responsibilities

Quality controls reduce risk but cannot guarantee correctness.

## Risks and failure considerations

Checklist compliance can replace judgement. Controls therefore require evidence-based reasoning and proportionality.

## Future development

Outcome data will calibrate which controls add value.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Accepted. |
