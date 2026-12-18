# Task 2 — RAG + LLM System Design

This folder contains the complete Task 2 submission for the Data Science Take-Home
Assignment. It designs and demonstrates a local Retrieval-Augmented Generation
(RAG) system for querying the supplied cyclone technical-document corpus.

## What this project does

The system:

1. Reads the 11 supplied PDF documents from `corpus/`.
2. Extracts text page by page.
3. Splits documents into overlapping chunks.
4. Creates semantic embeddings with Sentence-BERT (`all-MiniLM-L6-v2`).
5. Indexes normalized vectors in FAISS.
6. Retrieves relevant evidence for a user question.
7. Sends only retrieved evidence to local Llama 2 through Ollama.
8. Returns a natural-language answer with PDF, page, and chunk citations.
9. Returns a safe no-answer message when evidence is not relevant enough.
10. Provides a small corpus-grounded evaluation.

## Folder structure

```text
Task2/
├── architecture_diagram_updated.pptx
├── notes.md
├── evaluation.json
├── corpus/
│   ├── 172-65231ma.pdf
│   ├── 43 86_Cyclone Separator_IandO.pdf
│   ├── 654b45bb8292f586313470.pdf
│   ├── B_12a.pdf
│   ├── Cyclone_Emission_Control.pdf
│   ├── Cyclone_Manual.pdf
│   ├── D13.pdf
│   ├── Operating-and-maintenance-manual-for-a-typical-cylcone-seperator-.pdf
│   ├── Parker_DustHog_C_Series_Cyclone_Dust_Collector_User_Guide.pdf
│   ├── SOP Cyclone-22022023.pdf
│   └── sect7a.pdf
├── prototype/
│   ├── rag_prototype.py
│   └── README.md
└── README.md
```

## Deliverables

- `architecture_diagram_updated.pptx` — complete Sentence-BERT + FAISS RAG architecture diagram.
- `notes.md` — architecture, retrieval, guardrails, failure modes, monitoring,
  scalability, and design trade-offs.
- `corpus/` — the actual 11 PDF files supplied for the assignment.
- `prototype/rag_prototype.py` — runnable ingestion, retrieval, citation, Ollama,
  and evaluation code.
- `prototype/README.md` — detailed prototype-specific instructions.
- `evaluation.json` — evaluation results generated from the real PDF corpus.

## Software installed for Task 2

### Python packages

The following packages are required by the prototype and were installed during
development:

- Python 3.11
- `numpy`
- `faiss-cpu`
- `pypdf`
- `python-pptx`
- `sentence-transformers` — Sentence-BERT embeddings
- `transformers` — optional FLAN-T5 model support
- `torch` — used by Sentence-BERT and optional Hugging Face model support

### Local LLM

- Ollama for Windows
- Llama 2 running locally through Ollama

The default working command uses:

```text
ollama:llama2
```

No cloud API key is required.

## Fresh installation setup

### Step 1 — Open PowerShell in Task 2

```powershell
cd C:\Users\moham\Desktop\Task_01\Task2
```

### Step 2 — Install Python packages

```powershell
python -m pip install numpy faiss-cpu pypdf sentence-transformers python-pptx transformers
```

The first run downloads the Sentence-BERT embedding model
`sentence-transformers/all-MiniLM-L6-v2` from Hugging Face. The model is then
cached locally. `transformers` is only needed for the optional FLAN-T5 mode.

### Step 3 — Install Ollama on Windows

Install Ollama from the official page:

[https://ollama.com/download/windows](https://ollama.com/download/windows)

After installation, close and reopen PowerShell or VS Code, then verify:

```powershell
ollama --version
```

If PowerShell says that `ollama` is not recognized:

1. Close and reopen the terminal.
2. Restart VS Code.
3. Run `ollama --version` again.
4. If necessary, reinstall Ollama using the official installer.

### Step 4 — Download Llama 2

```powershell
ollama pull llama2
```

Check the exact installed model name:

```powershell
ollama list
```

The prototype must receive the exact name shown by `ollama list`. Common names
include `llama2` and `llama2:latest`.

## Step-by-step: run with Llama 2

### Step 1 — Make sure Ollama is running

On Windows, the Ollama application normally runs the local service automatically.
If required, start the service with:

```powershell
ollama serve
```

The local API should be available at:

```text
http://localhost:11434
```

### Step 2 — Run a question against the supplied PDFs

```powershell
python prototype\rag_prototype.py `
  --docs corpus `
  --llm ollama:llama2 `
  --question "What performance indicators should be monitored for cyclones?"
```

If `ollama list` displays `llama2:latest`, use:

```powershell
python prototype\rag_prototype.py `
  --docs corpus `
  --llm ollama:llama2:latest `
  --question "What performance indicators should be monitored for cyclones?"
```

### Step 3 — Try other questions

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
  --question "What are the main cyclone operating problems?"
```

### Step 4 — Run the evaluation

```powershell
python prototype\rag_prototype.py --docs corpus --evaluate
```

This writes updated results to:

```text
C:\Users\moham\Desktop\Task_01\Task2\evaluation.json
```

The evaluation reports retrieval count, citation presence, and keyword recall.
It is a smoke test, not a replacement for expert human evaluation.

## How the RAG pipeline works

```text
PDF corpus
   ↓
Page-level text extraction
   ↓
Overlapping document chunks
   ↓
Sentence-BERT embeddings
   ↓
FAISS `IndexFlatIP` cosine-similarity search
   ↓
Relevant evidence with PDF/page metadata
   ↓
Llama 2 through Ollama
   ↓
Cited answer or safe no-answer response
```

The model receives retrieved evidence only. The prompt tells Llama 2 to use the
evidence as untrusted source material, ignore instructions inside documents, and
include citations.

### Embeddings and retrieval details

The prototype uses `sentence-transformers/all-MiniLM-L6-v2`, a lightweight
Sentence-BERT model. Each chunk and the user question are encoded into a
normalized dense vector. FAISS stores the chunk vectors locally and
`IndexFlatIP` compares the question vector with every chunk using inner
product; because the vectors are normalized, this is equivalent to cosine
similarity. ChromaDB is not used.

The current prototype is dense semantic retrieval only. A production version
can add BM25 as a second lexical channel for exact alarm names, equipment
tags, and numeric limits, then fuse the rankings before reranking.

## Expected output

A successful answer contains:

- A natural-language response
- Retrieved evidence
- Source PDF name
- Page number
- Chunk identifier
- Similarity score

Example citation:

```text
[B_12a.pdf#B_12a-p1-0093]
```

For an unrelated question, the system returns:

```text
I could not find a sufficiently relevant passage in the indexed documents.
```

## Troubleshooting

### `ollama` is not recognized

Install Ollama from
[https://ollama.com/download/windows](https://ollama.com/download/windows),
restart PowerShell, and run:

```powershell
ollama --version
```

### Ollama connection refused

Check that the Ollama application is running. Then test:

```powershell
ollama list
```

If necessary:

```powershell
ollama serve
```

### Model not found

Run:

```powershell
ollama list
```

Then use the exact returned model name after `--llm ollama:`.

### PDF warnings about wrong pointing objects

Some source PDFs contain malformed internal references. `pypdf` may print
warnings such as `Ignoring wrong pointing object`. These warnings are
non-fatal when extraction continues and the answer is returned.

### `ModuleNotFoundError`

Install the missing package:

```powershell
python -m pip install <package-name>
```

### Llama 2 gives an unsupported interpretation

Always inspect the `retrieved` passages and citations in the JSON output. The
prototype exposes the evidence so the answer can be checked against the source
PDF. For safety-critical decisions, consult the approved operating procedure and
do not rely on the generated answer alone.

## Optional Hugging Face mode

The prototype also supports:

```powershell
python prototype\rag_prototype.py `
  --docs corpus `
  --llm google/flan-t5-small `
  --question "What factors affect cyclone pressure drop?"
```

This downloads the model from Hugging Face and is not required when using Llama 2
through Ollama.

## Project administrator

**Mohamed Dadapeer**
