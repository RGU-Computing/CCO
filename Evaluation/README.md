# CONR Evaluation

We evaluated CONR in three stages. Stage 1 checked the schema against its design competency questions. Stage 2 examined its concepts, definitions, and relationships through domain expert review. Stage 3 assessed whether CONR could represent the information needed to answer questions about selected regulatory provisions.

## Stage 1: Competency Question-Based SPARQL Verification

We formulated 20 design competency questions (CQs) based on CONR's seven modelling patterns, reusing selected questions from Gandon et al. For each CQ, one SPARQL query checks whether the required classes, properties, and axioms are present in the schema (TBox). A second query illustrates how to retrieve an answer from instance data (ABox). All 20 schema checks passed.

## Stage 2: Domain Expert Evaluation

One expert with 20 years of experience in regulatory compliance reviewed CONR using a structured workbook. The domainexpert rated 23 of 24 statements across six dimensions: accuracy, completeness, clarity, semantic consistency, conciseness, and adaptability and reusability. The mean across the 23 ratings was 4.70 out of 5.

The expert also reviewed all 16 concept definitions and 21 of the 22 properties. The feedback informed minor refinements.

## Stage 3: LLM-Assisted Cross-Domain Evaluation

We selected one regulatory document from each of four domains: education funding, finance, healthcare, and data protection. The evaluation comprised two steps.

### Step 1: Competency Question Generation and CONR Evaluation

Qwen3-235B-A22B generated CQs from regulatory provisions using the CONR schema and manually defined mapping rules. DeepSeek-V3.1 assessed whether CONR could represent the information needed to answer each question. It judged 1,556 of the 1,587 schema-guided CQs (98.1%) supported, 30 unsupported, and one uncertain.

Human review covered two tasks:

- **CQ quality:** Of 159 CQs reviewed, 110 (69.2%) matched their supplied source excerpts, and 136 (85.5%) had CONR class and property assignments that matched the question.
- **Support judgements:** A reviewer checked 240 model judgements against the source text. The reviewer judged 210 CQs (87.5%) supported and agreed with the model on 214 cases (89.2%).

### Step 2: ABox Generation and Structural Validation

We sampled 156 CQs from those DeepSeek-V3.1 judged supported. For each CQ, DeepSeek-V3 generated an RDF instance graph (ABox) and a SPARQL `SELECT` query. We checked each graph against manually authored SHACL constraints and executed its query against that graph.

Of the 156 ABoxes, 154 (98.7%) passed the SHACL checks. Of the 156 queries, 142 (91.0%) returned at least one matching result. All 14 queries that returned no results ran against ABoxes that had passed the SHACL checks.