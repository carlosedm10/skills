# Project Scaffold reference

## Intake question template

Use these when starting a new project:

```
I'll scaffold a new project. A few questions first:

1. **Project slug** (lowercase, no spaces — e.g. `acme`): ?
2. **Backend**: FastAPI (default, lightweight API) or DRF (Django admin, complex permissions), or Rust (CLI, agent, native core)?
3. **Frontend**: React/Vite (webapp), Next (landing/SSR), React Native/Expo (iOS/Android), or none (backend-only)?
4. **Docker + Postgres**: yes (default) or no?
```

## Backend-only scaffold

Omit `frontend/` and frontend Docker service. Adjust Makefile aggregates:

```makefile
lint:
	make lint-backend

test:
	make test-backend
```

Adjust compose.yaml to remove `frontend-PROJECT_SLUG` service.

## React Native scaffold

Keep `frontend/` (or `mobile/`). Omit `docker/frontend.Dockerfile` and the `frontend-PROJECT_SLUG` compose service. Backend and Postgres still use Docker when Docker is enabled.

Makefile frontend targets run on the host:

```makefile
lint-frontend:
	cd frontend && bun run lint

test-frontend:
	cd frontend && bun run test
```

Human-init uses `bunx create-expo-app@latest frontend --template default` (see **frontend-react-native**). Start the app with `cd frontend && bun run start` after `make up`.

## No-Docker scaffold

Skip steps 4 (dockerization) partially:

- Do not create `docker/`, `compose.yaml`
- Makefile targets run tools directly (no `docker compose exec`)
- GitHub Actions runs `make lint` / `make test` without Docker setup steps

## .gitignore

Use the canonical template from [env-secrets/reference.md](../env-secrets/reference.md). Do not duplicate it here. For React Native, add the Expo entries from **frontend-react-native**.

## Post-scaffold verification checklist

```
- [ ] .envrc committed (defaults only, secrets named in comments, sources .envrc.personal)
- [ ] .envrc.personal in .gitignore (user creates locally)
- [ ] backend/ has pyproject.toml (Rust: Cargo.toml with lints, Cargo.lock, rust-toolchain.toml, deny.toml)
- [ ] frontend/ exists (if applicable)
- [ ] docker/ has backend + postgresql Dockerfiles (if Docker enabled)
- [ ] docker/frontend.Dockerfile exists for React/Next; omitted for React Native
- [ ] compose.yaml at repo root (if Docker enabled)
- [ ] Makefile has lint, test, build targets
- [ ] .github/workflows/ci.yml calls only make targets
- [ ] Human-init checklist printed
```
