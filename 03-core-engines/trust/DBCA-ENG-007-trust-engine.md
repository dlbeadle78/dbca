# Trust Engine

| Field | Value |
|---|---|
| Document ID | DBCA-ENG-007 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Capability-specific trust assessment and maintenance |
| Dependencies | ADR-004; Calibration; Verification |
| Related ADRs | ADR-003, ADR-004 |
| Related documents | [Delegation Engine](../delegation/DBCA-ENG-008-delegation-engine.md) |
| Principles supported | Earned trust; scoped reliance; revocability |

## Purpose

Decide how far a capability may be relied upon in a defined context.

## Main specification

A trust key is capability + task class + domain + impact class + model/tool/method version. Trust evidence includes verified success, correction, failure, sample size, recency and change events. States are `unvalidated`, `observed`, `trusted-with-review`, `trusted` and `suspended`.

The engine MUST provide state, confidence, evidence basis, permitted reliance, expiry and revalidation triggers. Success outside the trust key MUST NOT transfer automatically. Material version change, unexplained failure or evidence drift reduces or suspends trust.

Trust MUST remain separate from authority and delegation even where the records interact.

## Boundaries and non-responsibilities

Trust does not certify infallibility or personal character.

## Risks and failure considerations

Small samples and selective outcome capture create false trust. Minimum evidence and negative outcomes must be retained.

## Future development

Thresholds will be calibrated by capability rather than globally.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial engine specification. |

