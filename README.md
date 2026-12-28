# Structure-Aware Document RAG with Patram 1.5

**Patram Innovision Hackathon — Track 2: Read, then retrieve**

## Overview

Standard RAG pipelines break at the document-reading step: tables get flattened, charts disappear, and reading order gets scrambled. This project builds an end-to-end, reproducible RAG pipeline powered by **Patram 1.5 (`patram1.5-7B`)** that converts complex PDF pages into structured Markdown, preserves tables and visuals as intact chunks, retrieves via **Hybrid RRF (Dense + BM25)**, and generates grounded answers with **Parent-Page Expansion** and strict abstention.

## System Architecture

```text
PDF Pages (26 pages: rbi.pdf, sample-tables.pdf)
   → Patram 1.5-7B API (PDF-to-Markdown, tables intact, [VISUAL] tags)
   → Structure-Aware Chunking (75 chunks: 40 Tables, 9 Visuals, 26 Text)
   → Hybrid Retrieval (all-MiniLM-L6-v2 Dense + BM25 via RRF, k=60)
   → Parent-Page Expansion (top-k chunks expanded to unique full pages)
   → Patram 1.5-7B Grounded QA (with citations & ABSTAIN fallback)
```

## Evaluation Setup

* **Corpus:** 26 pages across `rbi.pdf` (15 pages) and `sample-tables.pdf` (11 pages).
* **Test Set (`eval_set.json`):** 15 custom multi-modal questions — 12 answerable (text, tables, charts/visuals) and 3 unanswerable.
* **Baseline:** Raw text extraction via PyMuPDF (`fitz`) with dense retrieval (`all-MiniLM-L6-v2`).

## Results

### Stage 1: Retrieval Ablation (12 Answerable Queries)

| System | Recall@1 | Recall@3 | Gain vs. Baseline (R@1) |
| :--- | :---: | :---: | :---: |
| PyMuPDF Baseline (Dense) | 50.0% | 75.0% | — |
| Patram 1.5 Naive (Dense) | 66.7% | 91.7% | +16.7 pp |
| **Patram 1.5 Structure-Aware + Hybrid RRF** | **83.3%** | **100.0%** | **+33.3 pp** |

* **Finding:** Keeping tables and visuals as structured Markdown raised Recall@1 by **+16.7 pp** over PyMuPDF. Splitting pages into intact tables (40), visuals (9), and text (26) with Hybrid RRF added another **+16.6 pp**, reaching **100.0% Recall@3**.

### Stage 2: Grounded QA, Citation & Abstention Ablation (15 Queries)

| Pipeline Variant | Answerable Answered | Exact Citations | Unanswerable Abstained |
| :--- | :---: | :---: | :---: |
| v1: Top-3 Isolated Chunks (Strict Prompt) | 6/12 (50.0%) | 3/12 (25.0%) | 3/3 (100%) |
| **v2: Parent-Page Expansion + Citation Headers** | **11/12 (91.7%)** | **6/12 (50.0%)** | **3/3 (100%)** |

* **Finding (Sibling-Table Drop):** In v1, all 6 missed answerable questions (`q4–q6`, `q10–q12`) retrieved the right gold page, but isolated chunking dropped the sibling table chunk on `q5`, `q6`, and `q12`. Expanding top retrieved chunks to their full parent pages fixed every sibling-table miss and lifted answerable recall from **6/12** to **11/12** while holding **3/3** abstention on unanswerable queries (`q13–q15`).

## Error Analysis & Future Work

* **Over-abstention (`q10`):** A dense multi-header table (`sample-tables.pdf, p.1`) triggered `ABSTAIN` even with the full page in context.
* **Citation filename misattribution (`q11`, `q12`):** Both retrieved the right `sample-tables.pdf` pages and extracted figures, but the LLM cited `rbi.pdf` because `rbi.pdf` pages appeared earlier in context. **Fix:** Attach deterministic `[doc, p.X]` badges directly from retriever metadata instead of relying solely on LLM-generated filenames.
* **Next steps:** Evaluate on larger public benchmarks (e.g., DocVQA, TAT-QA), test cropped table/chart parsing, and add multilingual querying.

## Repository Contents & Reproducibility

* `patram.ipynb` — End-to-end Google Colab notebook (uses Colab Secrets: `PATRAM_API_KEY`; no hardcoded keys).
* `eval_set.json` — 15-question multi-modal evaluation set.
* `parsed_pages.json` — Patram 1.5 API Markdown output for all 26 pages.
* `stage2_results.json` — Stage 2 v1 output (isolated top-3 chunks).
* `stage2_results_v2_cited.json` — Stage 2 v2 output (parent-page expansion + citation headers).

### Quick Start

1. Open `patram.ipynb` in Google Colab.
2. Add your Patram API key to Colab Secrets as `PATRAM_API_KEY`.
3. Place `rbi.pdf` and `sample-tables.pdf` inside `/content/drive/MyDrive/patram_track2/pdfs/` (or run directly from the committed `parsed_pages.json` and `eval_set.json`).
4. Run the Stage 1 ablation and Stage 2 v2 cells to reproduce all metrics above.
