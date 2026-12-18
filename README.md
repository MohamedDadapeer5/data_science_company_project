# Mohamed Dadapeer Data Science Project

This package contains the completed assignment work for Task 1 and Task 2.

## Included folders

- `Task1/` — cyclone machine data analysis notebook, outputs, plots, and generated CSV files.
- `Task2/` — RAG + LLM system design, PDF corpus, architecture diagram, notes, prototype, and evaluation output.

## Project admin

Project administrator: Mohamed Dadapeer

## How to use this archive

1. Extract the archive in a folder of your choice.
2. Open `Task1/task1_analysis.ipynb` and run the notebook in Jupyter or VS Code.
3. Open `Task2/prototype/README.md` for local setup and execution instructions.
4. If you want to run the Task 2 prototype manually, use:

```powershell
cd Task2
python prototype\rag_prototype.py --docs corpus --question "What performance indicators should be monitored for cyclones?"
```

For the Llama 2 local generation mode:

```powershell
cd Task2
python prototype\rag_prototype.py --docs corpus --llm ollama:llama2 --question "What performance indicators should be monitored for cyclones?"
```

## Notes

- Python 3.11 or newer is recommended.
- Ollama must be installed and running for local Llama 2 generation.
- The project uses the supplied PDF corpus in `Task2/corpus/`.
- Some PDFs emit harmless `pypdf` warnings for malformed internal references; these can be suppressed with:

```python
import logging
logging.getLogger("pypdf").setLevel(logging.ERROR)
```

This archive is ready to review, run, and submit.

## Project administrator

**Mohamed Dadapeer**