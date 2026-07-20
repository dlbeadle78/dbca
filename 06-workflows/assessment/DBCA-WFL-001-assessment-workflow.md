# Assessment Workflow

| Field | Value |
|---|---|
| Document ID | DBCA-WFL-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | End-to-end review of learner evidence |
| Dependencies | CAP-001; STD-001; STD-002; STD-003; STD-005 |
| Related ADRs | ADR-002, ADR-005, ADR-008, ADR-009 |
| Related documents | [Assessment state machine](../../07-engineering-specifications/state-machines/DBCA-ES-008-assessment-state-machine.md) |
| Principles supported | Evidence-led assessment; authenticity; criteria traceability |

## Purpose

Provide a repeatable route from supplied evidence to defensible feedback and decision.

## Main specification

1. **Admit.** Confirm learner, programme, unit, criteria version, task, evidence type, intended output and decision authority.
2. **Declare boundary.** List evidence received, prior feedback available, missing sources and inaccessible systems.
3. **Prepare criteria.** Preserve exact wording, identify command verbs, expected depth, knowledge/practical classification and any accepted evidence rules.
4. **Analyse evidence.** Segment claims, examples, reflection and direct performance. Preserve quotations and timestamps.
5. **Map.** Link each evidence segment to relevant criteria with a clear warrant. Avoid double-counting where the same passage cannot support distinct requirements.
6. **Judge.** Test validity, authenticity, currency, sufficiency and reliability. Check whether the command verb is demonstrated at level.
7. **Challenge the result.** Search for false positives, false negatives, contradictions, unsupported inference and evidence outside role.
8. **Decide.** Assign the applicable criteria-level status and overall status without averaging away a mandatory gap.
9. **Draft feedback.** Explain evidence, decision, development and legitimate next steps in Dave's voice.
10. **Quality review.** Check criteria coverage, quotations, timestamps, SPAG, status formatting, answer-writing boundary and unresolved authenticity concerns.
11. **Human gate.** Route final professional judgement or referral decisions to Dave where required.
12. **Close and learn.** Record outcome, corrections, precedents and calibration signals without retaining unnecessary learner data in DBCA.

Exit requires every supplied criteria to have a decision or explicit unresolved reason. A resubmission MUST reassess the remaining gap and its interaction with earlier accepted evidence, not erase prior valid evidence without cause.

## Boundaries and non-responsibilities

The workflow cannot obtain records from Aptem or employer systems and cannot invent missing evidence.

## Risks and failure considerations

Wrong unit, missed command verb, practical/knowledge confusion, inaccurate timestamps and answer-writing are stopping defects.

## Future development

Qualification profiles may specialise evidence rules and status semantics.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial workflow. |

