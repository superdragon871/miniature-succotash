# miniature-succotash
Building an RAG Pipeline Using PDF Chunking and Retrieval
# I have used Rich Dad Poor Dad PDF book as a input PDF File. I can ask questions to my agent related to book to get answers.
# RAG Pipeline: Rich Dad Poor Dad PDF (OpenAI + FAISS)

A minimal, from-scratch RAG pipeline: chunk a PDF → embed with OpenAI →
store in FAISS → run semantic search queries. Built to run locally in VS Code.

## 1. Project setup

Unzip/copy this folder somewhere on your machine, then in a VS Code terminal:

```bash
cd rag_project
python -m venv venv

# Activate the virtual environment:
source venv/bin/activate       # macOS/Linux
venv\Scripts\activate          # Windows

pip install -r requirements.txt
```

Put `richdadandpoordad.pdf` in this same folder (it's included alongside this README).

## 2. Add your OpenAI API key

```bash
cp .env.example .env
```

Open `.env` and paste your key:

```
OPENAI_API_KEY=sk-...
```

Get a key at https://platform.openai.com/api-keys if you don't have one.
This project calls two paid OpenAI endpoints: `text-embedding-3-small`
(embeddings) and, optionally, `gpt-4o-mini` (only if you pass `--answer`).

## 3. Step 1 & 2 — Chunk, embed, and store in FAISS

```bash
python ingest.py --pdf richdadandpoordad.pdf --index-dir faiss_index
```

What this does:
- Loads the PDF page-by-page with `PyPDFLoader`
- Splits it into ~1000-character overlapping chunks with
  `RecursiveCharacterTextSplitter` (overlap keeps ideas from being cut
  in half at chunk boundaries)
- Embeds every chunk using OpenAI's `text-embedding-3-small` model
- Builds a FAISS **flat index** (`IndexFlatL2`) — exact nearest-neighbor
  search, no approximation, ideal for a single book-sized document
- Saves the index to `faiss_index/` so you only pay for embeddings once

## 4. Step 3 — Run a retrieval query

```bash
python query.py --index-dir faiss_index --query "What is the difference between an asset and a liability?"
```

This embeds your query with the same embedding model, then returns the
top 3 most similar chunks (with page numbers and similarity distance —
lower distance = more similar).

Optional flags:
```bash
# Return more chunks
python query.py --index-dir faiss_index --query "Why does Kiyosaki say your house is not an asset?" --k 5

# Also have gpt-4o-mini synthesize a final answer from the retrieved chunks
python query.py --index-dir faiss_index --query "What are the four ways to acquire assets?" --answer
```

## Files

| File | Purpose |
|---|---|
| `ingest.py` | Step 1 & 2: load, chunk, embed, save to FAISS |
| `query.py` | Step 3: embed query, retrieve top chunks, optional LLM answer |
| `requirements.txt` | Pinned dependencies |
| `.env.example` | Template for your API key |
| `faiss_index/` | Created after running `ingest.py` — the persisted vectorstore |

## Notes / things you can tweak

- **Chunk size/overlap**: `--chunk-size` and `--chunk-overlap` flags on `ingest.py`. Smaller chunks = more precise retrieval but less context per chunk.
- **Index type**: this uses FAISS's flat (exact) index for simplicity and accuracy. If you later ingest much larger corpora, you'd swap to an IVF index for speed at some accuracy cost.
- **Re-ingesting**: if you change chunk size or the PDF, delete `faiss_index/` and rerun `ingest.py` — the embeddings are baked into that folder.
- **Cost**: `text-embedding-3-small` is very cheap (~$0.02 per 1M tokens); a full book like this costs a few cents to embed once.
