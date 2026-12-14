# Latin NLP — Structured Latin Natural Language Processing & Translation

[![CI](https://github.com/Cappuccino-san/latin-translator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Cappuccino-san/latin-translator/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Cappuccino-san/latin-translator)](https://github.com/Cappuccino-san/latin-translator/releases)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688.svg?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Pydantic v2](https://img.shields.io/badge/Pydantic-v2-E92063.svg?logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)
[![Ruff](https://img.shields.io/badge/linter-ruff-D7FF64.svg?logo=ruff&logoColor=black)](https://docs.astral.sh/ruff/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Latin NLP** is a deterministic, rule-based Classical Latin Natural Language Processing pipeline, FastAPI web application, complete Virgil corpus explorer, CLI, and Manifest V3 Chrome extension that replaces opaque string lookups with a testable, auditable morphological and syntactic analyzer.

Rather than hallucinating fluent translations for unseen prose or poetry, Latin NLP enforces strict stage boundaries—lexical normalization, Whitaker-style stem-and-ending inflection generation, curated dictionary resolution, and transparent syntactic role assignment—backed by typed Pydantic v2 contracts and 100% offline deterministic verification.

---

## Quickstart

All tests, linters, CLI commands, and golden benchmarks execute **100% offline** with zero external API keys.

### 1. Install & Verify Locally

```bash
git clone https://github.com/Cappuccino-san/latin-translator.git
cd latin-translator

python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows PowerShell:
# .\.venv\Scripts\Activate.ps1

pip install -e ".[dev]"

# Run unit & FastAPI integration tests, linter, and static typecheck
pytest -v
ruff check src tests eval
mypy src/latin_nlp
```

### 2. Run the CLI

```bash
# Morphological analysis with enclitic splitting and confidence scoring
latin-nlp analyze "Arma virumque cano"

# Syntactic parsing (finite verb, subject agreement, direct objects, ablatives, AcI)
latin-nlp parse "Puella servum videt"

# Standalone lemmatization
latin-nlp lemmatize puellae

# Aeneid Book 1 (lines 1-33) coverage regression check (212/212 = 100%)
latin-nlp aeneid --passage all
```

### 3. Launch the Web UI & FastAPI Server

```bash
uvicorn latin_nlp.api:app --reload

# Interactive Web UI & Virgil Corpus Picker: http://127.0.0.1:8000/
# Full-Text Bilingual Reader:                http://127.0.0.1:8000/virgil/read?work=aeneid&book=1
# OpenAPI / Swagger Documentation:           http://127.0.0.1:8000/docs
```

---

## System Architecture

Latin NLP is organized into four decoupled core stages orchestrated by `src/latin_nlp/pipeline.py`, feeding typed Pydantic v2 models (`src/latin_nlp/schemas.py`) to four client interfaces:

1. **Lexer (`src/latin_nlp/lexer.py`)**: Tokenizes Latin text while preserving punctuation, normalizes macrons (`ā -> a`), and proposes trailing enclitic splits (`-que`, `-ve`, `-ne`) without prematurely guessing part of speech.
2. **Morphology Engine (`src/latin_nlp/morphology.py`)**: Pre-generates regular inflected forms across all 5 noun declensions, 1st/2nd and 3rd declension adjectives, and 4 verb conjugations (including syncopated poetic perfects and participles) into an O(1) reverse index, with authoritative irregular overrides and a longest-ending stemmer fallback.
3. **Curated Lexicon (`src/latin_nlp/lexicon.py` + `data/lexicon.json`)**: Loads 4,596 verified lemma entries and authoritative irregular tables, exposing a Whitaker-compatible contract (`docs/whitaker.md`) for future wordlist expansion.
4. **Syntax Parser (`src/latin_nlp/parser.py`)**: Identifies finite verbs, nominative subject agreement (plus implied 1st/2nd-person pronouns and vocative exclusion), ungoverned accusative direct objects, accusatives of duration under *per*, prepositional phrases, ablative absolutes, and indirect statements (*accusativus cum infinitivo*).

```mermaid
%%{init: {'flowchart': {'htmlLabels': false}}}%%
flowchart TD
    subgraph Clients["Client Interfaces"]
        CLI["CLI (latin-nlp / cli.py)"]
        WebUI["Web UI & Bilingual Reader (web/index.html, web/reader.html)"]
        Ext["Chrome Extension MV3 (extension/)"]
    end

    subgraph API["Service & Contract Layer"]
        FastAPI["FastAPI Application (api.py)"]
        Schemas["Typed Pydantic v2 Schemas (schemas.py)"]
    end

    subgraph Core["Deterministic 4-Stage NLP Pipeline (pipeline.py)"]
        Lexer["1. Lexer (lexer.py): Tokenize, Normalize Macrons, Split Enclitics"]
        Morph["2. Morphology (morphology.py): O(1) Reverse Index & Stemmer"]
        Lexicon["3. Lexicon Loader (lexicon.py): Stems & Authoritative Irregulars"]
        Parser["4. Syntax Parser (parser.py): Subject, Object, Ablatives, AcI"]

        Lexer --> Morph
        Lexicon --> Morph
        Morph --> Parser
    end

    subgraph Data["Curated Static Data & LRU Cache"]
        LexJSON["data/lexicon.json (4,596 Entries)"]
        Virgil["data/virgil/ (Aeneid, Eclogues, Georgics + PD Translations)"]
    end

    CLI --> Core
    WebUI -->|HTTP JSON| FastAPI
    Ext -->|HTTP JSON| FastAPI
    FastAPI --> Schemas
    FastAPI --> Core
    FastAPI -->|"@functools.lru_cache"| Virgil
    LexJSON --> Lexicon
```

---

## Engineering Differentiation

- **Deterministic Whitaker-Style Inflection Generation**: Rather than storing fragile hand-written word-to-gloss mappings, `MorphAnalyzer` generates legal paradigms from lemma stems and ending tables into an in-memory reverse index for O(1) lookup, tiered by explicit ranking scores (`1.00` irregular/exact, `0.95` generated regular, `0.90` enclitic split, `0.75` stemmer fallback, `0.00` unknown).
- **Strict No-Hallucination Guarantee**: Unseen tokens are explicitly flagged with `unknown=True` and `0.00` confidence. When analyzing custom Latin passages without a matched public-domain verse translation, the UI displays literal token glosses explicitly labeled as a reading aid—never fabricating fluent prose.
- **Auditable Grammatical Explanations**: Every syntactic decision (e.g., vocative address exclusion before an imperative, *per* + accusative of duration vs. direct object, ablative absolute pairing, *oratio obliqua* AcI detection) emits a structured, human-readable rule explanation surfaced in both CLI output and the Web UI's "Case Explained" column.
- **Hardened API & Zero-I/O Hot Path**: All 26 Virgil books and aligned public-domain translation files are cached in memory via `@functools.lru_cache`, while FastAPI endpoints enforce strict input length and line-range bounds (`400`/`404` JSON responses) and HTML-escape rendered bilingual reader output.
- **Automated Quality & Security Gates**: GitHub Actions runs Ruff linting, Mypy static typechecking, wheel/sdist packaging builds, Pytest integration suites, CLI/golden benchmark regressions across Python 3.11–3.13, and full-history Gitleaks secret scanning on every push and pull request.

---

## Web UI & Virgil Corpus Picker

The FastAPI server serves an interactive web interface directly at `http://127.0.0.1:8000/`:

1. **Virgil Corpus Browser (Sentence Picker)**:
   - **Work Selector**: Choose between *Aeneid* (Books I–XII), *Eclogues / Bucolica* (Poems I–X), or *Georgics* (Books I–IV).
   - **Dynamic Book & Line Range Selector**: Filter transcript lines by verse range (e.g., lines 1–15) and click any verse—or load a multi-line passage—directly into the analyzer.
2. **One-Click "Analyze & Parse"**:
   - Executes both morphological tokenization (`POST /analyze`) and syntactic role assignment (`POST /parse`) concurrently.
3. **Plain-English "Case Explained" Column**:
   - Explains Nominative subject agreement, Accusative direct objects / duration / AcI subjects, Ablative constructions (means, separation/agent, place where, time, ablative absolute), Vocative direct address, Genitive possession, and Dative indirect objects.
4. **Sequential Word-by-Word Reading Aid**:
   - Displays every Latin token with its literal dictionary gloss in natural word order, clearly distinguishing unknown tokens (`[unknown]`, `0.00` confidence).
5. **Public-Domain English Translation & Bilingual Reader (`/virgil/read`)**:
   - Displays credited public-domain verse translations (Theodore C. Williams 1910 for *Aeneid*; James Rhoades 1921 for *Eclogues* and *Georgics*) alongside a full-book parallel bilingual reader with per-line analyze and copy actions.

---

## Examples

### 1. Syntactic Parsing: Subject, Direct Object, Implied Pronouns

```bash
$ latin-nlp parse "Puella servum videt"
Puella servum videt
verb: videt (video)
subject: ['Puella'] -- Nominative Puella agrees in number (singular) with 3rd-person verb videt.
object: ['servum'] -- Accusative servum not governed by a preposition, so read as direct object(s) of videt.
```

```bash
$ latin-nlp parse "Arma virumque cano"
Arma virumque cano
verb: cano (cano)
subject: ['ego (implied, 1st person)'] -- Verb cano is 1 person, so the subject is the implied pronoun, not a nominative noun in the sentence.
object: ['Arma', 'virumque'] -- Accusative Arma, virumque not governed by a preposition, so read as direct object(s) of cano.
```

### 2. Complex Constructions: Accusative of Duration, AcI, & Ablative Absolute

```bash
$ latin-nlp parse "multosque per annos errarent"
verb: errarent (erro)
subject: [] -- No nominative token agreeing with the verb was found; the subject may be in another clause (common in poetry) or implied.
object: [] -- No ungoverned accusative found; the verb may be intransitive, copular, or its object may be in another clause.
prep phrase: multosque per annos [accusative of duration under per] -- per + accusative annos expresses duration of time ('through/for annos'), not a direct object or ablative of time.
```

```bash
$ latin-nlp parse "Musa, mihi causas memora, quo numine laeso"
verb: memora (memoro)
subject: ['tu (implied, 2nd person)'] -- Verb memora is 2 person, so the subject is the implied pronoun, not a nominative noun in the sentence.
object: ['causas'] -- Accusative causas not governed by a preposition, so read as direct object(s) of memora.
ablative: numine laeso [ablative absolute] -- Noun + participle both in the ablative, grammatically detached from the main clause.
```

---

## Complete Virgil Corpus & REST API Endpoints

The repository bundles the full Latin texts of Virgil's major works (26 files, 12,915 verse lines, 83,612 word tokens):
- **Aeneid**: Books I–XII (9,897 lines)
- **Eclogues / Bucolica**: Poems I–X (830 lines)
- **Georgics**: Books I–IV (2,188 lines)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Interactive Web UI translator and Virgil corpus picker |
| `GET` | `/health` | Service health and engine version check |
| `POST` | `/analyze` | Lexical tokenization and Whitaker-style morphological analysis |
| `POST` | `/parse` | Syntactic constituent parsing and case role assignment |
| `POST` | `/lemmatize` | Stem and dictionary lookup for a single word |
| `GET` | `/aeneid` | Aeneid Book 1 introductory passages (`1-11` or `12-33`) |
| `GET` | `/virgil/catalog` | Lists all bundled Virgil works, book counts, and line totals |
| `GET` | `/virgil` | Fetches Latin verse lines (`?work=aeneid&book=1&start=1&end=33`) |
| `GET` | `/virgil/translation` | Fetches aligned public-domain English verse translations |
| `GET` | `/virgil/read` | Full-text parallel bilingual reader HTML view |

See [`docs/API.md`](docs/API.md) for complete request/response schemas.

---

## Repository Structure

```text
latin-translator/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md         # Structured bug report template
│   │   └── feature_request.md    # Feature & lexicon request template
│   ├── workflows/
│   │   └── ci.yml                # Python 3.11-3.13 CI + Gitleaks full-history scan
│   ├── dependabot.yml            # Weekly pip & github-actions dependency updates
│   └── pull_request_template.md  # PR summary & verification checklist
├── .pre-commit-config.yaml       # Local Gitleaks, YAML/JSON, and Ruff pre-commit hooks
├── CODE_OF_CONDUCT.md            # Contributor Covenant v2.1
├── CONTRIBUTING.md               # Developer setup, test/lint commands, and PR guide
├── LICENSE                       # MIT License
├── SECURITY.md                   # Supported versions & vulnerability disclosure SLAs
├── pyproject.toml                # Packaging, dependencies, Ruff & Mypy configuration
├── README.md                     # Project documentation
├── src/latin_nlp/
│   ├── api.py                    # FastAPI application, CORS, LRU caches & validation
│   ├── cli.py                    # Command-line interface (`latin-nlp`)
│   ├── lexer.py                  # Stage 1: Tokenization, macron normalization, enclitics
│   ├── morphology.py             # Stage 2: Inflection tables, O(1) index, stemmer
│   ├── lexicon.py                # Stage 3: Curated lexicon loader & Entry models
│   ├── parser.py                 # Stage 4: Syntactic parser & case explanations
│   ├── pipeline.py               # Pipeline orchestration (`analyze_text`, `parse_text`)
│   └── schemas.py                # Typed Pydantic v2 request/response contracts
├── web/
│   ├── index.html                # Web UI translator & Virgil picker (`/`)
│   └── reader.html               # Bilingual full-text reader (`/virgil/read`)
├── extension/                    # Manifest V3 Chrome extension (service worker, content, popup)
├── data/
│   ├── lexicon.json              # 4,596 curated Latin vocabulary entries & irregulars
│   ├── aeneid/                   # Aeneid 1.1-11 and 1.12-33 regression texts
│   └── virgil/                   # Full Aeneid, Eclogues, Georgics & PD translations
├── eval/
│   ├── evaluate.py               # Precision/recall, golden benchmark & corpus coverage
│   └── golden.json               # 4,530 attested golden benchmark forms
├── docs/                         # API, Benchmark, Design, Aeneid, Virgil & Whitaker docs
└── tests/
    ├── test_aeneid.py            # Poetry morphology, ablative & coverage tests
    ├── test_api.py               # FastAPI TestClient integration tests
    └── test_morphology.py        # Ending tables, paradigms & syntax unit tests
```

---

## Test & Benchmark Results

```bash
# Run all 137 unit and FastAPI integration tests
pytest -q
# 137 passed

# Run the golden benchmark (4,530 attested forms across Batches 1-44)
python eval/evaluate.py
# Golden forms: 4530/4530 correct, 4530 analyzed
# Precision: 100.0%  Recall: 100.0%  F1: 100.0%

# Run Aeneid 1.1-33 poetry coverage regression
python eval/evaluate.py --aeneid
# Aeneid 1.1-11:   73/73 = 100%   unknown: []
# Aeneid 1.12-33:  139/139 = 100%  unknown: []
# Aeneid 1.1-33:   212/212 = 100%

# Run full Virgil corpus coverage report across all 26 books
python eval/evaluate.py --virgil
# Total Aeneid:   60,264 / 63,795 known (94.5%), unknown:  3,531
# Total Eclogues:  5,199 /  5,632 known (92.3%), unknown:    433
# Total Georgics: 13,154 / 14,185 known (92.7%), unknown:  1,031
# GRAND TOTAL:    78,617 / 83,612 known (94.0%), unknown:  4,995
```

### Limitations & Benchmark Caveat

- **In-distribution baseline**: The 4,530/4,530 (100% F1) golden benchmark and 100% Aeneid 1.1–33 coverage are in-distribution regression tests verifying internal paradigm consistency, not out-of-distribution accuracy on unseen Latin texts.
- **Coverage vs. Parse Accuracy**: Token coverage measures vocabulary recognition and inflection by the lexicon and morphology engine; it does not imply 100% end-to-end dependency parse accuracy on arbitrary poetic syntax.
- **Lexicon Scope**: The curated dictionary contains 4,596 verified entries recognizing **94.0%** of Virgil's 83,612 running tokens (up from 30.6% baseline). Unseen lemmas remain transparently marked unknown (`0.0` confidence).

---

## Source Credit

- **Virgil's Works (*Aeneid*, *Eclogues*, *Georgics*)**: Full Latin texts from the **Perseus Digital Library** (Tufts University), *The Bucolics, Aeneid, and Georgics of Virgil* (ed. J. B. Greenough, Ginn and Company, Boston, 1900), licensed under [CC BY-SA 3.0 US](https://creativecommons.org/licenses/by-sa/3.0/us/). Publius Vergilius Maro died in 19 BCE; the Latin text is in the public domain.
- **English Verse Translations (Public Domain)**:
  - *Aeneid* (Books I–XII): **Theodore C. Williams** (1910), Houghton Mifflin Co., Boston. Digitized by Perseus Digital Library (CC BY-SA 3.0 US).
  - *Eclogues* (Poems I–X) & *Georgics* (Books I–IV): **James Rhoades** (1921), *The Poems of Vergil*, Oxford University Press, London. Digitized by Perseus Digital Library (CC BY-SA 3.0 US).
  - Historic Reference: **John Dryden** (1697), Project Gutenberg #228.
  - See [`docs/virgil.md`](docs/virgil.md) for full corpus metadata.

---

## Governance, Licensing & Standards

Latin NLP is open-source software governed by the following repository standards:

- [LICENSE](LICENSE): MIT License — Copyright (c) 2025 Cappuccino-san.
- [SECURITY.md](SECURITY.md): Supported versions, private vulnerability reporting, and response SLAs.
- [CONTRIBUTING.md](CONTRIBUTING.md): Local setup, lint/typecheck/test workflows, branch naming, and PR guidelines.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): Contributor Covenant v2.1.
- [Issue Templates](.github/ISSUE_TEMPLATE/): Structured bug report and feature request templates.
- [Pull Request Template](.github/pull_request_template.md): Change summary and offline verification checklist.
- [Dependabot Configuration](.github/dependabot.yml): Automated weekly security and version updates for `pip` and `github-actions`.
