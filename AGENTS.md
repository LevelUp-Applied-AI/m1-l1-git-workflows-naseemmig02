# AGENTS.md

This file defines the rules and expectations for AI-assisted contributions in this repository. The goal is to ensure that any code generated with AI tools remains secure, reproducible, and consistent with the project structure.

---

## 1. Testing Requirements

Before committing any AI-assisted change, the environment validation script must pass.

Required checks:

- Run the environment validation script:

```bash
python test_environment.py
```

Expected output:

```
Environment OK
```

- If new Python code is added in the future (for example inside `src/`), it must include corresponding tests inside the `tests/` directory.
- When tests exist, contributors must run:

```bash
pytest tests/ -v
```

- No AI-generated code should be committed if the environment check fails.

This ensures that all contributors can reproduce the environment successfully.

---

## 2. Secrets Policy

Sensitive information must **never** appear in prompts, generated code, or committed files.

Do NOT include:

- API keys
- Database credentials
- Personal data
- Private file paths
- Raw hospital admission datasets

The following files must **never be committed**:

```
.env
*.key
*.pem
*.env.local
```

Additionally:

- The `data/` directory contains datasets and must **not be tracked by Git**.
- AI prompts should never contain raw hospital data or patient information.

---

## 3. Scope Boundaries

AI agents are allowed to assist with development, but only within specific areas of the repository.

AI agents **may edit**:

- `README.md` (documentation improvements)
- `src/` (future production code)
- `notebooks/` (exploratory analysis)
- `tests/` (test creation)

AI agents **must not modify without human review**:

- `requirements.txt` (dependency changes must be reviewed)
- `.gitignore` (to avoid accidentally ignoring important files)
- `setup.sh` (environment automation scripts)
- `test_environment.py` (this file is used by the autograder)

Changes to these files must be reviewed and tested locally before committing.

---

## 4. Reproducibility Standard

All AI-assisted changes must follow a **local-first validation rule**.

A change is considered complete only when:

1. The repository can be cloned.
2. The virtual environment can be created and activated.
3. Dependencies install successfully:

```bash
pip install -r requirements.txt
```

4. The validation script runs successfully:

```bash
python test_environment.py
```

Expected output:

```
Environment OK
```

AI-generated code must always be **tested locally before committing or pushing**.

“The AI generated it” is **not** a valid justification for untested code.