---
name: project-scaffold
description: Orchestrates creation of new full-stack projects from scratch — asks project nature, scaffolds root layout, and chains backend, frontend, Docker, Makefile, and GitHub Actions skills. Use when starting a new project, bootstrapping a repo, or when the user asks to create a project with this framework.
---

# Project Scaffold

Orchestrator skill that creates a complete project following the framework conventions. Chains sibling skills in the correct order.

## Mandatory intake (ask before scaffolding)

Do not assume — ask the user:

1. **Project slug** (e.g. `acme`, `finkelly`) — used for Docker service names, DB name, env vars.
2. **Backend type**:
   - **FastAPI** (default) — lightweight REST APIs
   - **DRF** — Django admin, complex permissions, heavy ORM workflows
   - **Rust** — CLIs, background agents, native cores, services where speed or memory matter
3. **Frontend type**:
   - **React** (Vite) — webapps, dashboards, SPAs
   - **Next** — landing pages, marketing sites, SSR
   - **React Native (Expo)** — iOS/Android apps
   - **None** — backend-only
4. **Include Docker + Postgres?** (default: yes)

## Root layout produced

```
PROJECT_ROOT/
├── .envrc                 # committed — defaults + names of the secrets
├── .envrc.personal        # gitignored — your secrets (user creates)
├── .gitignore             # from env-secrets reference
├── backend/
├── frontend/              # omitted if backend-only
├── docker/
│   ├── backend.Dockerfile
│   ├── frontend.Dockerfile    # omitted for React Native
│   └── postgresql.Dockerfile
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── main.yml
├── Makefile
└── compose.yaml
```

React Native keeps `frontend/` (or `mobile/` if the user asked) on the host. There is no frontend container.

## Scaffold sequence

Execute in this order, reading and applying each sibling skill:

| Step | Skill | Action |
|------|-------|--------|
| 1 | `env-secrets` | `.envrc`, `.gitignore` |
| 2 | `backend-fastapi`, `backend-drf` or `rust-project` | Backend stubs + pyproject.toml, or the Rust crate and its checks |
| 3 | `frontend-react`, `frontend-next`, or `frontend-react-native` | Frontend dir + human-init commands (skip if no frontend) |
| 4 | `dockerization-template` | Dockerfiles + compose.yaml |
| 5 | `makefile-operations` | Makefile with CI-facing targets |
| 6 | `github-actions` | Workflows calling only `make` targets |
| 7 | (this skill) | Print human-init checklist |

## Step 1 — Environment and gitignore

Read and apply **env-secrets** with `PROJECT_SLUG` from intake. Creates `.envrc` (defaults, with the secrets named in comments) and `.gitignore`. Do not create `.envrc.personal` — the user writes their secrets there after scaffold.

See [env-secrets/reference.md](../env-secrets/reference.md) for file templates.

For React Native, add the Expo ignore entries from **frontend-react-native**.

## Step 2 — Backend

Based on intake answer:

- **FastAPI** → read and apply **backend-fastapi**
- **DRF** → read and apply **backend-drf** (human-only Django init)
- **Rust** → read and apply **rust-project**. The crate runs on the host, in `backend/`, or at the repo root when it is the whole project

## Step 3 — Frontend

Based on intake answer:

- **React** → read and apply **frontend-react** (human-only bun create)
- **Next** → read and apply **frontend-next** (human-only bun create)
- **React Native (Expo)** → read and apply **frontend-react-native** (human-only `bunx create-expo-app`)
- **None** → skip

## Step 4 — Docker

Read and apply **dockerization-template** with:

- `PROJECT_SLUG` from intake
- Backend variant: `fastapi` or `drf`. With Rust, omit the backend Dockerfile and service: Docker only provides Postgres, if the project needs it
- Frontend variant: `react`, `next`, `react-native` (omit frontend Dockerfile and compose service), or omit frontend service

## Step 5 — Makefile

Read and apply **makefile-operations**. Use the reference template matching the backend/frontend choices. Ensure these CI targets exist:

- `build`, `start`, `stop`
- `lint`, `lint-backend`, `lint-frontend`
- `test`, `test-backend`, `test-frontend`

For React Native, frontend recipes run `bun` in `frontend/` on the host — not `docker compose exec`.

For Rust, the crate owns its Makefile (`lint`, `test`, `audit`, `check`) and the root only forwards to it.

## Step 6 — GitHub Actions

Read and apply **github-actions**. Create `.github/workflows/ci.yml` (and optionally `main.yml`). Every step must call `make <target>`.

For React Native, install Bun on the runner so `make lint-frontend` / `make test-frontend` can run. Backend + Postgres can still use Docker.

For Rust, use the job in **rust-project**: it installs the pinned toolchain, cargo-nextest and cargo-deny.

## Step 7 — Human-init checklist

After all files are created, print a single checklist for the user. Adapt based on choices:

### FastAPI + React example

```
## You run these (agent cannot execute):

### Backend
cd backend
uv sync

### Frontend
bun create vite frontend --template react-ts
cd frontend
bun install
bunx --bun shadcn@latest init
bun add lucide-react
bun add -d -E @biomejs/biome
bunx biome init

### Environment (direnv)
# put your secrets in .envrc.personal (the names are in .envrc)
direnv allow .

### Start development
make build
make up
```

### DRF + Next example

```
## You run these (agent cannot execute):

### Backend
cd backend
uv init --no-readme
uv add django djangorestframework psycopg[binary] python-dotenv
uv add --dev ruff factory-boy
uv run django-admin startproject config .
uv run python manage.py startapp users api/users

### Frontend
bunx create-next-app@latest frontend --typescript --tailwind --biome --app --src-dir --import-alias "@/*" --use-bun
cd frontend
bunx --bun shadcn@latest init
bun add lucide-react

### Environment (direnv)
# put your secrets in .envrc.personal (the names are in .envrc)
direnv allow .

### Start development
make build
make up
```

### FastAPI + React Native (Expo) example

```
## You run these (agent cannot execute):

### Backend
cd backend
uv sync

### Frontend (Expo — runs on the host, not in Docker)
bunx create-expo-app@latest frontend --template default
cd frontend
bun install
bun add -d -E @biomejs/biome
bunx biome init

### Environment (direnv)
# put your secrets in .envrc.personal (the names are in .envrc)
direnv allow .

### Start development
make build
make up
cd frontend && bun run start
```

### Rust example (no frontend)

```
## You run these (agent cannot execute):

### Tools (once per machine)
brew install cargo-nextest cargo-deny

### Environment (direnv)
# put your secrets in .envrc.personal (the names are in .envrc)
direnv allow .

### Start development
make build
make check
```

## Decision guide (for intake questions)

Help the user choose backend:

| Signal | Recommendation |
|--------|---------------|
| Simple CRUD API, microservice | FastAPI |
| Needs Django admin panel | DRF |
| Complex role-based permissions with Django ecosystem | DRF |
| Async-heavy, OpenAPI-first | FastAPI |
| Team knows Django well | DRF |
| CLI, background agent, desktop native core | Rust |

Help the user choose frontend:

| Signal | Recommendation |
|--------|---------------|
| Dashboard, SPA, rich client state | React (Vite) |
| Landing page, marketing, SEO | Next |
| Blog, docs site with SSG | Next |
| Internal tool, no SEO needs | React (Vite) |
| iOS/Android app, Expo, app stores | React Native (Expo) |

## Sibling skill map

```mermaid
flowchart TD
  scaffold[project-scaffold] --> envSecrets[env-secrets]
  scaffold --> backendChoice{Backend?}
  backendChoice -->|API| fastapi[backend-fastapi]
  backendChoice -->|Admin/DRF| drf[backend-drf]
  backendChoice -->|CLI/agent/native| rust[rust-project]
  scaffold --> frontendChoice{Frontend?}
  frontendChoice -->|Webapp| react[frontend-react]
  frontendChoice -->|Landing| next[frontend-next]
  frontendChoice -->|Mobile| native[frontend-react-native]
  scaffold --> docker[dockerization-template]
  scaffold --> makefile[makefile-operations]
  scaffold --> gh[github-actions]
  gh -->|slow CI, own runners, deploys| cicd[ci-cd]
  fastapi --> pytestTests[fastapi-test-generation]
  drf --> djangoTests[django-test-generation]
```

## Rules

1. **Never execute** human-only commands (`django-admin`, `bun create`, `bunx create-expo-app`, `shadcn init`, `direnv allow`).
2. **Always ask** intake questions before scaffolding — do not guess.
3. **Always chain** sibling skills rather than inlining their content.
4. **Always create** CI-facing Makefile targets before GitHub Actions workflows.
5. **Always print** the human-init checklist at the end.

## Additional resources

- Intake question templates: [reference.md](reference.md)
- Env/gitignore templates: [env-secrets/reference.md](../env-secrets/reference.md)
