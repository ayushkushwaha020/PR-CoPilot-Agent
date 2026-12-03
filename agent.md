# Repository Agent Ledger — `PR-CoPilot-Agent`

> Single-file repository ledger for AI agents and developers connected via GitHub.

## 1. Repository & Contact Metadata
- **Repository Name:** `PR-CoPilot-Agent`
- **GitHub URL:** https://github.com/ayushkushwaha020/PR-CoPilot-Agent
- **Default Branch:** `main`
- **Visibility:** Public
- **Primary Language:** Python
- **Description:** No repository description set on GitHub.
- **GitHub Created At:** `2026-08-19T18:41:45Z`
- **Last Pushed At:** `2026-10-03T18:03:42Z`

### Maintainer & Contributor Contacts
- `Ayush kushwaha <ayushkush880@gmail.com>`

## 2. Creation Details & Commit History
- **Total Commits (on `main` prior to ledger commit):** `7`
- **Initial Commit:** `16a4465` on `2026-08-20 00:17:03 +0530` by `Ayush kushwaha <ayushkush880@gmail.com>` — *chore: initialize repository*

### Commit Log
  1. `16a4465` | `2026-08-20 00:17:03 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | chore: initialize repository
  2. `1e9d010` | `2026-08-20 00:19:31 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | feat: add PR-CoPilot Phase 1 implementation
  3. `9778dbe` | `2026-08-22 13:54:59 +0530` | `Ayush Kushwaha <ayushkush880@gmail.com>` | test: improve database and webhook coverage
  4. `9ce1d19` | `2026-08-22 14:13:13 +0530` | `Ayush Kushwaha <ayushkush880@gmail.com>` | test: add GitHub client coverage
  5. `1d12b92` | `2026-08-22 16:15:39 +0530` | `Ayush Kushwaha <ayushkush880@gmail.com>` | test: add pull request processing coverage
  6. `6f9f554` | `2026-10-03 22:21:22 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | docs: add project links
  7. `d325822` | `2026-10-03 23:33:42 +0530` | `Ayush kushwaha <ayushkush880@gmail.com>` | docs: remove redundant self GitHub link

## 3. Commands & Scripts
```bash
pip install -r requirements.txt
python main.py
```

## 4. Repository Structure
- **Top-Level Entries:** `core/`, `dashboard/`, `tests/`, `.env.example`, `.gitignore`, `config.py`, `main.py`, `README.md`, `requirements.txt`, `start.bat`, `start.sh`
- `core/`: `__init__.py`, `ai_agent.py`, `database.py`, `github_client.py`, `indexer.py`
- `dashboard/`: `app.py`
- `tests/`: `test_core.py`, `test_github_client.py`

## 5. Architecture, Deployment & SEO Notes
- `requirements.txt` packages: `fastapi>=0.115,<1`, `uvicorn[standard]>=0.34,<1`, `PyGithub>=2.8,<3`, `python-dotenv>=1,<2`, `requests>=2.32,<3`, `pydantic>=2.10,<3`, `chromadb>=1.5,<2`, `llama-index-core>=0.14,<0.15`, `sentence-transformers>=5.6,<6`, `langchain>=1.3,<2`, `langchain-google-genai>=4.3,<5`, `streamlit>=1.45,<2`

## 6. README Excerpt
```markdown
# PR-CoPilot Agent

## Project Link

- **Hosted PR-CoPilot:** https://ayu-pr-pbl.onrender.com/ui/

Architecture preserved from the academic synopsis:

**GitHub Webhook → FastAPI → PyGithub → LlamaIndex chunking + ChromaDB RAG → parallel Security / Quality & Performance / Architecture agents → LangChain + Gemini → structured findings → GitHub inline review → SQLite → Streamlit**

## What this baseline fixes
- explicit `.env` loading
- webhook delivery idempotency
- asynchronous webhook processing
- private/public GitHub archive access
- LlamaIndex repository chunking
- persistent ChromaDB embeddings
- parallel LangChain/Gemini agents
- five severity levels
- changed-line validation for inline comments
- configurable COMMENT / REQUEST_CHANGES
- SQLite review history and live dashboard metrics

## Windows setup
```powershell
```
