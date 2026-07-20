# ADR-010: Separation of DBCA and DBOS

| Field | Value |
|---|---|
| Document ID | ADR-010 |
| Status | Accepted |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Decision date | 2026-07-20 |
| Scope | Repository and dependency boundaries |
| Dependencies | Constitution Article 8 |
| Related ADRs | [ADR-007](ADR-007-contract-driven-engineering.md) |
| Related documents | [Root README](../../README.md) |
| Principles supported | Separation of concerns; portability; maintainability |

## Purpose

Protect the architecture source of truth from implementation-specific coupling.

## Context

Application code, prompts, databases and integrations change faster than governing architecture. Combining them obscures authority and makes implementation choices appear constitutional.

## Main specification (decision)

DBCA contains governance, architecture, professional intelligence, standards, workflows, contracts, diagrams and templates only. DBOS contains application code, application prompts, databases, websites, automations, interfaces, integrations and operational tools. DBOS MUST depend on a declared DBCA version. DBCA MUST NOT import, execute or depend on DBOS.

## Consequences

Architecture remains durable and implementations can be replaced. Cross-repository version and conformance management are required.

## Boundaries and non-responsibilities

Implementation-independent examples and pseudostructures may appear in DBCA when they clarify a contract, but executable application code may not.

## Risks and failure considerations

Duplicated rules may drift between repositories. DBOS must reference DBCA rather than restating controlling rules wherever practical.

## Future development

The DBOS Alpha backlog defines the first implementation dependency.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Accepted. |
