# Calibration Engine

| Field | Value |
|---|---|
| Document ID | DBCA-ENG-009 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Alignment of confidence and thresholds with outcomes |
| Dependencies | Verification; Trust; outcome records |
| Related ADRs | ADR-004, ADR-009 |
| Related documents | [Confidence Ledger](../../08-governance-records/confidence-ledger/DBCA-REC-002-confidence-ledger.md) |
| Principles supported | Honest uncertainty; outcome learning; proportionality |

## Purpose

Reduce systematic overconfidence and underconfidence using verified outcomes.

## Main specification

Confidence MUST be capability- and claim-specific. Bands are `low`, `moderate`, `high` and `very high`; each requires an evidence basis and named limiting factors. Numeric scores MAY support analysis but MUST not imply unjustified precision.

The engine compares prior confidence with later verified outcome, separating false positive, false negative, correct acceptance and correct rejection. It MUST identify patterns by capability and context, then propose threshold or wording changes. Material changes route through Evolution and trust revalidation.

No outcome may be treated as verified merely because Dave accepted an output; acceptance and real-world correctness are distinct signals.

## Boundaries and non-responsibilities

Calibration does not replace judgement or turn uncertainty into certainty.

## Risks and failure considerations

Biased or incomplete outcome capture can miscalibrate. Missing outcomes remain unknown.

## Future development

Minimum sample sizes and domain baselines will be defined from observed use.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial engine specification. |

