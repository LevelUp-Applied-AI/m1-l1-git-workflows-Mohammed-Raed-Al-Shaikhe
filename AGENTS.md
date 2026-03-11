# AGENTS.md

## Testing Requirements

All changes must pass `python test_environment.py` before committing.

Any code added to `src/` must include tests inside the `tests/`
directory and must pass:

pytest tests/ -v

## Secrets Policy

Never include API keys, passwords, database credentials,
or private data inside prompts or commits.

Files that must NEVER be committed:

- `.env`
- `*.key`
- `*.pem`
- raw data files

## Scope Boundaries

Agents may modify files in:

- `src/`
- `notebooks/`

Agents must NOT modify:

- `requirements.txt` without human approval
- `setup.sh` unless it is tested locally
- `.gitignore` unless confirming it doesn't exclude source code

## Reproducibility Standard

All AI-assisted changes must run locally before committing.

A change is considered complete only if:

1. It runs successfully locally
2. It passes `test_environment.py`
3. Any new code has corresponding tests

AI-generated code must always be verified by running it locally.
