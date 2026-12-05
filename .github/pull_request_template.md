## Summary of Changes

Provide a concise overview of what changed, why it was needed, and how it affects the Latin NLP pipeline, lexicon, API, Web UI, or extension.

### Type of Change
- [ ] Bug fix (non-breaking change fixing a morphological, syntactic, API, or UI defect)
- [ ] New feature (non-breaking change adding rules, lexicon entries, endpoints, or UI features)
- [ ] Benchmark / Lexicon expansion
- [ ] Documentation / Community standards update
- [ ] CI/CD, security, or build tooling update

---

## Verification Checklist

Run the local verification suite before requesting review:

| Check | Command | Status |
| :--- | :--- | :--- |
| **Ruff Lint** | `ruff check src tests eval` | [ ] Pass |
| **Mypy Typecheck** | `mypy src/latin_nlp` | [ ] Pass |
| **Unit & API Tests** | `pytest -v` | [ ] Pass |
| **Golden Benchmark** | `python eval/evaluate.py` | [ ] Pass |
| **Aeneid 1.1-33 Regression** | `python eval/evaluate.py --aeneid` | [ ] Pass |
| **CLI Smoke Check** | `latin-nlp parse "Puella servum videt"` | [ ] Pass |

### Engineering Invariants
- [ ] All tests pass 100% offline with zero external network dependencies.
- [ ] Unknown tokens remain honestly flagged (`unknown=True`, `0.0` confidence) without fabricated glosses.
- [ ] No real secrets, tokens, or `.env` files were committed.

---

## Related Issues

Closes #
