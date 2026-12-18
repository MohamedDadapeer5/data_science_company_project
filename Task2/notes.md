# Task 2 — RAG + LLM System Design

## 1. Architecture

See [`architecture_diagram_updated.pptx`](./architecture_diagram_updated.pptx). The proposed flow is:

`Google Drive / document upload → ingestion queue → PDF/text extraction → cleaning and metadata → structure-aware chunking → embeddings + BM25 index → hybrid retrieval → reranking → policy/quality gate → open LLM → cited answer + source snippets → evaluation and monitoring`.

### Ingestion and preprocessing

Documents are fetched incrementally using a file checksum and version ID. Text extraction retains page, heading, table, and document-version metadata. Scanned pages go through OCR with an explicit low-confidence flag. Boilerplate headers/footers are removed only when repeated across pages; safety instructions and numerical limits are never discarded.

### Chunking

Use section-aware chunks of approximately 400–700 tokens with 60–100 token overlap. Keep tables and procedures intact where possible, and attach the parent heading, page, document version, and access-control tags to every chunk. The prototype uses 120-word chunks with 25-word overlap to stay lightweight.

### Embeddings and index

The prototype and production default use the Hugging Face model
`sentence-transformers/all-MiniLM-L6-v2` (or a stronger multilingual model if
the corpus requires it). Store normalized embeddings in FAISS for a local
prototype; use a managed vector store or sharded FAISS service when scale
requires it. Maintain a BM25 index as a lexical channel because exact alarm
names, equipment tags, and numeric limits are often poorly served by dense
retrieval alone.

### Retrieval

Retrieve 20 candidates from dense search and 20 from BM25, fuse rankings with reciprocal-rank fusion, then rerank the top 20 with a cross-encoder. Apply metadata filters before retrieval for document version, plant, role, and safety classification. Return the top 4–6 chunks with scores and source snippets.

## 2. Guardrails and failure modes

* **No relevant answer:** reject the answer when the fused/reranked score is below a calibrated threshold or sources disagree materially. Return “I could not find a sufficiently relevant passage” plus a request to clarify or provide the correct manual.
* **Hallucination control:** the generation prompt requires answers only from supplied context, prohibits unsupported numerical claims, and requires citations in the format `[document#chunk]`. A post-generation checker verifies that every citation exists and that cited snippets were retrieved.
* **Conflicting documents:** show the conflicting versions and prefer the current approved version according to metadata; never silently merge contradictory limits.
* **Sensitive queries:** enforce role-based metadata filters, redact credentials and personal information before indexing, block requests for bypassing interlocks or safety controls, and audit denied requests.
* **Prompt injection in documents:** treat retrieved text as untrusted evidence, not instructions. Delimit it, strip executable markup, and tell the model to ignore instructions embedded in source documents.
* **Monitoring:** track recall@k, precision@k, MRR, no-answer rate, citation validity, answer faithfulness, latency, token cost, index freshness, and user escalation/correction rate.

## 3. Scalability and cost

For a 10× document increase, use asynchronous ingestion, content-addressed deduplication, batched embedding, sharded indexes, and a metadata database. For 100+ concurrent users, keep retrieval stateless behind an API, cache repeated query embeddings/results, batch GPU inference, and use a queue with backpressure. Keep the LLM on a quantized CPU/GPU service, scale it separately from retrieval, and route low-risk FAQ queries to a smaller model. Store source documents in object storage and keep only searchable metadata and vectors in the retrieval tier.

## 4. Prototype trade-offs

The prototype uses normalized Sentence-BERT embeddings from
`sentence-transformers/all-MiniLM-L6-v2` in a local FAISS `IndexFlatIP` index,
with an extractive answerer by default. This provides semantic retrieval for
paraphrased questions, while remaining small enough for local execution. The
first run downloads model weights and later runs use the local cache. The
requested local generative path is `--llm ollama:llama2:7b`, which calls
Ollama's local `/api/generate` endpoint and sends only retrieved evidence.
`--llm google/flan-t5-small` remains available as an alternative. Production
should add BM25 hybrid retrieval, reranking, access control, and a faithfulness
evaluation set.

## 5. Evaluation plan

The included smoke evaluation checks keyword recall and citation presence for three questions. A real acceptance set should contain expert-labeled relevant chunks, expected answer points, safety-critical questions, no-answer questions, and document-version conflicts. Report retrieval recall@5 separately from answer faithfulness; a fluent answer is not evidence that retrieval was correct.

## Community-informed design rationale

Practitioner write-ups commonly recommend starting with a small, explicit pipeline (chunk → embed → FAISS → retrieve → answer) before adding orchestration complexity. They also repeatedly warn that naive retrieval and weak chunking create irrelevant context and hallucinations. This design therefore keeps the prototype small but makes citations, no-answer behavior, metadata, hybrid retrieval, reranking, and monitoring first-class production components.
