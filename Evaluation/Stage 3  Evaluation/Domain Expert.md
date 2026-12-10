# CONR domain expert evaluation

One domain expert with 20 years of experience in regulatory compliance reviewed the ontology. The workbook uses the earlier abbreviation CCO. The tables use the paper's current abbreviation, CONR, and preserve the `cco:` vocabulary prefix.

## Table 1. Evaluation dimensions

| Dimension | What the expert assessed |
| --- | --- |
| Accuracy | Whether the concepts, definitions, relationships, and distinctions reflect their intended regulatory meanings. |
| Completeness | Whether the ontology covers the concepts and relationships needed within its declared core compliance scope. |
| Clarity | Whether the labels, definitions, and relationships convey their meanings unambiguously. |
| Semantic consistency | Whether the definitions, class hierarchy, and relationship domains and ranges are conceptually compatible. |
| Conciseness | Whether the vocabulary avoids unnecessary duplication, overlap, and irrelevant modelling elements. |
| Adaptability and reusability | Whether the core concepts and relationships can be specialised or reused across regulatory settings while preserving their meanings. |

## Table 2. Main assessment

The expert rated statements from 1 (strongly disagree) to 5 (strongly agree). Each dimension had four statements.

| Dimension | Rated items | Mean rating (out of 5) |
| --- | ---: | ---: |
| Accuracy | 4/4 | 4.25 |
| Completeness | 3/4 | 4.00 |
| Clarity | 4/4 | 4.75 |
| Semantic consistency | 4/4 | 5.00 |
| Conciseness | 4/4 | 5.00 |
| Adaptability and reusability | 4/4 | 5.00 |
| **Overall** | **23/24** | **4.70** |

The overall mean uses the 23 numeric ratings. The expert left item CO1, on whether the core vocabulary includes the essential concept types within its stated scope, unrated.

## Table 3. Ratings of individual definitions and properties

These means use the completed ratings in each detailed review. The workbook reports them separately from the main assessment.

| Review | Rated elements | Accuracy | Clarity | Semantic consistency | Conciseness |
| --- | ---: | ---: | ---: | ---: | ---: |
| Concepts and definitions | 16/16 | 4.38 | 4.19 | 4.19 | 4.38 |
| Relationships and readable triples | 21/22 | 4.57 | 4.86 | 4.86 | 4.86 |

The property review covered object and datatype properties. The expert left the ratings for `cco:regulates` blank.

## Table 4. Expert feedback and resulting revisions

| Element | Expert feedback (summarised) | Revision or modelling decision |
| --- | --- | --- |
| `cco:Agent` | In transfer pricing, *agent* commonly refers to a person or legal entity acting on behalf of another party. | Clarified the broader regulatory meaning in the class definition. |
| `cco:RoleHolding` | *Holding* could suggest a holding company in corporate law. | Clarified the time-bounded association between an agent and a role and added *Role Assignment* as a `skos:altLabel`. |
| `cco:Permission` | The expert preferred *authorisation* in a legal context. | Retained the deontic class and added *Authorisation* as a `skos:altLabel`. |
| `cco:Resource` | The expert suggested explicitly including financial assets. | Added financial assets to the definition of a resource. |
| Temporal modelling | The expert distinguished a period during which an action may occur from the deadline for performing it. | Added the norm-level datatype property `cco:hasDeadline` to record when a required action must be completed. |

