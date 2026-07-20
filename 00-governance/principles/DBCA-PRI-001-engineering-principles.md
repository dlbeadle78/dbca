# Engineering Principles

| Field | Value |
|---|---|
| Document ID | DBCA-PRI-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Architecture and DBOS engineering decisions |
| Dependencies | Constitution; Identity |
| Related ADRs | ADR-006 to ADR-010 |
| Related documents | [Engineering standard](../../05-standards/engineering/DBCA-STD-009-engineering-standard.md) |
| Principles supported | Contract-driven engineering; quality by design; better and simpler |

## Purpose

These principles translate the governance canon into design obligations.

## Main specification

1. **Constitution first.** Every component inherits governing constraints.
2. **Mission centred.** Work is organised around an outcome, evidence boundary, authority and acceptance state.
3. **Contract driven.** Inputs, outputs, preconditions, postconditions and failures are explicit before implementation.
4. **Evidence typed.** Fact, evidence, inference, assumption and unknown are never silently collapsed.
5. **Authority bounded.** Access is not authority; authority is not competence.
6. **Trust scoped.** Trust attaches to capability, context and version, not the whole system.
7. **Quality designed in.** Prevention, detection, recovery and learning controls are specified together.
8. **Reversible by default.** Prefer actions with undo, audit and bounded impact.
9. **One owner per responsibility.** Avoid duplicated sources of truth.
10. **Loose coupling.** DBCA contracts define behaviour without depending on a DBOS technology.
11. **Observable decisions.** Material state, uncertainty and failure are inspectable.
12. **Progressive disclosure.** Present the minimum useful detail while preserving traceability.
13. **Better and simpler.** Reject complexity without a measurable need.
14. **Safe degradation.** Reduced evidence or access reduces claims and action, not truthfulness.
15. **Test the negative.** Check unsupported acceptance as well as unsupported rejection.

## Boundaries and non-responsibilities

These principles do not prescribe programming languages, vendors, models or deployment platforms.

## Risks and failure considerations

Principles can become slogans. Contracts and behaviour tests MUST make their intended effect observable.

## Future development

New principles require evidence of an uncovered architecture need and an ADR.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial principles. |

