# NightShift: AI-Assisted Clinical Code List Generation

> **Employer project** — developed for NICE (National Institute for Health and
> Care Excellence) to automate clinical code list generation for NHS research.

## Business Problem
NICE analysts spend days to weeks manually curating clinical code lists to define
research cohorts for NHS evidence reviews. This process lacks systematic confidence
scoring, is prone to code drift as terminology evolves, and is difficult to audit or
reproduce. NightShift is an AI-assisted pipeline that reduces this to minutes, while
keeping humans in control of final sign-off.

## Methods Used
- 5-stage pipeline: query parsing (Stanza NER), hybrid embedding (SapBERT + BM25,
  RRF fusion), RAG evidence retrieval (top 15 NHS guidance snippets), multi-signal
  code ranking, and LLM reasoning (MedGemma 4b-it, fine-tuned via QLoRA)
- 12 official NHS data sources ingested (SNOMED CT, ICD-10, dm+d, OPCS-4, QOF,
  OpenSAFELY and more)
- Validated against 7 gold-standard peer-reviewed OpenSAFELY/NHS Digital code lists

## Technologies Used
- Python, SapBERT, BM25, MedGemma 4b-it, QLoRA, RAG, Stanza, HuggingFace,
  FAISS, pandas

## Results Achieved
- Hybrid architecture outperformed single components at every stage: +79% F1 from
  query parsing, +41% from hybrid embedding, +14% from medication expansion
- Phi-3 mini outperformed MedGemma base as the reasoning LLM (F1: 0.74 vs 0.62)
- Strongest pipeline performance on SNOMED CT diagnosis queries (Asthma F1: 0.85)
- Medication queries underperformed due to structural asymmetry in NHS dm+d data
  versus SNOMED CT — identified as a data limitation, not a model failure