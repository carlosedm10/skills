---
name: github-actions
description: Creates GitHub Actions workflows that delegate all lint, test, and build steps to Makefile targets for local/CI parity. Use when adding CI/CD, creating .github/workflows, or setting up PR checks and main-branch releases for scaffolded projects.
---

# GitHub Actions

## Hard rule

**Workflows must never duplicate lint/test/build commands.** Every CI step calls `make <target>`. If CI needs a new step, add a Makefile target first (see **makefile-operations**), then reference it in the workflow.

This guarantees local dev and CI run identical commands.

## Required Makefile targets (CI contract)

Before creating workflows, verify the project Makefile exposes:

| Target | CI usage |
|--------|----------|
| `make build` | Build Docker images, when the checks run inside them |
| `make lint` | Lint backend + frontend |
| `make test` | Test backend + frontend |
| `make up` | Start what the tests need: the whole stack, or only the database |
| `make down` | Tear down stack |

If any target is missing, create it via **makefile-operations** before writing workflows.

## Scaffold workflow

1. **Read** the project `Makefile` to identify available targets.
2. **Create** `.github/workflows/ci.yml` for PR/push checks.
3. **Create** `.github/workflows/main.yml` (optional) for main-branch builds.
4. **Verify** every `run:` step in YAML is `make <target>` — no bare `uv run`, `bun run`, `pytest`, or `ruff` commands.

## CI architecture

```mermaid
flowchart LR
  push[Push / PR] --> checkout[Checkout]
  checkout --> setup[Setup Docker]
  setup --> build["make build"]
  build --> up["make up"]
  up --> lint["make lint"]
  lint --> test["make test"]
  test --> down["make down"]
```

The build step is optional. Checks that run on the runner itself, with only the database in a
container, are often much faster; **ci-cd** explains when.

## Workflow templates

See [reference.md](reference.md) for full YAML files.

### ci.yml (PR + push)

Triggers on `pull_request` and `push` to `main`. If a deploy workflow already runs or reuses this
CI, drop the `push` trigger: the same commit would be tested twice. Runs:

1. `make build`
2. `make up`
3. `make lint`
4. `make test`
5. `make down` (always, via `if: always()`)

### main.yml (optional — main branch)

Triggers on `push` to `main`. Runs:

1. `make build`
2. Additional release/deploy targets if defined in Makefile (e.g. `make release`)

## Secret management in CI

| Scenario | Approach |
|----------|----------|
| Lint/test (PR checks) | No env file: Makefile `?=` defaults or a workflow `env:` block with safe values (**env-secrets**) |
| Production deploy | GitHub Secrets → `env:` block on workflow/job; never commit to repo |
| Custom CI env assembly | Add `make ci-env` target first, then call it from workflow |

Rules:

- Never log secret values in CI output.
- Never put secrets in `.envrc` or committed files.
- If a Makefile target needs production secrets, inject them as workflow `env:` vars before `make` — still no inline tool commands.

See **env-secrets** for the full local/CI/production secret layers.

## Rules for workflow YAML

1. **No inline tool commands** — only `make <target>`.
2. **Use `docker compose`** via Makefile, not directly in YAML (except Docker setup step).
3. **Always tear down** with `make down` in a final step with `if: always()`.
4. **Set env vars** from GitHub Secrets via workflow `env:` only when the Makefile target expects them — do not pass secrets to ad-hoc commands.
5. **Pin action versions** (`actions/checkout@v4`, `docker/setup-buildx-action@v3`). Leave the buildx action out on self-hosted runners: each run leaves a builder and a large volume behind.
6. **Use `-T` flag** is handled inside Makefile targets (`exec -T`), not in workflow YAML.

## Adding a new CI step

When the user requests a new CI check (e.g. type checking, security scan):

1. Add a Makefile target: `typecheck-backend`, `typecheck-frontend`, or aggregate `typecheck`.
2. Add the target to the `lint` or `test` aggregate, or create a new aggregate.
3. Reference the aggregate in the workflow: `run: make typecheck`.

Never add the tool command directly to the workflow YAML.

## Backend-only / frontend-only projects

- Backend-only: workflow calls `make lint` and `make test` (Makefile aggregates skip missing frontend).
- Frontend-only: same pattern; Makefile aggregates skip missing backend.
- No Docker: use Makefile targets that run tools directly (still `make lint`, `make test`).
- React Native: backend + Postgres may still use Docker; frontend lint/test run `bun` on the runner. Install Bun in a setup step, then keep `run: make lint` / `run: make test`.
- Rust: no Docker. Install the pinned toolchain, cargo-nextest and cargo-deny in setup steps, then `run: make check`. The job is in **rust-project**.

## Integration with sibling skills

| Skill | Role |
|-------|------|
| makefile-operations | Defines the CI contract targets |
| env-secrets | `.envrc` defaults locally; workflow `env:` and GitHub Secrets in CI |
| dockerization-template | Docker setup that `make build` / `make start` use |
| ci-cd | The decisions: jobs, native or Docker checks, reuse on deploy, runners |
| hetzner-deploy | Production `deploy.yml` (rsync + remote compose); keep CI and deploy separate |
| project-scaffold | Invokes this skill as final scaffold step |

## Additional resources

- Full workflow YAML templates: [reference.md](reference.md)
