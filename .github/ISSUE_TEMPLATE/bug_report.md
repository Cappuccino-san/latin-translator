---
name: Bug Report
about: Report a defect in the Latin NLP pipeline, lexicon, API, Web UI, or extension
title: "[BUG]: "
labels: ["bug"]
assignees: ""
---

### Component Affected
- [ ] Lexer (`src/latin_nlp/lexer.py`)
- [ ] Morphology & Ending Tables (`src/latin_nlp/morphology.py`)
- [ ] Lexicon & Corpus Data (`data/lexicon.json`, `data/virgil/`)
- [ ] Syntax Parser (`src/latin_nlp/parser.py`)
- [ ] FastAPI REST API (`src/latin_nlp/api.py`)
- [ ] CLI (`src/latin_nlp/cli.py`)
- [ ] Web UI / Bilingual Reader (`web/`)
- [ ] Chrome Extension (`extension/`)

### Describe the Bug
A clear and concise description of what happened. For morphological or syntactic bugs, include the Latin input, observed output, and expected grammatical analysis.

### Latin Input / Reproduction Steps
1. Input text or command (e.g., `latin-nlp parse "Arma virumque cano"` or HTTP request):
2. Observed output:
3. Expected output:

### Environment
- **OS**: [e.g., Windows 11, Ubuntu 24.04, macOS 15]
- **Python Version**: [e.g., 3.11, 3.12, 3.13]
- **Browser** (if Web UI or Extension): [e.g., Chrome 131]

### Additional Context
Add stack traces, API JSON payloads, or screenshots here.
