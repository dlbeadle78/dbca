# ADR-007: Contract-Driven Engineering

| Field | Value |
|---|---|
| Document ID | ADR-007 |
| Status | Accepted |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Decision date | 2026-07-20 |
| Scope | Behavioural architecture and DBOS conformance |
| Dependencies | Constitution Articles 7 and 8 |
| Related ADRs | [ADR-009](ADR-009-quality-by-design.md); [ADR-010](ADR-010-separation-of-dbca-and-dbos.md) |
| Related documents | [Engineering specification index](../../07-engineering-specifications/README.md) |
| Principles supported | Testability; implementation independence; traceability |

## Purpose

Make architecture precise enough to implement and test without embedding implementation code.

## Context

Narrative blueprints alone allow incompatible interpretations and make conformance subjective.

## Main specification (decision)

Material behaviours MUST be expressed through contracts defining inputs, outputs, preconditions, postconditions, invariants, failure states and observability. DBOS implementations MAY vary technically but MUST satisfy applicable contracts and behaviour tests.

## Consequences

DBCA becomes implementation-ready and technology-neutral. Contract maintenance adds discipline but reduces later ambiguity.

## Boundaries and non-responsibilities

Contracts do not prescribe programming language, infrastructure or user-interface design.

## Risks and failure considerations

Over-specified contracts can become covert implementation. Reviews must retain behavioural focus.

## Future development

Machine-readable schemas may mirror, but not replace, the Markdown authority.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Accepted. |
