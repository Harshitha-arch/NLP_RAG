# NLP_RAG

A RAG (retrieval-augmented generation) system that answers questions about 28 arXiv papers on transformers and attention. It cites the paper and page it used, and says "not found in the documents" when the papers don't have the answer.

## How it works

Question → **Retrieval** (find the best chunks) → **Generation** (LLM answers from those chunks, with citations) → **Evaluation**

## Repo structure

| Folder | Part | Member |
|---|---|---|
| `1_data/` | Papers, cleaning, chunking, dataset documentation, problem statement | Harshitha |
| `2_retrieval/` | BM25, dense retrieval, vector index | Member 2 |
| `3_generation/` | LLM, prompt with citations, "not found" behaviour | Member 3 |
| `4_evaluation/` | Question set, metrics, error analysis | Member 4 |

## 1. Data (`1_data/`)

- **28 papers** in 8 topics, from Bahdanau attention (2014) to Mamba (2023)
- **Cleaned text:** references, headers and page numbers removed; reading order fixed for two-column papers
- **Chunks** of 150 / 300 / 600 tokens with 50 overlap: **4,687 / 1,880 / 864 chunks**
- Each chunk has: `chunk_id`, `paper_id`, `title`, `page_start`, `page_end`, `n_tokens`, `text`

**Files:**
- `data_pipeline.ipynb`: the full pipeline, from download to chunks
- `DATASET.md`: dataset card (how to rebuild, numbers, limitations)
- `problem_statement.md`: the problem and research questions
- `data/manifest.csv`: paper IDs, pinned versions and checksums
- `data/chunks_*.jsonl`: the chunks used by retrieval

**Rebuild the dataset:** open `data_pipeline.ipynb` in Colab and run all cells. The PDFs are not in this repo; the notebook downloads the exact same versions from arXiv.
