# Document Register

| Field | Value |
|---|---|
| Document ID | DBCA-APP-001 |
| Status | Approved |
| Version | 1.0.0 |
| Owner | Dave Beadle |
| Scope | Authoritative DBCA v1.0 document inventory |
| Dependencies | All repository indexes |
| Related ADRs | ADR-006, ADR-007, ADR-010 |
| Related documents | [Root README](../README.md); [Validation Report](DBCA-APP-003-validation-report.md) |
| Principles supported | Traceability; completeness; one source of truth |

## Purpose

Provide a controlled inventory of substantive documents by stable ID.

## Main specification

| Family | IDs | Count | Index |
|---|---|---:|---|
| Root and contribution | DBCA-ROOT-001; DBCA-GOV-STD-001 | 2 | [Repository map](../README.md) |
| Governance canon | DBCA-CON-001, ID-001, MAN-001, PAR-001, PRI-001, TER-001 | 6 | [Governance](../00-governance/README.md) |
| Architecture decisions | ADR-001–010 | 10 | [ADRs](../01-adrs/README.md) |
| Architecture | DBCA-ARC-001–011 | 11 | [Architecture](../02-architecture/README.md) |
| Core engines | DBCA-ENG-001–010 | 10 | [Engines](../03-core-engines/README.md) |
| Professional intelligence | DBCA-PI-001, CAP-001, SKL-001, MTH-001, FRM-001, ROLE-001 | 6 | [Professional intelligence](../04-professional-intelligence/README.md) |
| Standards | DBCA-STD-001–009 | 9 | [Standards](../05-standards/README.md) |
| Workflows | DBCA-WFL-001–007 | 7 | [Workflows](../06-workflows/README.md) |
| Engineering | DBCA-ES-000–012; DBCA-CTR-001 | 14 | [Engineering](../07-engineering-specifications/README.md) |
| Governance records | DBCA-REC-001–005 | 5 | [Records](../08-governance-records/README.md) |
| Diagrams | DBCA-DIA-001–005 | 5 | [Diagrams](../09-diagrams/README.md) |
| Glossary | DBCA-GLO-001 | 1 | [Glossary](../11-glossary/DBCA-GLO-001-glossary.md) |
| Roadmap | DBCA-ROAD-001–003 | 3 | [Roadmap](../12-roadmap/README.md) |
| Academy | DBCA-ACA-001 | 1 | [Academy](../13-academy/README.md) |
| Appendices | DBCA-APP-001–003 | 3 | [Appendices](README.md) |

The register contains 93 substantive controlled documents. Index, template, changelog and licence files are governed repository artefacts but are not counted as substantive specifications.

## Boundaries and non-responsibilities

The register does not replace area indexes or record operational DBOS artefacts.

## Risks and failure considerations

Manual counts can drift. Release validation must compare metadata IDs, files and index entries.

## Future development

DBOS tooling may generate a checked view from Markdown metadata.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-07-20 | Initial v1.0 register. |

