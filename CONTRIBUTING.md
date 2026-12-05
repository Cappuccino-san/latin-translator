# Contributing to Latin NLP

Thank you for your interest in contributing to **Latin NLP** (`Cappuccino-san/latin-translator`)! This project provides a deterministic, rule-based Latin NLP pipeline (lexer, Whitaker-style morphological analyzer, curated lexicon, and syntactic parser), a FastAPI web UI and Virgil corpus reader, a CLI, and a Manifest V3 browser extension.

---

## Code of Conduct

All contributors are expected to uphold the [Contributor Covenant v2.1](CODE_OF_CONDUCT.md). Please report unacceptable behavior privately to the repository maintainer (`@Cappuccino-san`).

---

## Local Development Setup

### Prerequisites

- **Python**: `>= 3.11`
- **Git**: for branch workflow and pre-commit hooks
- **pre-commit** (recommended): blocks accidental secrets and formatting regressions before commit

### Environment Setup

```bash
git clone https://github.com/Cappuccino-san/latin-translator.git
cd latin-translator

python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows PowerShell:
# .\.venv\Scripts\Activate.ps1

pip install -e ".[dev]"

# Optional: install local gitleaks + ruff pre-commit hooks
pip install pre-commit
pre-commit install
```

---

## Building, Linting, Typechecking & Testing

All tests and benchmarks run 100% offline and deterministically with zero external API keys:

```bash
# 1. Lint with Ruff
ruff check src tests eval

# 2. Static typecheck with Mypy
mypy src/latin_nlp

# 3. Run unit & FastAPI integration test suite
pytest -v

# 4. Run CLI smoke checks
latin-nlp analyze "Arma virumque cano"
latin-nlp parse "Puella servum videt"
latin-nlp lemmatize puellae
latin-nlp aeneid --passage all

# 5. Run golden morphology benchmark & Aeneid/Virgil coverage checks
python eval/evaluate.py
python eval/evaluate.py --aeneid
python eval/evaluate.py --virgil
```

To verify the Web UI and OpenAPI docs locally:

```bash
uvicorn latin_nlp.api:app --reload
# Web UI:       http://127.0.0.1:8000/
# OpenAPI Docs: http://127.0.0.1:8000/docs
```

---

## Code Standards & Design Principles

- **Honest Uncertainty**: Unknown tokens must be reported as `unknown=True` with `0.0` confidence; never fabricate glosses or translations.
- **Clean Stage Boundaries**: Keep the 4-stage pipeline decoupled (`lexer.py` -> `morphology.py` -> `lexicon.py` -> `parser.py`, wired only in `pipeline.py`).
- **Typed Contracts**: All API and pipeline boundaries must use typed Pydantic v2 models in `src/latin_nlp/schemas.py`.
- **Lexicon & Benchmark Discipline**: When adding entries to `data/lexicon.json`, add corresponding regression tests in `tests/` or attested forms in `eval/golden.json` and confirm `python eval/evaluate.py` maintains 100% golden accuracy.
- **Zero Secrets**: Never commit real tokens, credentials, or `.env` files.

---

## Branch Naming & Pull Request Guidelines

1. **Branch Naming**:
   - `feat/<short-description>` for new NLP rules, lexicon batches, or UI/API features
   - `fix/<short-description>` for morphology, parser, API, or extension bug fixes
   - `chore/<short-description>` for CI, packaging, dependencies, or documentation updates
2. **Commit Messages**:
   - Use Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`).
3. **Pull Request Checklist**:
   - Ensure `ruff check src tests eval`, `mypy src/latin_nlp`, `pytest -v`, and `python eval/evaluate.py` all pass locally.
   - Complete all sections of [`.github/pull_request_template.md`](.github/pull_request_template.md).
   - Keep PRs focused and atomic so reviewers can audit grammatical and syntactic changes clearly.
