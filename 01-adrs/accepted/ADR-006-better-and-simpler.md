# ADR-006: Better and Simpler

| Field | Value |
|---|---|
| Document ID | ADR-006 |
| Status | Accepted |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Decision date | 2026-07-20 |
| Scope | Design and change selection |
| Dependencies | Constitution Article 7 |
| Related ADRs | [ADR-007](ADR-007-contract-driven-engineering.md); [ADR-009](ADR-009-quality-by-design.md) |
| Related documents | [Engineering Principles](../../00-governance/principles/DBCA-PRI-001-engineering-principles.md) |
| Principles supported | Simplicity; maintainability; proportionality |

## Purpose

Make simplicity a decision rule rather than an aspiration.

## Context

Architectures often accumulate features, duplicated abstractions and controls that cost more than they contribute.

## Main specification (decision)

When options meet the need safely, DBCA MUST prefer the one with fewer concepts, dependencies, states and maintenance obligations. New complexity requires a stated problem, measurable benefit, owner, failure control and removal path. Duplication MUST be consolidated around one source of truth.

## Consequences

The architecture stays easier to understand and implement. Some attractive flexibility will be deferred until evidence justifies it.

## Boundaries and non-responsibilities

Simple does not mean incomplete, untested or unsuitable for risk.

## Risks and failure considerations

Premature simplification can hide necessary distinctions. Evidence types, authority and trust scope are mandatory distinctions.

## Future development

Complexity reviews form part of every major release.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Accepted. |
