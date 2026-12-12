# CONR: A Core Compliance Ontology for Modelling the Normative Structure of Regulations
> **Latest README:** [View the current CONR README on main](https://github.com/RGU-Computing/CCO/blob/main/README.md)<br>
[![Release v1.1](https://img.shields.io/badge/Release-v1.1-blue)](https://github.com/RGU-Computing/CCO/releases/tag/v1.1)
[![Zenodo DOI for CONR v1.1](https://img.shields.io/badge/Zenodo%20DOI-10.5281%2Fzenodo.25130806-blue)](https://doi.org/10.5281/zenodo.25130806)
[![Ontology: OWL](https://img.shields.io/badge/Ontology-OWL-orange)](./CCO/CCO.ttl)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)
[![Documentation](https://img.shields.io/badge/Documentation-w3id.org%2Fcco%2Fcco-darkblue)](https://www.w3id.org/cco/cco)

CONR is a lightweight OWL ontology for modelling the normative structure of regulations. It links a regulatory instrument to the authority that issues it and to the norms it specifies. Each norm can be represented as an obligation, permission, or prohibition, together with the action it governs, the resources affected, and the roles to which it applies. Conditions describe when a norm applies, and exceptions identify circumstances that modify its applicability or force. CONR also distinguishes the period during which a norm applies from the period during which a person or organisation holds a role. For example, in education funding, a reporting obligation can apply to a provider role, and a separate role-holding record can identify which organisation holds that role during a given period. Domain extensions can introduce specialised roles and resources while reusing these core classes and relationships.

> **Ontology IRI:** `https://www.w3id.org/cco/cco`<br>
> **Namespace:** `https://www.w3id.org/cco/cco#`<br>
> **Preferred prefix:** `cco:`<br>
> **Zenodo archives:** [CONR v1.1](https://doi.org/10.5281/zenodo.25130806) (current) · [CCO v1.0](https://doi.org/10.5281/zenodo.20703108) (previous)<br>
> **Documentation:** [Ontology documentation](https://www.w3id.org/cco/cco) · [What's new in v1.1](#whats-new-in-v11)

---


## What's new in v1.1

| Item | [CCO v1.0](https://github.com/RGU-Computing/CCO/tree/v1.0) | [CONR v1.1 (current repository)](https://github.com/RGU-Computing/CCO/tree/main) |
| --- | --- | --- |
| Ontology name | Used the abbreviation CCO. | Adopted CONR to avoid confusion with the Common Core Ontologies. The rename preserves the conceptual model, ontology IRI, namespace, and `cco:` prefix. |
| Evaluation | Two stages: (1) competency question-based schema verification and (2) LLM-assisted cross-domain evaluation. | Three stages: (1) competency question-based schema verification, (2) domain expert evaluation, and (3) LLM-assisted cross-domain evaluation. |
| Ontology files | The [v1.0 core ontology](https://github.com/RGU-Computing/CCO/blob/v1.0/CCO/CCO.ttl) records the version used for evaluation. | The [core ontology](./CCO/CCO.ttl) carries the updated CONR metadata. A separate file, `CONR-expert-refined.ttl`, records the post-review changes to three class definitions and two alternative labels. |
| Education funding use cases | Demonstrated how to extend the core ontology using selected EFRO terms. | Added a second use case showing how CONR and its modelling patterns guide ontology construction from education funding regulations across four jurisdictions. |
| BFO alignment | Included a subclass mapping from `cco:RoleHolding` to BFO process. | Removed this mapping from the alignment module. |

---

### CONR Conceptual Model

Figure 1 shows how a regulation links to the norms it specifies and how each norm relates to its action, resources, applicable roles, conditions, and exceptions. The `RoleHolding` class records which agent holds a role and during which period.

<div align="center">
<img src="docs/figures/model-diagram.png" width="600" alt="CONR Conceptual Model"/>
</div>

*Figure 1: The Core Compliance Ontology (CONR) conceptual model. Beige nodes represent normative classes (regulations, norms, conditions, exceptions, and deontic types), blue nodes represent contextual classes (agents, roles, role holdings, actions, and resources), and green ellipses represent datatype values.*

---

## CONR Statistics

The table summarises the [CONR core ontology](./CCO/CCO.ttl). 
 
| Metric | Count |
|--------|:-----:|
| Classes | 16 |
| Object properties | 14 |
| Data properties | 8 |
| Annotation properties | 15 |
| Logical axioms | 71 |
| Declaration axioms | 52 |
| Total axioms | 199 |
 
**Classes (16):** Regulation, Norm, Obligation, Permission, Prohibition, Condition, Exception, Action, Resource, Agent, Person, Organisation, Role, RegulatoryAuthorityRole, RoleHolding, RegulatoryAuthorityAgent
 
**Object properties (14):** specifiesNorm, hasAction, hasObject, hasException, modifiesNorm, hasCondition, appliesUnder, appliesToRole, holdsRole, hasRole, issues, regulates, allocatedTo, supersedes
 
**Data properties (8):** hasActionExpression, hasConditionExpression, hasValidityStart, hasValidityEnd, hasApplicabilityStart, hasApplicabilityEnd, hasStartTime, hasEndTime

---

## Modelling Patterns

CONR uses seven modelling patterns to represent recurring structures in regulations.

1. **Temporal scope.** Distinguishes a regulation’s validity period from a norm’s applicability period. Norm applicability dates are optional.
2. **Agent-Role-Obligation.** A query can check whether an agent holds a role specified by an obligation on a given date and whether that date falls within the obligation’s recorded applicability period. Determining whether the obligation applies also requires considering any conditions and exceptions.
3. **Deontic classification.** Represents obligations, permissions, and prohibitions as mutually disjoint subclasses of `cco:Norm`.
4. **Regulation and norm.** Links a regulation to the norms it specifies through `cco:specifiesNorm`. The `cco:supersedes` property relates a regulation to an earlier regulation it replaces.
5. **Role-based applicability and role holding.** Links a norm to a role through `cco:appliesToRole`. A `cco:RoleHolding` instance records which role an agent holds, with a required start date and an optional end date.
6. **Actions and resources.** Links a norm to the action it governs and to the resource affected. The action description can retain the wording of the source provision.
7. **Conditions and exceptions.** Represents the conditions under which a norm applies and the exceptions that modify its applicability or force. An exception can have its own condition.

[View the seven CONR modelling patterns](./Ontology%20Design%20Pattern/Design%20Patterns.md)

---

### Related Ontologies Comparison

We reviewed seven legal and compliance resources to identify recurring structures that informed CONR’s modelling patterns. The comparison shows which of the nine selected modelling features each resource covers.

[View the comparison of related ontologies](./Related%20ontologies%20Comparison.md)

---

## CONR Layered Architecture

As Figure 2 illustrates, CONR is a general model that can be specialised for compliance domains such as education, data protection, healthcare, and finance. These domain-level extensions can be further specialised to represent a particular regulatory context, such as a specific education funding regulation. This repository includes the CONR extension for education funding.

<div align="center">
<img src="docs/figures/CONR-layering.png" width="600" alt="cco Conceptual Model"/>
</div>

**Figure 2. Intended layered use of CONR, showing how domain extensions can be further specialised for specific regulatory contexts.**

---

## Modelling Example



Here we illustrate the instantiation of CONR using paragraphs 1 and 2 of [GDPR Article 33](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_33). This regulation covers the data controller notifying a competent supervisory authority after a personal data breach within a 72-hour period, the exception where the breach is unlikely to create risk for natural persons, the need to provide reasons for delayed notification, and processor notification to the controller. In CONR, GDPR is represented as a `cco:Regulation`, with its validity start date aligned to its application date, 25 May 2018. Each clause-level requirement is represented as a `cco:Norm` specified by the regulation. The figure below illustrates this instantiation.

Here we illustrate instantiation of CONR using GDPR Article 33. The controller notification requirement is instantiated as a `cco:Obligation` linked to the GDPR via `cco:specifiesNorm`. It is scoped to the *controller* role using `cco:appliesToRole`. The required behaviour is represented as a `cco:Action` linked through `cco:hasAction`, with the expression from the source text. The notification object is represented as a `cco:Resource` linked via `cco:hasObject`. The 72-hour timing constraint is represented as a `cco:Condition` linked via `cco:appliesUnder`. The exemption is represented as a `cco:Exception` linked through `cco:hasException` and `cco:modifiesNorm`, with its applicability captured by a related `cco:Condition` through `cco:hasCondition`.

CONR instantiation of selected requirements from GDPR Article 33 [GDPR Article 33](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_33). Nodes represent CONR individuals, with their types shown in brackets. Literal text values represent datatype values. Italic labels denote CONR properties. Dashed arrows denote `cco:modifiesNorm` links from exceptions to the norms they modify.

This example draws on all seven modelling patterns: the regulation and norm pattern to link GDPR to its norms, deontic classification to type the obligations, role-based applicability to scope norms to controller and processor roles, actions and resources to represent regulated behaviour and targets, conditions and exceptions to capture the 72-hour constraint and the risk exemption, and temporal scope to record the regulation's validity start date. Assessing whether the conditions hold in a specific incident requires incident-specific data and is outside the scope of CONR.

<div align="center">
<img src="docs/figures/GDPR Example.png" width="600" alt="cco Conceptual Model"/>
</div>

*Figure 3: CONR instantiation of selected requirements from GDPR Article 33. The figure shows an ABox example: the first line in each node denotes an individual, while the class type is shown in brackets. Quoted text boxes and date values denote datatype literals. Italic edge labels denote CONR properties. Dashed arrows denote CONR:modifiesNorm links from exceptions to the norms they modify.*

[View the full-size GDPR Article 33 modelling example](./docs/figures/GDPR%20Example.png)

---

## Repository Structure

The main files and folders are listed below.

```text
CCO/
  CCO.ttl                            # CONR core ontology in Turtle format

CCO-BFO-Alignment/
  CCO-BFO-Alignment.ttl              # Alignment module
  README.md                          # Alignment documentation

Ontology Design Pattern/
  Design Patterns.md                 # The seven CONR modelling patterns
  Related ontologies Comparison.md   # Comparison of seven legal and compliance resources

Use-Cases/
  README.md                          # Overview of both use cases and link to the construction project
  usecase_2.png                      # Education funding ontology construction workflow
  Usecase 1 - EFRO-Extension/
    README.md                        # Education extension and EFRO alignments
    CCO-Education.ttl                # Education-specific roles and EFRO mappings
    CCO_V1.ttl                       # Local copy of the core ontology
    catalog-v001.xml                 # Local ontology import mappings
    imports/
      efro_module.owl                # Selected EFRO module

Evaluation/
  README.md                          # Overview of the three evaluation stages
  Stage 1 Evaluation/
    CQ Based SPARQL Verification.md  # 20 design CQs and their SPARQL queries
  Stage 2 Evaluation/
    Domain Expert.md                 # Domain expert assessment 
    CONR-expert-refined.ttl          # Ontology refined after expert review
  Stage 3 Evaluation/
    Step 1/
      README.md                      # CQ generation and CONR assessment
      Generation.ipynb               # CQ generation notebook
      dataset/                       # Source regulatory documents
      LLM generated CQs/             # Generated CQs grouped by domain
      CQs Evaluation.csv             # LLM judgements for 1,587 CQs
      Human_Evaluation.csv           # Human review of 240 support judgements
    Step 2/
      README.md                      # ABox generation and structural validation
      ABox and Sparql generation and evaluation.ipynb
      abox-sparql results/           # Generated ABoxes and SPARQL queries

docs/
  index-en.html                      # Ontology documentation
  figures/
    model-diagram.png                # CONR conceptual model
    CONR-layering.png                # Layered architecture
    GDPR Example.png                 # GDPR Article 33 modelling example

LICENSE.md                           # CC BY 4.0 licence
README.md                            # Repository overview
```

---


## Use Cases

We demonstrate two uses of CONR in education funding: extending the core ontology with an existing domain vocabulary and using the core schema and its modelling patterns to construct ontologies from regulatory documents.

### Use Case 1: Extending CONR for Education Funding Using EFRO

The CONR education extension uses subclass axioms to align selected classes from the Educational Funding Regulations Ontology (EFRO) with CONR classes. For example, `efro:FundingCondition` is a subclass of `cco:Condition`. The extension also defines 13 education-specific roles and links each to a corresponding EFRO concept through `skos:closeMatch`. For example, `edu:StudentRole` is a subclass of `cco:Role` and links to `efro:Student` through `skos:closeMatch`.

[EFRO documentation](https://rgu-computing.github.io/EFRO/EFRO/docs/index-en.html) · [EFRO paper](https://rgu-repository.worktribe.com/output/3656160/efro-an-ontology-for-education-funding-regulations) · [CONR education extension and EFRO alignments](./Use-Cases/Usecase%201%20-%20EFRO-Extension/)

### Use Case 2: CONR-Guided Construction of Education Funding Ontologies

We used CONR as a shared schema and drew on its modelling patterns to construct education funding ontologies from regulatory documents in the United Kingdom, the United States, Canada, and Australia. For each selected provision, the workflow retrieves relevant CONR schema terms and modelling patterns, uses them to generate an RDF fragment, and validates the fragment with SHACL.

The workflow then deduplicates and clusters classes within each jurisdiction, aligns related classes across jurisdictions, and constructs a domain regulatory ontology of shared classes. Finally, it merges the four jurisdiction-specific ontologies with CONR, the domain regulatory ontology, and the cross-jurisdiction mappings to form a unified education funding ontology. OWL RL reasoning derives additional type and subclass statements in the merged graph.

<div align="center">
  <img src="./Use-Cases/usecase_2.png" width="600" alt="Four-phase workflow for constructing education funding ontologies with CONR"/>
</div>

*Figure 4. CONR-guided construction of education funding ontologies across four jurisdictions. The four phases are (1) preparation, (2) retrieval, (3) extraction and validation, and (4) consolidation and evaluation.*

[Ontology construction workflow, code, and generated ontologies](https://github.com/RGU-Computing/Synthesising-Regulatory-Ontologies)

---

## Evaluation

We evaluated CONR in three stages.

### Stage 1: Competency Question-Based SPARQL Verification

We formulated 20 design competency questions (CQs) based on CONR's seven modelling patterns. For each CQ, a SPARQL `ASK` query checks whether the schema contains the required classes, properties, and axioms. A corresponding `SELECT` query illustrates how to retrieve an answer from instance data. All 20 schema checks passed.

[Stage 1: Design CQs and SPARQL queries](./Evaluation/Stage%201%20Evaluation/)

### Stage 2: Domain Expert Evaluation

One domain expert with 20 years of experience in regulatory compliance reviewed CONR's concepts, definitions, and relationships. The expert rated 23 of 24 assessment statements across six dimensions, with a mean rating of 4.70 out of 5. Following the review, we revised three class definitions and added two alternative labels in a separate expert-refined copy of the ontology.

[Stage 2: Expert assessment, results, and refined ontology](./Evaluation/Stage%202%20Evaluation/)

### Stage 3: LLM-Assisted Cross-Domain Evaluation

**Step 1. CQ generation and CONR evaluation.** Qwen3-235B-A22B generated schema-guided CQs from one document in each of four domains: education funding, finance, healthcare, and data protection. DeepSeek-V3.1 judged that CONR could represent the information needed to answer 1,556 of the 1,587 generated CQs (98.1%). A reviewer checked 159 generated CQs for agreement with their source excerpts and the relevance of their assigned schema terms. A separate human review of 240 sampled support judgements found agreement with DeepSeek-V3.1 in 214 cases (89.2%).

[Step 1: CQ generation and assessment results](./Evaluation/Stage%203%20Evaluation/Step%201/)

**Step 2. ABox generation and structural validation.** We sampled 156 CQs from those judged supported in Step 1. For each sampled CQ, DeepSeek-V3 generated an RDF instance graph (ABox) and a SPARQL query. Of the 156 ABoxes, 154 (98.7%) passed the SHACL checks. Of the 156 queries, 142 (91.0%) retrieved at least one matching result from the corresponding ABox.

[Step 2: Generated ABoxes, SHACL shapes, queries, and results](./Evaluation/Stage%203%20Evaluation/Step%202/)

---

## Version
| Version | Date | DOI |
|---|---|---|
| 1.0 | May 2026 | [10.5281/zenodo.20703108 ](https://zenodo.org/records/20703108)|
| 1.1 | Dec 2026 | [10.5281/zenodo.25130806](https://zenodo.org/records/25130806) |

---

## License

This ontology is licensed under the [Creative Commons Attribution 4.0 International License](./LICENSE.md).

---

## Citation

```
@misc{arshad2026conr,
  title   = {{CONR}: A Core Compliance Ontology for Modelling the Normative Structure of Regulations},
  author  = {Arshad, Umair and Corsar, David and Nkisi-Orji, Ikechukwu},
  year    = {2026},
  doi     = {10.5281/zenodo.25130806},
  url     = {https://doi.org/10.5281/zenodo.25130806},
  note    = {Version 1.1. Lightweight OWL ontology for modelling the normative structure of regulations. CC BY 4.0.}
}
```
