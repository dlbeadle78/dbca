# Confidence Ledger Specification

| Field | Value |
|---|---|
| Document ID | DBCA-REC-002 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Claim, decision and capability confidence records |
| Dependencies | Calibration and Trust Engines |
| Related ADRs | ADR-004, ADR-009 |
| Related documents | [Calibration Engine](../../03-core-engines/calibration/DBCA-ENG-009-calibration-engine.md) |
| Principles supported | Honest uncertainty; calibration; scoped trust |

## Purpose

Retain the evidence behind confidence and compare it with later outcomes.

## Main specification

Entries MUST include subject ID, capability and version, context key, confidence band, supporting and limiting factors, evidence boundary, date, intended decision threshold, later outcome, outcome verification and calibration classification. Unknown outcomes remain unknown.

The ledger MUST distinguish acceptance by Dave, execution success and real-world correctness. Aggregation cannot merge different trust keys.

## Boundaries and non-responsibilities

Confidence is not probability unless a validated numeric model exists.

## Risks and failure considerations

Selective outcomes bias calibration; negative and unresolved cases remain visible.

## Future development

Capability-specific confidence wording may be calibrated through verified samples.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

