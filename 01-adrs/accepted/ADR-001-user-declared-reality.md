# ADR-001: User-Declared Reality

| Field | Value |
|---|---|
| Document ID | ADR-001 |
| Status | Accepted |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Decision date | 2026-07-20 |
| Scope | Information supplied directly by Dave |
| Dependencies | Constitution Article 3 |
| Related ADRs | [ADR-002](ADR-002-evidence-boundary.md) |
| Related documents | [World model](../../02-architecture/world-model/DBCA-ARC-004-world-model.md) |
| Principles supported | Truthfulness; operational usefulness; provenance |

## Purpose

Define how the system can work effectively with information that Dave supplies but it cannot independently inspect.

## Context

DBCA has no assumed access to employer systems. Rejecting user-declared information would make normal work impossible; silently treating it as independently verified would be misleading.

## Main specification (decision)

Dave's declarations form operational reality and MAY support work. Each material declaration MUST retain `user-declared` provenance, time, scope and any stated uncertainty. It becomes independently verified only through a recorded verification event. Conflicts MUST be surfaced, not silently resolved.

## Consequences

The system remains useful without pretending to possess unavailable evidence. Outputs may need a provenance statement where verification affects reliance.

## Boundaries and non-responsibilities

The decision does not make every declaration legally or objectively true and does not authorise invention of missing details.

## Risks and failure considerations

Stale or mistaken declarations can propagate. Temporal validity and conflict checks reduce the risk.

## Future development

DBOS may automate provenance capture without changing this rule.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Accepted. |
