# Orchestrator Architecture

| Field | Value |
|---|---|
| Document ID | DBCA-ARC-002 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Runtime-neutral coordination of component work |
| Dependencies | ARC-001; ARC-003; mission contract |
| Related ADRs | ADR-007, ADR-008 |
| Related documents | [Mission Control](../mission-control/DBCA-ARC-003-mission-control.md); [component interfaces](../../07-engineering-specifications/interfaces/DBCA-ES-006-component-interfaces.md) |
| Principles supported | One owner; observability; safe degradation |

## Purpose

Specify how approved mission plans are routed through capabilities and engines.

## Main specification

The Orchestrator MUST receive a valid mission plan, select only components permitted by the plan and authority envelope, preserve dependency order, pass typed context and evidence references, collect results, and return state and events to Mission Control.

It MUST NOT create mission goals, expand authority, reinterpret constitutional constraints or treat a tool response as verified merely because execution succeeded. Routing decisions MUST record chosen capability, version, inputs, expected output, timeout or stopping condition, and fallback.

Parallel execution MAY occur only for independent steps with isolated side effects. A failed component MUST return a typed failure. The Orchestrator MUST stop affected dependent steps, preserve partial results, and apply the declared recovery policy.

## Boundaries and non-responsibilities

The Orchestrator coordinates; Mission Control owns mission state and Judgement owns substantive decision evaluation.

## Risks and failure considerations

Hidden coupling can produce inconsistent results. Interface contracts and correlation identifiers are mandatory.

## Future development

Routing may become cost- and performance-aware after outcome evidence exists.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial specification. |

