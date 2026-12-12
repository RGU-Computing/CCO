# CONR domain expert evaluation

One domain expert with 20 years of experience in regulatory compliance reviewed the ontology. 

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

## Table 4. Selected expert feedback, revisions and modelling decisions

| Element | Expert feedback (summarised) | Revision or modelling decision |
| --- | --- | --- |
| `cco:Agent` | In transfer pricing, an agent acts on behalf of another party. | Clarified that an agent may act on its own behalf or on behalf of another party. |
| `cco:RoleHolding` | In corporate law, *holding* could suggest a holding company. | Reworded the definition of the time-bounded association between an agent and a role. Added *Role Assignment* as a `skos:altLabel`. |
| `cco:Permission` | The expert preferred the term *authorisation* in a legal context. | Added *Authorisation* as a `skos:altLabel`. |
| `cco:Resource` | The expert suggested explicitly including financial assets. | Added financial assets to the class definition. |
| `cco:hasApplicabilityEnd` | The expert distinguished between a period allowed for an action and a specific deadline. | Retained the existing definition. This property records the date on which a norm ceases to apply. |
