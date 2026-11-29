# Dataset card: arXiv Transformers & Attention corpus

## What it is
28 arXiv papers on attention, transformers and efficient sequence models, from Bahdanau attention (2014) to Mamba (2023). They're the documents for our RAG system.

## How to rebuild it
1. Open `data_pipeline.ipynb` in Colab.
2. Run all cells.
3. The notebook downloads the exact pinned version of each paper (listed in `manifest.csv`) and checks the MD5 checksums. If it prints `Checksums match the saved manifest: True`, you have exactly the same files.

The PDFs are not shared. `manifest.csv` + the notebook are the full data source.

## Papers (8 topic groups)
| Group | Papers |
|---|---|
| 1 Origins of attention | Bahdanau attention, Transformer |
| 2 Encoders | BERT, RoBERTa, ALBERT, DistilBERT, ELECTRA |
| 3 Decoders and seq2seq | T5, GPT-3, Scaling laws, LLaMA |
| 4 Long context | Transformer-XL, Sparse Transformer, Longformer, BigBird |
| 5 Efficient attention | Reformer, Linformer, Linear attention, Performer, Efficient Transformers survey, Long Range Arena |
| 6 Fast inference | FlashAttention, Multi-query attention, GQA |
| 7 Position encoding | RoFormer (RoPE), ALiBi |
| 8 Beyond attention | S4, Mamba |

Why these papers:
- All are free on arXiv.
- They are important, well-known papers.
- Many of them discuss the same ideas, so retrieval has to find the right paper, not just any paper with the keyword.

## Pipeline
1. **Download:** pinned versions from arXiv, with a 3-second wait between downloads.
2. **Extract:** PyMuPDF, page by page, in the PDF's own reading order (`sort=False`, which handles two-column papers correctly).
3. **Clean:**
   - fix special characters (ﬁ → fi) and remove control characters
   - remove the arXiv stamp, emails and page numbers
   - fix words broken across lines
   - remove repeated headers (blocks on 30%+ of a paper's pages)
   - remove the References section, but keep any appendix after it
4. **Chunk:** 150 / 300 (main) / 50-token overlap, counted with the bge-small tokenizer.

## Numbers
| | Value |
|---|---|
| Papers | 28 |
| Pages | 678 |
| Pages with text after cleaning | 587 |
| Characters after cleaning | ~1.83 million |
| Tokens | ~470,000 |
| Chunks (150 / 300 / 600) | 4,687 / 1,880 / 864 |
| Text kept per paper | 67–95% |

## Files
| File | One row = | Fields |
|---|---|---|
| `data/manifest.csv` | paper | arxiv_id, short_name, group, version, title, authors, published, primary_category, size_mb, n_pages_pdf, pdf_md5 |
| `data/pages.jsonl` | page | paper_id, title, page, text, n_chars |
| `data/chunks_{150,300,600}.jsonl` | chunk | chunk_id, paper_id, title, page_start, page_end, chunk_index, n_tokens, text |

Chunk IDs look like `1706.03762_s300_0013` (paper, chunk size, position).

## What we found
- **Unbalanced papers:** GPT-3 has ~209 chunks and DistilBERT ~13. GPT-3 and T5 together are 21% of all chunks.
- **Unbalanced topics:** Decoders and seq2seq is 28.6% of chunks, Origins of attention only 3.8%.
- **Embedding limits:** at 300 tokens, MiniLM (256 limit) cuts off 99% of chunks. At 600 tokens, bge-small (512 limit) cuts off 97%. Only 150 fits both models.
- **GPT-4 is not mentioned in any paper**, so it is safe for unanswerable questions.

## Bugs found and fixed
| Problem | Cause | Fix |
|---|---|---|
| ICLR papers lost their appendix (only 50–64% of text kept) | Appendix headings in CAPITALS ("A APPENDIX") | Allow uppercase in the appendix pattern |
| Paragraphs mixed up in two-column papers | `sort=True` orders blocks by height | Use `sort=False` (PDF reading order) |
| "ﬁnal" would not match "final" | Ligature characters | Unicode NFKC normalisation |
| Headers like "Published as a conference paper at ICLR" on every page | Running headers | Remove blocks repeated on 30%+ of pages |
| Words split across blocks ("train-" + "ing") | Some PDFs store each line as a block | Join blocks carefully |

## Limitations
- Formulas and tables become messy text.
- Text inside figures is sometimes read as broken words.
- Chunks start and end mid-sentence.
- Footnotes can appear between the text of two pages.
- A real hyphen at a line break is removed ("multi-query" → "multiquery").
- Useful pages after the references without an "Appendix" heading would be removed.

## Licence
Each paper keeps its own arXiv licence. We share only IDs and derived chunks for coursework, not the PDFs.
