# CONR Education Extension - Use Case

This folder contains the education domain extension of the Core Compliance Ontology (CONR), demonstrating how CONR can be extended for a specific domain.

## Files

- `CCO-Education.ttl` — The education domain extension ontology introducing role-based classes for education-specific agents and aligning selected EFRO concepts to CCO
- `CCO_V1.ttl` — A local copy of the Core Compliance Ontology (CONR)
- `catalog-v001.xml` — Ontology catalog file for resolving imports in Protégé

## Folder

- `imports/` — Contains `efro_module.owl`, a selected extract of EFRO classes used for alignment

## Ontology IRIs

- CONRR Education: `https://www.w3id.org/cco/cco-education`
- CONR Core: `https://www.w3id.org/cco/cco`

## Usage

Open `CCO-Education.ttl` in Protégé. Requires CONR (`https://www.w3id.org/cco/cco`) to be imported alongside this ontology. The `catalog-v001.xml` file maps the CONR IRI to the local `CCO_V1.ttl` file.

If opening locally, update the `owl:imports` statement in `CCO-Education.ttl` to use absolute file paths:

```turtle
owl:imports <file:///your/local/path/CCO_V1.ttl>
owl:imports <file:///your/local/path/imports/efro_module.owl>
```

### CONR education-domain extension alignments

| CONR class | Education module class |
|---|---|
| `cco:Role` | `edu:StudentRole`, `edu:TraineeRole`, `edu:FullTimeStudentRole`, `edu:PartTimeStudentRole`, `edu:StaffRole`, `edu:TeachingStaffRole`, `edu:AdministrativeStaffRole`, `edu:ParticipantRole`, `edu:ApprenticeRole`, `edu:EducationalProviderRole`, `edu:EducationalInstitutionRole`, `edu:ApprenticeshipProviderRole`, `edu:TrainingProviderRole` |
| `cco:RegulatoryAuthorityAgent` | `efro:RegulatoryBody` |
| `cco:Regulation` | `efro:FundingRegulations` |
| `cco:Obligation` | `efro:ComplianceObligation`, `efro:FundingObligation`, `efro:ReportingObligation` |
| `cco:Condition` | `efro:FundingCondition`, `efro:TimeCondition`, `efro:FundingStartCriteria` |
| `cco:Resource` | `efro:ApprenticeshipFunding`, `efro:TraineeshipFunding` |
