---
trigger: always_on
---

# Environment Setup

`pytgrep2` targets Linux (POSIX) with **Python 3.8+**, **GCC**, and **GNU Make**.

## Virtual Environment & Dependencies

- Use an active Python virtual environment (`venv`, `virtualenv`, or `conda`) rather than the system Python.
- Install in editable or standard mode with `pip install -e .` (or `pip install .`), which compiles both bundled `tgrep2` C binaries.
- Optional NLP / LLM runtime requirements:
  - spaCy model: `python -m spacy download en_core_web_sm`
  - Benepar model (`benepar_en3`): downloaded automatically on first use via `benepar.download("benepar_en3")`
  - Google Gemini features (`TgrepQueryGenerator`, `TgrepSemanticAnalyzer`): set `GEMINI_API_KEY` or `GOOGLE_API_KEY` in the environment (never hardcode or commit API keys).

## File Handling

- Use **UTF-8** encoding for all file I/O (`encoding="utf-8"`).
- Use **Unix line endings (LF, `\n`)** on all Python, C, Makefile, and Markdown files.
- Construct paths with `pathlib.Path` or `os.path.join()` and resolve package resources relative to `__file__` (never hardcode user home paths).
