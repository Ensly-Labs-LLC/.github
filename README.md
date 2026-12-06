# .github

Organization-wide defaults for **Ensly Labs**:

- `profile/README.md`: the public org profile
- `PULL_REQUEST_TEMPLATE.md`, `ISSUE_TEMPLATE/`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`:
  apply to every repo that doesn't define its own
- `.github/workflows/`: **reusable workflows** called via `workflow_call`:
  - `python-ci.yml`: uv + ruff + mypy + pytest (matrix of Python versions)
  - `docker-build.yml`: Buildx build; pushes to Artifact Registry via WIF when asked to
  - `terraform-ci.yml`: fmt, validate, tflint, checkov

This repo is **public** so every repo, including public ones such as `ensly-connectors`, can call its workflows.
It contains no secrets and must never contain any.

Callers currently pin `@main`. Once things are stable, tag a release (e.g. `v1`) and pin callers to it.

Owner: @Ensly-Labs-LLC/platform
