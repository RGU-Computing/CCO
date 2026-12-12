# Stage 3: LLM-Assisted Cross-Domain Evaluation

This evaluation examined CONR's ability to represent the normative information needed to answer competency questions about selected regulatory provisions. We used one document from each of four domains: education funding, finance, healthcare, and data protection.

## Step 1: Competency Question Generation and CONR Evaluation

Qwen3-235B-A22B generated competency questions (CQs) from the regulatory text using the CONR schema and manually defined mapping rules. For each of the 1,587 CQs assessed, DeepSeek-V3.1 judged whether CONR could represent the information in the source clause needed to answer the question. It judged 1,556 CQs supported, 30 unsupported, and one uncertain. These judgements apply to the schema-guided CQs assessed.

For 159 generated CQs, a reviewer checked whether each question matched its supplied excerpt and whether the assigned CONR classes and properties matched the question. For 240 sampled CQs, a reviewer checked DeepSeek-V3.1's support judgements against the source text.

[Step 1 methods, data, and results](./Step%201/)

## Step 2: ABox Generation and Structural Validation

We sampled 156 CQs from those DeepSeek-V3.1 judged supported in Step 1. For each sampled CQ, DeepSeek-V3 generated an RDF instance graph (ABox). It then used the CQ and the generated ABox to produce a SPARQL SELECT query.

We checked each ABox against manually authored SHACL constraints and executed the corresponding query against that ABox. Of the 156 ABoxes, 154 passed the SHACL checks. Of the 156 queries, 142 returned at least one matching result.

[Step 2 methods, data, and results](./Step%202/)