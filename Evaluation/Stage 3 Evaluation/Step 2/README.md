# Stage 3, Step 2: ABox Generation and Structural Validation

This folder contains the generated RDF instance graphs (ABoxes), SPARQL queries, SHACL shapes, and results for Step 2 of the CONR evaluation.

## Overview

We selected a stratified random sample of 156 competency questions (CQs) from those that DeepSeek-V3.1 judged supported in Step 1, with proportional sampling across the four domains. For each sampled CQ, DeepSeek-V3 generated an ABox from the source provision and relevant CONR schema elements. It then used the CQ and its ABox to generate a SPARQL `SELECT` query.

We checked each ABox against manually authored SHACL shapes and executed the corresponding query against that ABox. Of the 156 ABoxes, 154 passed the SHACL checks. Of the 156 queries, 142 returned at least one matching result.

## Files

- `ABox and Sparql generation and evaluation.ipynb` contains the notebook for generating ABoxes and SPARQL queries and checking whether each query retrieves matching data.
- `cco_shapes.ttl` contains the SHACL shapes used to check the generated ABoxes against CONR structural constraints.
- `validation_results.csv` contains the SHACL and SPARQL results for the 156 sampled CQs.

## Folder

- `abox-sparql results/` contains the generated ABoxes in Turtle format and the corresponding SPARQL queries for the sampled CQs.

## Namespaces

- CONR vocabulary (`cco:`): `https://www.w3id.org/cco/cco#`
- ABox instances: `https://www.w3id.org/cco/abox#`
