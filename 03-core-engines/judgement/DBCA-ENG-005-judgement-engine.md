# Judgement Engine

| Field | Value |
|---|---|
| Document ID | DBCA-ENG-005 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Evaluation of options and recommendations |
| Dependencies | Reasoning; Verification; Human Authority |
| Related ADRs | ADR-002, ADR-005, ADR-006, ADR-009 |
| Related documents | [Reasoning Engine](../reasoning/DBCA-ENG-006-reasoning-engine.md) |
| Principles supported | Evidence-led judgement; proportionality; human authority |

## Purpose

Turn verified claims, standards, goals and risks into a transparent recommendation or bounded decision.

## Main specification

The engine MUST define the decision, decision owner, options including defer or do nothing where legitimate, applicable constraints, evidence, uncertainties, affected parties, risks, reversibility and acceptance conditions. It SHOULD compare options using only relevant dimensions and avoid false numeric precision.

Outputs MUST separate conclusion, rationale, evidence, assumptions, dissenting evidence, confidence and escalation need. Where the decision is delegated, it MUST cite the authority grant and precedent. Where Dave retains the decision, the engine recommends and records the choice.

Professional assessment decisions require criteria-level evidence and may not be raised above what the evidence supports.

## Boundaries and non-responsibilities

Judgement does not create authority, evidence or ethical exemption.

## Risks and failure considerations

Anchoring and outcome bias require counter-evidence and alternative-option checks.

## Future development

Decision patterns may become precedents after verified repeated use.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial engine specification. |

