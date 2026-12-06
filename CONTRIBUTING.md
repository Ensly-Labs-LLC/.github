# Contributing to Ensly Labs

## Workflow

1. Branch from `main` (`feat/...`, `fix/...`, `chore/...`).
2. Keep PRs small and focused. Fill in the PR template.
3. CI must be green. A CODEOWNER must approve.
4. Squash-merge to `main`.

## Repositories

| Repo | Purpose |
|---|---|
| `ensly-contracts` | Shared schemas and interfaces (semver). The **only** way packages talk to each other. |
| `ensly-core` | Connect, Context, Guard, API |
| `ensly-ml` | Features, twin models, pipelines, evaluation |
| `ensly-agents` | Agent workflows, MCP server, prompts, evals |
| `ensly-analytics` | dbt on BigQuery |
| `ensly-infra` | Terraform for GCP |
| `ensly-connectors` | Open-source protocol adapters |
| `ensly-research` | Notebooks and experiments |

## Python conventions

- Python 3.12, [`uv`](https://docs.astral.sh/uv/) for dependencies (`pyproject.toml` + `uv.lock`)
- `ruff` for lint and format, `mypy` for types, `pytest` for tests
- `src/` layout
- Install hooks once per clone: `uvx pre-commit install`

```bash
uv sync
uv run ruff check . && uv run ruff format --check .
uv run mypy src
uv run pytest
```

## Rules

- **Never commit secrets, keys, credentials, or customer/patient data.** `gitleaks` runs in pre-commit.
  Use GitHub Actions secrets and variables, and GCP Workload Identity Federation (no JSON keys).
- Never import another repo's internals. Depend on `ensly-contracts`.
- Any change that can cause a real-world action must go through Guard (limits, approval, audit) and
  must come with an eval or test.

## Reusable CI

Repos call shared workflows from this repo:

```yaml
jobs:
  ci:
    uses: Ensly-Labs-LLC/.github/.github/workflows/python-ci.yml@main
```

See `.github/workflows/` for `python-ci.yml`, `docker-build.yml`, and `terraform-ci.yml`.
