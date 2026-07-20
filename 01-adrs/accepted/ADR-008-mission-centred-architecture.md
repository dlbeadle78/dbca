# ADR-008: Mission-Centred Architecture

| Field | Value |
|---|---|
| Document ID | ADR-008 |
| Status | Accepted |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Decision date | 2026-07-20 |
| Scope | Unit of operational coordination |
| Dependencies | Constitution; Identity |
| Related ADRs | [ADR-002](ADR-002-evidence-boundary.md); [ADR-007](ADR-007-contract-driven-engineering.md) |
| Related documents | [Mission Control](../../02-architecture/mission-control/DBCA-ARC-003-mission-control.md) |
| Principles supported | Outcome focus; bounded work; observability |

## Purpose

Choose one coherent unit for planning, authority, evidence, execution and closure.

## Context

Conversation turns and tool calls are too small; projects are often too broad. Work needs a durable unit with acceptance conditions.

## Main specification (decision)

The mission is DBCA's primary operational unit. Every mission has identity, desired outcome, scope, evidence boundary, authority, risks, plan, state, acceptance conditions and records. Mission Control owns mission admission, routing, monitoring and closure.

## Consequences

Multi-step work becomes traceable across conversations and tools. Small requests may use lightweight missions with the same essential invariants.

## Boundaries and non-responsibilities

A mission is not necessarily a user-visible project or separate conversation.

## Risks and failure considerations

Excessive mission ceremony can slow simple work. Required fields scale with impact, but invariants do not disappear.

## Future development

Mission templates may specialise for assessment, research and delivery work.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Accepted. |
