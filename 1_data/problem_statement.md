# Problem statement

## The problem
Research on transformers is spread across long, technical papers. To answer a question like *"How does Linformer reduce the cost of self-attention?"* or *"What percentage of tokens does BERT mask?"*, you have to find the right paper among many similar ones, and then the right page in a 5–75 page PDF.

General chatbots answer these questions fluently, but often without sources, and sometimes with made-up details.

## What we build
A **retrieval-augmented question answering (RAG) system** over a fixed set of 28 arXiv papers on attention, transformers and efficient sequence models (from Bahdanau attention, 2014, to Mamba, 2023).

Given a question, the system:
1. **Retrieves** the most relevant chunks from the papers
2. **Answers** using a small open language model, **citing the paper and page**
3. **Says "not found in the documents"** when the papers don't contain the answer

## Why this dataset is a good test
- **Reproducible:** the paper IDs (with pinned versions) and our notebook rebuild the exact same dataset.
- **Hard for retrieval:** many papers discuss the same ideas (attention, quadratic cost, long context), so the system must find the *right* paper, not just any paper with the keyword.
- **Long and technical:** 678 pages, ~470,000 tokens and 1,880 chunks (at 300 tokens), so chunking and retrieval choices visibly change the results.
- **Easy to evaluate:** we can read the papers to write questions with known answers, and questions with no answer in the papers (for example, nothing about GPT-4).

## Research questions
1. How much does retrieval improve answers compared to the same model with no retrieval?
2. Which works better on technical text: keyword search (BM25) or dense embeddings? Does the embedding model matter?
3. How do chunk size (150 / 300 / 600 tokens) and the number of retrieved chunks (k = 3 / 5 / 10) affect results?
4. Can a simple retrieval-score threshold tell answerable from unanswerable questions?

## How we measure success
On 30 held-out test questions:
- **Retrieval:** Hit@k, Recall@k and MRR
- **Answers:** token F1 and ROUGE-L, compared with the no-retrieval baseline
- **Faithfulness:** manual 1–3 score (is every claim in the cited text?)
- **Abstention:** accuracy, precision, recall and F1 for answerable vs unanswerable, compared with "always answer"

## Challenges found in the data
- **Unbalanced papers:** GPT-3 and T5 make up 21% of all chunks, so retrieval may favour long papers.
- **Unbalanced topics:** "Decoders and seq2seq" is 28.6% of chunks, but "Origins of attention" only 3.8%. So questions should be spread evenly across topics.
- **Embedding limits:** MiniLM reads only 256 tokens, so it cuts off 99% of 300-token chunks. Only 150-token chunks fit both embedding models fully.
- **PDF text is messy:** formulas, tables and figure text don't extract cleanly.

## Scope
- English only
- A fixed set of 28 papers (no web search)
- Open models that run on a free Colab GPU or CPU
