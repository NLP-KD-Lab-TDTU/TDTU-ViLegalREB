# TDTU-ViLegalREB Leaderboard

Leaderboard for the Vietnamese Legal Retrieval Embedding Benchmark (143 queries, 3.03M corpus chunks, 27 legal categories, graded relevance 0/1/2).

- Website: https://nlp-kd-lab-tdtu.github.io/TDTU-ViLegalREB/
- Dataset: https://huggingface.co/datasets/NLP-KD-Lab-TDTU/TDTU-ViLegalREB
- Evaluation code: https://github.com/NLP-KD-Lab-TDTU/TDTU-ViLegalREB-eval-code

## Website Guide

- **Overview (`/`)**: Benchmark summary, Top-10 models, and query distribution across 27 legal categories.
- **Construction (`/construction`)**: 7-stage dataset construction pipeline.
- **Leaderboard (`/leaderboard`)**: Full rankings with Core (`grade >= 2`) / All (`grade >= 1`) toggle, track filter (Full Corpus / 2-Stage), sorting, search, and per-model category breakdown.
- **Submit (`/submission`)**: Submission instructions, sample TSV download, upload form, and evaluation metric definitions.

## How your model appear on this Leaderboard

Follow instruction in this reposity https://github.com/NLP-KD-Lab-TDTU/TDTU-ViLegalREB-eval-code

## Paper Abstract

Retrieving governing statutory provisions for citizen inquiries requires distinguishing rules that directly resolve an issue from supporting legal context and topical keyword matches. We introduce TDTU-ViLegalREB, a fine-grained Vietnamese statute retrieval benchmark comprising 143 reformulated queries across 27 legal categories and 6,131 graded query--provision judgments over 3,029,670 chunks from 91,406 normative documents. Benchmark construction combines citation extraction from advisory answers, query reformulation with tri-model auditing, dual-source candidate mining via lexical and dense retrieval, multi-model consensus grading, and selective expert adjudication. Evaluating lexical and dense bi-encoders under full-corpus and two-stage regimes shows that BM25 achieves the highest nDCG@10 (36.22), whereas dense bi-encoders achieve superior top-100 candidate recall (up to 69.98 Recall@100 for GreenNode-E5) and earlier first-relevant-hit retrieval under two-stage reranking (up to 46.45 MRR@10 for mE5-instruct). Cross-benchmark comparisons contrast performance on an established legal retrieval dataset with zero-shot transfer to reformulated queries and a larger, fine-grained corpus. The dataset, evaluation code, and leaderboard are publicly available at https://huggingface.co/datasets/NLP-KD-Lab-TDTU/TDTU-ViLegalREB.

## Citation

> TBA

## Contact

- Anh-Cuong Le (paper): leanhcuong@tdtu.edu.vn
- Quang Huy Nguyen (system): nguyenquanghuy.st@tdtu.edu.vn
