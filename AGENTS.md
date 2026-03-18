# AGENTS.md

## Testing Requirements
All changes must pass `python test_environment.py` before committing.

Any code added to `src/` must include tests in `tests/` and pass:
`pytest tests/ -v`

## Secrets Policy
Do not include API keys, credentials, or raw hospital data in prompts or commits.

Never commit:
- `.env`
- `*.key`
- `*.pem`
- any patient or sensitive hospital records

## Scope Boundaries
Agents may modify:
- `src/` (data processing, analysis logic)
- `notebooks/` (exploration)

Agents must NOT modify without review:
- `requirements.txt`
- `setup.sh`
- `.gitignore`

## Reproducibility Standard
All AI-generated code must run locally before committing.

A task is only complete when:
- Environment runs (`test_environment.py`)
- Code executes without errors
- Results are reproducible