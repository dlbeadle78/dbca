# Failure Recovery Specification

| Field | Value |
|---|---|
| Document ID | DBCA-ES-010 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Failure classification, containment and recovery |
| Dependencies | ES-001; ES-006; state machines |
| Related ADRs | ADR-003, ADR-005, ADR-009 |
| Related documents | [Observability](../observability/DBCA-ES-011-observability.md) |
| Principles supported | Safe degradation; reversibility; honest status |

## Purpose

Preserve truth, evidence and recoverability when a component or mission fails.

## Main specification

Failures are `input`, `evidence`, `authority`, `capability`, `dependency`, `verification`, `side-effect`, `acceptance`, `security`, `consistency` or `unknown`. Each failure records location, time, affected objects, partial side effects, evidence preserved, retry safety and required owner.

Contain first: stop dependent or unsafe work, prevent duplicate side effects and preserve diagnostics. Recover by correct input, refresh evidence, obtain authority, select approved fallback, retry idempotently, compensate a reversible effect, or escalate. Unknown side-effect state MUST be reconciled before retry.

Fallbacks cannot lower evidence or authority rules silently. A degraded output is labelled with limitations. Repeated or material failures trigger Trust, Calibration and Evolution review.

## Boundaries and non-responsibilities

Recovery cannot guarantee reversal of an irreversible external action.

## Risks and failure considerations

Blind retry is prohibited for non-idempotent or person-directed actions.

## Future development

Capability-specific recovery profiles may extend the taxonomy.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

