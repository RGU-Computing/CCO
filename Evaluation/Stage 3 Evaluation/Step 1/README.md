# Stage 3, Step 1: Competency Question Generation and CONR Evaluation

This folder contains the regulatory documents, generated competency questions (CQs), and assessment results for Step 1 of the LLM-assisted cross-domain evaluation.

## Overview

Qwen3-235B-A22B generated CQs using the CONR schema, manually defined mapping rules, and regulatory text from four domains: education funding, finance, healthcare, and data protection. DeepSeek-V3.1 assessed whether CONR could represent the information in the source clause needed to answer each of the 1,587 generated CQs.

A reviewer checked 159 generated CQs for agreement with their source excerpts and the relevance of their assigned CONR classes and properties. A separate check compared the model's support judgements with the source text for a stratified random sample of 240 CQs.

## Files

- `Generation.ipynb` contains the notebook used to generate CQs with Qwen3-235B-A22B.
- `CQs Evaluation.csv` contains DeepSeek-V3.1's judgement and reason for each of the 1,587 CQs.
- `Human_Evaluation.csv` contains the human review results for the 240 sampled support judgements.

## Folders

- `LLM generated CQs/` contains the generated CQs grouped by domain.
- `dataset/` contains the regulatory documents used to generate the CQs.
