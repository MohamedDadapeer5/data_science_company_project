# RAG Prototype — Beginner Setup Guide

This is the runnable prototype for Task 2. It reads the real cyclone PDF corpus,
retrieves relevant passages with Sentence-BERT embeddings in FAISS, and
generates a cited answer with local Llama 2 through Ollama.

## Before you start

You need:

- Windows PowerShell
- Python 3.11 or newer
- Ollama for Windows
- Llama 2 installed in Ollama
- The PDF files in `..\..\corpus`

## What is installed

### Required Python packages

```text
numpy
faiss-cpu
pypdf
sentence-transformers
```

### Optional Python packages

These are only required for optional Hugging Face FLAN-T5 answer generation or
for regenerating the PowerPoint architecture diagram:

```text
transformers
python-pptx
```

Install everything with:

```powershell
python -m pip install numpy faiss-cpu pypdf sentence-transformers transformers python-pptx
```

## Project paths

When this README says `Task2`, it means:

```text
C:\Users\moham\Desktop\Task_01\Task2
```

The prototype file is:

```text
C:\Users\moham\Desktop\Task_01\Task2\prototype\rag_prototype.py
```

The real PDFs are:

```text
C:\Users\moham\Desktop\Task_01\Task2\corpus
```

## Step 1 — Open the correct folder

```powershell
cd C:\Users\moham\Desktop\Task_01\Task2
```

## Step 2 — Install and verify Ollama

Install Ollama from:

[https://ollama.com/download/windows](https://ollama.com/download/windows)

Close and reopen PowerShell after installation. Verify:

```powershell
ollama --version
```

Download Llama 2:

```powershell
ollama pull llama2
```

Check the exact model tag:

```powershell
ollama list
```

If the output shows `llama2:latest` rather than `llama2`, use `llama2:latest`
in the commands below.

## Step 3 — Make sure Ollama is running

The Ollama Windows application normally starts its local API automatically. If
the API is not running, use:

```powershell
ollama serve
```

The API must be available at:

```text
http://localhost:11434
```

## Step 4 — Run a question with local Llama 2

The first run downloads and caches the
`sentence-transformers/all-MiniLM-L6-v2` embedding model.

Use the model name shown by `ollama list`:

```powershell
python prototype\rag_prototype.py `
  --docs corpus `
  --llm ollama:llama2 `
  --question "What performance indicators should be monitored for cyclones?"
```

The response contains:

- `answer` — Llama 2’s grounded response
- `citations` — source PDF, page, chunk ID, and score
- `retrieved` — the exact evidence sent to the model

## How embeddings and retrieval work

The prototype uses Sentence-BERT (`sentence-transformers/all-MiniLM-L6-v2`) to
convert every document chunk and the question into normalized dense vectors.
FAISS stores the chunk vectors in a local `IndexFlatIP` index. The question is
then compared with all chunk vectors; normalized inner product is cosine
similarity, so the highest-scoring chunks are returned. ChromaDB is not used.

You can select another compatible Sentence-BERT model:

```powershell
python prototype\rag_prototype.py `
  --docs corpus `
  --embedding-model sentence-transformers/all-MiniLM-L6-v2 `
  --question "What factors affect cyclone pressure drop?"
```

## Step 5 — Ask more questions

```powershell
python prototype\rag_prototype.py `
  --docs corpus `
  --llm ollama:llama2 `
  --question "What factors affect cyclone pressure drop?"
```

```powershell
python prototype\rag_prototype.py `
  --docs corpus `
  --llm ollama:llama2 `
  --question "What are common operational problems in cyclones?"
```

## Step 6 — Run the evaluation

```powershell
python prototype\rag_prototype.py --docs corpus --evaluate
```

The results are written to:

```text
..\evaluation.json
```

The evaluation uses questions grounded in the actual supplied PDFs and reports
keyword recall and whether citations were returned.

## Run without an LLM

If Ollama is unavailable, you can still test retrieval and citation behavior:

```powershell
python prototype\rag_prototype.py `
  --docs corpus `
  --question "What performance indicators should be monitored for cyclones?"
```

This uses the deterministic extractive answerer.

## Optional Hugging Face model

To use FLAN-T5 instead of Ollama:

```powershell
python prototype\rag_prototype.py `
  --docs corpus `
  --llm google/flan-t5-small `
  --question "What factors affect cyclone pressure drop?"
```

The first run downloads FLAN-T5. Llama 2 through Ollama remains the primary
configured answer-generation model. Changing the answer model does not change
the Sentence-BERT retrieval stage.

## How citations work

Every retrieved chunk stores:

- Source PDF filename
- PDF page number
- Chunk ID
- Similarity score
- Extracted text

The score is the cosine similarity between the question embedding and the
chunk embedding.

Example:

```text
[B_12a.pdf#B_12a-p1-0093]
```

Always check the retrieved text before relying on an answer for an operational
or safety decision.

## Safe no-answer behavior

For a question unrelated to the corpus, the prototype returns a message saying
that it could not find a sufficiently relevant passage. It does not create a
fabricated citation.

## Troubleshooting

### `ollama` is not recognized

Install Ollama, restart PowerShell, and run:

```powershell
ollama --version
```

### `ollama list` does not show Llama 2

Run:

```powershell
ollama pull llama2
ollama list
```

### Connection refused at port 11434

Start the Ollama application or run:

```powershell
ollama serve
```

### PDF warnings

Warnings such as `Ignoring wrong pointing object` are emitted by `pypdf` for
some malformed PDF internals. If extraction continues and JSON output is
produced, processing completed successfully.

### Missing Python package

Run:

```powershell
python -m pip install numpy faiss-cpu pypdf sentence-transformers transformers python-pptx
```

## Project administrator

**Mohamed Dadapeer**
