---
trigger: always_on
---

# Public Package & Security Conventions

## 1. Subprocess & Security Hygiene

- Invoke `tgrep2` binaries exclusively with `subprocess.run([...], shell=False)` using argument lists; never pass unvalidated user strings to a shell.
- Never use `eval()`, `exec()`, `subprocess.getoutput()`, `subprocess.getstatusoutput()`, or `shell=True`.
- Read API credentials (`GEMINI_API_KEY`, `GOOGLE_API_KEY`) strictly from environment variables; never commit secrets, `.env` files, or personal paths.

## 2. Public Packaging & Git Hygiene

- Keep all public APIs (`TgrepOrchestrator`, `TgrepQueryGenerator`, `TgrepSemanticAnalyzer`) backward-compatible and documented in `docs/`.
- Ensure `setup.py` / `pyproject.toml` installs cleanly via `pip install .` on a fresh Linux environment with no external workspace assumptions.
- Never commit compiled C binaries (`bin/tgrep2-*`, `pytgrep2/bin/*`, `*.o`, `*.a`), temporary corpus outputs (`*.mrg`, `*.t2c` outside committed fixtures), or local query caches (`tgrep_query_cache.pkl.gz`).
- Run `make install && make test` (and `pytest` when Python modules change) before committing.
