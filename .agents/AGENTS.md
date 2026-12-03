# Agent Directives (`pytgrep2`)

`pytgrep2` is a standalone, public Python package (`python_requires >= 3.8`, MIT License) that bundles two refactored C `tgrep2` engines (`tgrep2-andreasvc` and `tgrep2-bwaldon`) and provides a Python pipeline for constituency parsing (`spaCy` + `benepar`), binary `.t2c` corpus indexing, structural tree search, and optional Google Gemini query generation and semantic analysis.

## Repository Layout

- `pytgrep2/`: Python package (`TgrepOrchestrator`, `TgrepQueryGenerator`, `TgrepSemanticAnalyzer`).
- `tgrep2-andreasvc-refactored/` & `tgrep2-bwaldon-refactored/`: Refactored C sources for the two `tgrep2` engines.
- `setup.py`, `pyproject.toml`, `Makefile`: Build C binaries into `bin/` and `pytgrep2/bin/` (and install the default `tgrep2` binary to `~/.local/bin/tgrep2` on `pip install`).
- `tests/`: Cross-engine C binary test suite (`tests/run_tests.py`) and Python unit tests (`pytest`).
- `demos/`, `examples/`, `docs/`: Usage examples and documentation.

## Build & Verification

```bash
# Compile both C engines into bin/ and run the C + Python test suites
make install
make test
pytest

# Or install as a Python package (compiles and bundles both binaries)
pip install -e .
```

## Key Invariants

- Invoke `tgrep2` strictly with argument arrays and `shell=False` (never `shell=True`).
- Keep `tgrep2 -m "%s:%h"` **1-based** sentence numbering (`SentenceNum` increments before matching each tree in `tgrep2.c`).
- Maintain identical query output across `tgrep2-andreasvc` and `tgrep2-bwaldon` and preserve stack buffer-overflow guards (`tests/run_tests.py`).
- Keep this repository completely self-contained and public-safe: do not introduce hardcoded local user paths, private hostnames, or external workspace dependencies.
