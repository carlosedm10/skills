---
name: env-secrets
description: Manages environment variables and secrets the Factorial way — a committed .envrc with non-secret defaults that sources a gitignored .envrc.personal for secrets and personal overrides, loaded by direnv. Canonical source for .gitignore patterns. Use when scaffolding env files, setting up secret management, configuring direnv, adding environment variables, or wiring secrets into worktrees, Compose or CI.
---

# Env Secrets

Canonical skill for environment variables, secret management, and `.gitignore` patterns in scaffolded projects. It follows the convention of Factorial's repos (`factorial-it`, the monolith): **`.envrc` + `.envrc.personal`, never a root `.env`**.

## File contract

| File | Committed? | Purpose |
|------|------------|---------|
| `.envrc` | Yes | direnv entrypoint. Exports the **non-secret defaults** the project needs (ports, hosts, dev credentials of local containers) and documents, in comments, every secret a developer must provide. Ends with `source_env_if_exists .envrc.personal`. |
| `.envrc.personal` | **No** | The developer's secrets (API keys, tokens) and any personal override. Sourced last, so it wins. |
| `.envrc.local` | **No** | Optional, machine-generated secrets (written by a setup step, never by hand). Sourced before `.envrc.personal` when a project needs it. |

- **No `.env_template` and no root `.env`.** The list of required secrets lives as comments in `.envrc`, next to the defaults, so there is one file to read.
- A tool that insists on its own `.env` (dotenv in a Node app, Vite) gets a **generated** per-service `.env` from a Makefile prerequisite; it is gitignored and never edited by hand.
- Values exported by direnv win over a dotenv file (dotenv never overrides the environment), so `.envrc` only exports what every service shares.

## Standard `.envrc` (repo root only)

```bash
# <Project> — shared local environment. Committed: defaults only, no secrets.
#
# Your own values and secrets go in .envrc.personal (gitignored), sourced at the end:
#   export SOME_API_KEY=...
#   export OTHER_TOKEN=...

export PROJECT_DB_PORT=5432
export PROJECT_APP_PORT=3000

source_env_if_exists .envrc.personal
```

Do not create `.envrc` in subdirectories unless a folder is its own deployable with its own direnv scope (as in a monorepo folder like `factorial-it/`).

## direnv setup (human-only)

direnv is installed by factorial-mac-setup. Per project, the human approves the file once and again after every change to it:

```bash
direnv allow
```

**Never run `direnv allow` for the user**: it is the trust decision for code that runs in their shell. Tell them to run it.

## Scaffold workflow

When invoked by **project-scaffold** or directly:

1. **Create** `.envrc` from [reference.md](reference.md) with the project's defaults and the commented list of secrets.
2. **Create** or extend `.gitignore` from the canonical template in [reference.md](reference.md).
3. **Do not create** `.envrc.personal` — tell the user to create it with their secrets and run `direnv allow`.

## Secret layers

| Layer | Source | Notes |
|-------|--------|-------|
| Local dev | `.envrc` + `.envrc.personal` via direnv | Make targets run commands under `direnv exec` so non-interactive callers (fdev) get them too |
| fdev worktree | `.envrc.personal` **linked from the main checkout** (`WT_MAIN`) | The link is an idempotent prerequisite of `up`/`build` in the Makefile, never a manual step |
| Docker Compose | Shell environment exported by direnv, read with `${VAR}` / `${VAR:-default}` interpolation | No `env_file: [.env]` |
| CI (lint/test) | Workflow `env:` with safe values, or the Makefile's `?=` defaults | No secrets needed for checks |
| CI (deploy) | GitHub Secrets → workflow `env:` before `make` | Never written to a file in the repo |
| Production | The platform's secret store (Kubernetes secrets, Bitwarden) or the server-local `.env` of **hetzner-deploy** | Never committed |

## Rules

1. **Never commit** `.envrc.personal`, `.envrc.local` or a generated `.env`.
2. **Never put secrets in `.envrc`** — only defaults that are safe to publish, plus comments naming the secrets.
3. **Never log secrets** in CI output or in Makefile recipes.
4. **Always document** a new secret as a comment in `.envrc` when a feature needs it.
5. **`make clean` never deletes** `.envrc.personal` or any file holding a developer's own values.
6. **Never run `direnv allow`** on the user's behalf.

## Integration

| Consumer | How it reads env |
|----------|-----------------|
| direnv / shell | `.envrc` → `.envrc.personal` |
| Makefile | `direnv exec <repo> <cmd>` when direnv is installed, so fdev and plain shells get the same env |
| Docker Compose | Exported shell variables, `${VAR:-default}` in `compose.yaml` |
| Node (dotenv) / Vite | A generated, gitignored per-service `.env`; shared secrets still come from the environment |
| FastAPI | `pydantic-settings` reading the environment |
| DRF | `os.environ` in settings |
| GitHub Actions | Workflow `env:` (safe values) or GitHub Secrets |

## Additional resources

- File templates (`.envrc`, `.gitignore`) and the worktree link recipe: [reference.md](reference.md)
