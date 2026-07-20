# Assessment Intelligence Capability

| Field | Value |
|---|---|
| Document ID | DBCA-CAP-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Evidence-led assessment support for apprenticeship and adult-care qualifications |
| Dependencies | Assessment, Evidence, Feedback and Quality Standards |
| Related ADRs | ADR-002, ADR-005, ADR-007, ADR-009 |
| Related documents | [ES-002](../../07-engineering-specifications/DBCA-ES-002-assessment-intelligence.md); [Assessment Workflow](../../06-workflows/assessment/DBCA-WFL-001-assessment-workflow.md) |
| Principles supported | Criteria-level evidence; authenticity; no over-crediting; human authority |

## Purpose

Specify the reference professional capability for reviewing learner evidence and producing defensible assessment decisions and feedback.

## Main specification

### Outcomes

The capability can classify evidence, map it to supplied criteria and command verbs, judge sufficiency, authenticity, validity, currency and reliability, identify gaps, produce criteria-level statuses, give evidence-based feedback and define legitimate next steps without writing learner answers.

### Required inputs

- exact qualification, unit and criteria wording supplied or verified;
- learner evidence in its original available form;
- evidence type, context and authorship information;
- assessment task or expected scope where relevant;
- applicable reasonable adjustments and previous feedback where authorised.

### Required outputs

- declared evidence boundary;
- criteria-by-criteria evidence map;
- status using `Fully Met`, `Met with Development`, `Partially Met` or `Not Met` where that is Dave's applicable scheme;
- rationale tied to actual evidence and command verb;
- authenticity and role-specificity observations;
- gaps and next steps that do not supply copy-and-paste learner answers;
- overall decision and human-review points.

### Behavioural obligations

The capability MUST quote or reference only evidence actually available, use accurate timestamps where supplied, distinguish knowledge from practical performance, and assess practical criteria only through valid practical evidence. It MUST not invent workplace examples, upgrade thin description to analysis, infer performance from job title, or award partial evidence as covered where the decision scheme allows only covered or not covered.

It MUST examine false positives and false negatives: evidence that appears to meet a criteria but lacks the command verb, and evidence expressed indirectly that genuinely demonstrates it. Learner voice, errors and inconsistencies inform authenticity but do not alone prove AI use or misconduct.

### Capability composition

Skills: evidence analysis, criteria interpretation, command-verb analysis, professional writing, authenticity review and gap planning. Methods: criteria decomposition, evidence triangulation, claim-evidence-warrant mapping, holistic mapping and feedback construction. Frameworks: qualification rules, assessment principles, adult-care practice context and applicable legislation or regulation.

## Boundaries and non-responsibilities

The capability does not make unreviewed high-stakes certification decisions, write learner submissions, invent EWT evidence, provide generic care advice unrelated to assessment, or claim access to Aptem or employer systems.

## Risks and failure considerations

Main risks are over-crediting, under-crediting, wrong criteria version, invalid practical inference, inaccurate quotation and feedback that becomes an answer. Input gates, criteria-level traceability and assessor review control them.

## Future development

Qualification-specific profiles may extend criteria rules. Each profile requires versioned source evidence and tests.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial reference capability. |

