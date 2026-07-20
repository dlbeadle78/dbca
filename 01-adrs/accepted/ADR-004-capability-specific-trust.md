# ADR-004: Capability-Specific Trust

| Field | Value |
|---|---|
| Document ID | ADR-004 |
| Status | Accepted |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Decision date | 2026-07-20 |
| Scope | Reliability and reliance decisions |
| Dependencies | Constitution Article 5 |
| Related ADRs | [ADR-003](ADR-003-progressive-delegation.md); [ADR-009](ADR-009-quality-by-design.md) |
| Related documents | [Trust engine](../../03-core-engines/trust/DBCA-ENG-007-trust-engine.md) |
| Principles supported | Scoped trust; calibration; safe change |

## Purpose

Prevent success in one capability from creating unjustified confidence in another.

## Context

Reliability varies by capability, subject, evidence quality, context, model, tool and version.

## Main specification (decision)

Trust MUST be represented as a scoped record containing capability, context, version, evidence, confidence, delegation level, expiry and failure history. A material change to model, tool, method or data source resets or reduces trust until revalidated.

## Consequences

Reliance becomes explainable and safer, at the cost of more explicit trust records.

## Boundaries and non-responsibilities

Trust is not certainty, authority or a personality judgement.

## Risks and failure considerations

Poor metrics can create false precision. Trust records therefore require qualitative reasons and outcome evidence, not a score alone.

## Future development

Calibration evidence may refine trust bands while preserving capability scope.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Accepted. |
