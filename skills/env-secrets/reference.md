# Env Secrets reference templates

Replace `PROJECT_SLUG` and the example variables with the project's own.

## .envrc

```bash
# PROJECT_SLUG — shared local environment. Committed: defaults only, no secrets.
#
# Your own values and secrets go in .envrc.personal (gitignored), sourced at the end, so they win:
#   export SECRET_KEY=...
#   export SOME_PROVIDER_API_KEY=...

export POSTGRES_USER=postgres
export POSTGRES_PASSWORD=postgres          # local container only
export POSTGRES_DB=PROJECT_SLUG
export DATABASE_URL=postgresql://postgres:postgres@localhost:5432/PROJECT_SLUG
export DEBUG=true

source_env_if_exists .envrc.personal
```

Every exported value must be safe to publish. A key that is secret anywhere (even a dev API key) is only named in a comment.

## .envrc.personal (created by the developer, never committed)

```bash
export SECRET_KEY=<generate one>
export SOME_PROVIDER_API_KEY=<yours>
```

## .gitignore (canonical)

Use this as the single source of truth. Other skills link here instead of duplicating.

```
# Environment
.envrc.personal
.envrc.local
.env
.env.local
.env.*.local

# Python
__pycache__/
*.pyc
*.pyo
.venv/
*.egg-info/
.eggs/
dist/
build/
.pytest_cache/
.ruff_cache/
.mypy_cache/
htmlcov/
.coverage

# Node
node_modules/
dist/
.next/
.turbo/
out/

# Rust
target/

# Docker
postgres_data_*/

# IDE
.vscode/
.idea/
*.swp
*.swo
.DS_Store

# Alembic
alembic/versions/*.pyc
```

`.env` stays ignored because tools that need one get a generated copy; it is never the place for secrets.

## Linking secrets into an fdev worktree

A worktree checkout has no `.envrc.personal`. The Makefile links it from the main checkout as an idempotent prerequisite of `up`/`build` (fdev passes `WT_MAIN`; outside a worktree it is the repo itself, and nothing happens):

```makefile
WT_MAIN ?= $(CURDIR)

prepare-secrets:
	@[ "$(WT_MAIN)" -ef "$(CURDIR)" ] || [ -e .envrc.personal ] || [ ! -f "$(WT_MAIN)/.envrc.personal" ] \
		|| ln -s "$(WT_MAIN)/.envrc.personal" .envrc.personal
```

## CI

Checks need no secrets: rely on the Makefile's `?=` defaults or a workflow `env:` block with safe values. Deploy secrets come from GitHub Secrets:

```yaml
env:
  DATABASE_URL: ${{ secrets.DATABASE_URL }}
  SECRET_KEY: ${{ secrets.SECRET_KEY }}
```

If a Makefile target needs to assemble CI env, add `make ci-env` first (Makefile parity rule from **github-actions**), then call it from the workflow.
