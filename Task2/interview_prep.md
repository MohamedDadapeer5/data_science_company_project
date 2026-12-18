# Task 2 - Cyclone PDF Q&A Interview Guide

This is a small, local RAG prototype. It is not a full or live production system.

## 1. Project Summary

### What problem does this project solve?

Cyclone manuals are stored in many PDF files.
 It takes time to search all of them. 

This project searches the supplied PDFs first. 
It then gives an answer using text 
from those PDFs and includes citations.

### What did I build?

I built a local **Retrieval-Augmented Generation (RAG)** system.

It:

1. Reads text from PDF pages.
2. Splits the text into small sections.
3. Turns each section and the question into numbers called embeddings.
4. Uses FAISS to find the closest sections.
5. Gives the matching text and its PDF page as evidence.
6. Uses the evidence to make a short answer.
7. Says "no answer" when the evidence is not good enough.

### Main tools

| Tool | Use |
|---|---|
| Python | Runs the full project |
| pypdf | Reads text from PDF pages |
| Sentence-BERT | Turns text into embeddings |
| FAISS | Finds text that is close to the question |
| NumPy | Handles number arrays |
| Ollama | Runs Llama 2 on the local computer |
| Hugging Face FLAN-T5 | Optional answer model |
| JSON | Saves results |

The default answer type is extractive. This means it uses text from the PDFs.

The prototype does not use ChromaDB.

## 2. How the System Works

```text
11 cyclone PDF files
    |
Read each page
    |
Split text into 120-word sections
    |
Add 25 words of overlap
    |
Create an embedding for each section
    |
Store embeddings in FAISS
    |
Turn the question into an embedding
    |
Find up to 4 similar sections
    |
Remove weak matches
    |
Give an answer with PDF and page citations
```

Each section keeps:

- PDF file name
- Page number
- Section ID
- Section text
- Similarity score

If no section passes the similarity threshold, the system does not guess.

## 3. Evaluation

The test used three questions.

- It checked if expected keywords appeared in the answer.
- It checked if the answer had citations.
- It found four evidence sections for each question.

The keyword recall was:

- 0.667 for the first question
- 1.0 for the second question
- 1.0 for the third question

This is a small smoke test. It does not prove that every answer is correct.

A better test should be checked by a cyclone expert.

## 4. Limits

- It only uses meaning-based search. It may miss exact equipment codes or numbers.
- Scanned PDFs may not produce clean text.
- OCR is needed for scanned pages.
- A good similarity score does not always mean the text fully answers the question.
- A language model can still explain evidence incorrectly.
- Users must check citations, especially for safety decisions.
- Access control, document approval, and monitoring are not included in the prototype.

## 5. Interview Questions and Short Answers

### Q1. Tell me about this project.

**Answer:** I built a local RAG system for cyclone PDF manuals. It finds matching text and gives answers with PDF and page citations.

### Q2. What problem does RAG solve?

**Answer:** A normal language model may not know these manuals. It can create false technical details. RAG first searches the PDFs and uses the found text as evidence.

### Q3. How does the system work?

**Answer:** It reads PDF pages and splits the text into sections. It turns the sections and question into embeddings. FAISS finds the closest sections. It then gives an extractive answer or an optional generated answer.

### Q4. What is an embedding?

**Answer:** An embedding is a list of numbers that shows the meaning of text. Similar text has similar numbers.

### Q5. Why did you use Sentence-BERT?

**Answer:** Sentence-BERT turns questions and document text into embeddings. I used `all-MiniLM-L6-v2` because it is small and works well on a local computer.

### Q6. What does FAISS do?

**Answer:** FAISS stores all section embeddings. It quickly finds sections that are close to the question embedding.

### Q7. What is chunking?

**Answer:** Chunking means splitting a long document into small parts. Small parts are easier to search and read.

I use 120-word sections with 25 words of overlap. Overlap keeps some context when an idea crosses a section boundary.

### Q8. How do you keep the answer grounded in the documents?

**Answer:** The system gives the source text and citation. The optional Ollama prompt tells the model to use only that text. Users should still check the source, especially for safety questions.

### Q9. What happens if the documents do not have an answer?

**Answer:** The system returns a no-answer message. It does not make up a citation.

### Q10. Is Llama 2 required?

**Answer:** No. The default mode works without an LLM. Llama 2 through Ollama is optional. FLAN-T5 is also optional.

### Q11. What does the similarity score mean?

**Answer:** It shows how close the question embedding and section embedding are. A high score does not prove that the section fully answers the question.

### Q12. How did you test the system?

**Answer:** I tested three questions from the PDF corpus. I checked keyword recall and citation presence. This was only a smoke test.

### Q13. Why do you not send every PDF to the model?

**Answer:** The system sends only related sections. This gives the model less unrelated text and makes citations easier to check.

### Q14. What would you improve for production?

**Answer:** I would add:

- Search for exact words and search for meaning
- Reranking
- OCR for scanned PDFs
- Approved document version control
- User access control
- Expert-reviewed test cases
- Monitoring for errors, speed, and citation quality

### Q15. What is already implemented?

**Answer:** The prototype has PDF text reading, page-level text, overlapping sections, Sentence-BERT embeddings, FAISS search, citations, no-answer behavior, and optional answer generation.

Hybrid search, reranking, OCR, access control, and production monitoring are only design ideas for now.

## 6. Project Files

- [Project overview](./README.md)
- [Design notes](./notes.md)
- [Prototype code](./prototype/rag_prototype.py)
- [Prototype setup](./prototype/README.md)
- [Test results](./evaluation.json)
- [Architecture diagram](./architecture_diagram_updated.pptx)
