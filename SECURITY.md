# Security Policy & Vulnerability Reporting

## Scope

This security policy covers **Latin NLP** (`Cappuccino-san/latin-translator`), including:
- The Python NLP pipeline and CLI (`src/latin_nlp/`)
- The FastAPI REST API and served web UI (`src/latin_nlp/api.py`, `web/`)
- The Manifest V3 Chrome extension (`extension/`)
- The curated lexicon and Virgil corpus loaders (`data/`)

---

## Supported Versions

Only the active release line receives security patches and dependency updates:

| Version | Supported          | Severity Classes Accepted |
| ------- | ------------------ | ------------------------- |
| 0.2.x   | :white_check_mark: | Critical, High, Medium    |
| < 0.2   | :x:                | None (End of Life)        |

---

## Reporting a Vulnerability

If you discover a security vulnerability (such as XSS in the web UI or bilingual reader, path traversal in corpus loading, ReDoS/DoS in request parsing, CORS/extension permission abuse, or a vulnerable dependency), please **do not open a public GitHub issue**.

### Private Disclosure Procedure

1. **GitHub Security Advisories (Preferred)**:
   - Open a private vulnerability report via the repository's **Security -> Advisories -> Report a vulnerability** page:
     `https://github.com/Cappuccino-san/latin-translator/security/advisories/new`
2. **Direct Maintainer Contact (Fallback)**:
   - Contact the repository maintainer (`@Cappuccino-san`) privately with the subject `[SECURITY] latin-translator - <Component> - <Brief Summary>`.

### Information to Include

- **Component Affected**: e.g., `src/latin_nlp/api.py`, `web/reader.html`, `extension/content.js`, or dependency package name.
- **Vulnerability Class**: XSS, injection, path traversal, denial of service, privilege/CORS bypass, or supply-chain exposure.
- **Reproduction Steps**: Minimal HTTP request, CLI command, or HTML/extension test case demonstrating the issue.
- **Impact Assessment**: What an attacker can achieve and under what conditions.
- **Suggested Fix**: Optional patch or mitigation ideas.

### Response SLAs

- **Initial Acknowledgement**: Within 48 hours.
- **Triage & Severity Assessment**: Within 5 business days.
- **Remediation & Patch Release**: Target within 14 business days for Critical/High issues and 30 days for Medium issues.
- **Coordinated Public Disclosure**: After a fix is released on `main`, with researcher credit in the release notes unless anonymity is requested.

---

## Secure Engineering Practices

- **Strict Input Validation**: All FastAPI endpoints enforce Pydantic v2 schemas and strict payload/range bounds (`MAX_TEXT_LENGTH`, `MAX_WORD_LENGTH`, book/line bounds) and HTML-escape rendered reader output (`html.escape`).
- **Offline Determinism**: Core tests and golden benchmarks execute 100% offline without external network calls or API secrets.
- **Automated Secret Scanning**: Every push and pull request runs a full-history Gitleaks secret scan in CI, backed by a local `.pre-commit-config.yaml` Gitleaks hook.
- **Automated Dependency Updates**: Dependabot monitors Python (`pip`) and GitHub Actions dependencies weekly.
