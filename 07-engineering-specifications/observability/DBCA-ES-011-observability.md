# Observability Specification

| Field | Value |
|---|---|
| Document ID | DBCA-ES-011 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Mission, component and governance visibility |
| Dependencies | ES-001; ES-006; governance records |
| Related ADRs | ADR-004, ADR-007, ADR-009 |
| Related documents | [Governance record index](../../08-governance-records/README.md) |
| Principles supported | Traceability; proportional records; privacy |

## Purpose

Make material state, decisions, confidence and side effects inspectable without recording private hidden reasoning.

## Main specification

Observable events MUST include mission and correlation ID, component and version, event type, state transition, time, actor, input/output references, authority grant, verification result, confidence, failure and side-effect status where applicable.

Required views are mission timeline, evidence lineage, decision rationale, acceptance status, trust/delegation state, failure and recovery, and version/conformance state. Logs MUST minimise personal data and sensitive source content. User-facing progress is derived from actual events, not estimated narrative.

Metrics SHOULD include completion by acceptance, correction, false-positive and false-negative findings, unnecessary escalation, recovery success and capability-specific reliability. Metrics cannot replace qualitative review.

## Boundaries and non-responsibilities

Observability does not authorise surveillance or retention beyond need.

## Risks and failure considerations

Logs can leak sensitive evidence or create false precision. References and redaction are preferred to copied content.

## Future development

DBOS may select telemetry technology while preserving required semantics.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

