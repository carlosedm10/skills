---
name: frontend-react-native
description: Scaffolds React Native apps with Expo, TypeScript, Bun, and Biome. Official create commands are human-only — the agent provides exact bun commands and configures Biome after init. Use when creating a mobile app, Expo project, or when project-scaffold selects React Native over React or Next.
---

# Frontend React Native

## When to use

- iOS and Android apps (phones, tablets)
- Projects that need native device APIs, app-store distribution, or Expo Go
- Mobile clients that talk to the same FastAPI or DRF backend as a web app

Use **frontend-react** for browser webapps and SPAs. Use **frontend-next** for landing pages, marketing sites, or SSR.

## Stack

| Tool | Purpose |
|------|---------|
| Bun | Package manager and runtime |
| Expo + React Native + TypeScript | Framework (Expo Router via the `default` template) |
| Biome (`@biomejs/biome`) | Formatter and linter |
| `tsc --noEmit` | Type-checking (Biome does not replace `tsc`) |

## Directory layout (after human init)

Default Expo Router template (`--template default`):

```
frontend/
├── package.json
├── bun.lock
├── tsconfig.json
├── biome.json
├── app.json
├── app/
│   ├── _layout.tsx
│   └── index.tsx
├── assets/
├── components/
└── constants/
```

Use `frontend/` so Makefile and scaffold paths stay the same as web. `mobile/` is fine if the user asks for that name — then point every `frontend/` path at `mobile/`.

## Scaffold workflow

### Phase 1 — Agent prepares

1. **Create** empty `frontend/` directory at repo root (if not exists).
2. **Print** the human-init commands below — do NOT execute them.

### Phase 2 — Human runs official create command

Provide these exact commands for the user:

```bash
# From repo root — Expo default template (Expo Router + TypeScript)
bunx create-expo-app@latest frontend --template default

cd frontend
bun install
```

`create-expo-app` installs with the package manager that invoked it. After `bunx`, keep `bun.lock` and delete any other lockfile.

### Phase 3 — Agent continues after human init

Once the user confirms the Expo project is created:

1. **Add Biome** (exact pin):

```bash
cd frontend
bun add -d -E @biomejs/biome
bunx biome init
```

2. **Write** `biome.json` from [reference.md](reference.md) if init did not leave a usable file. Prefer 2-space indent so it matches the Expo template.
3. **Set** `package.json` scripts to the block below (`lint`, `lint:fix`, `format`, `test`).
4. **Point** the app at the backend. Simulators reach the host API at `http://localhost:8000` (iOS) or `http://10.0.2.2:8000` (Android emulator). A physical device needs the machine's LAN IP.
5. **Ignore** Expo artifacts in `.gitignore` (`.expo/`, `dist/`, `web-build/`) in addition to the **env-secrets** template.

## package.json scripts (minimum for CI)

Keep Expo's `start` / `android` / `ios` / `web` scripts. Add:

```json
{
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios",
    "web": "expo start --web",
    "lint": "biome check . && tsc --noEmit",
    "lint:fix": "biome check --write .",
    "format": "biome format --write .",
    "test": "bun test"
  }
}
```

`format` is what `make format-frontend` runs. `lint:fix` is what `make lint-fix-frontend` runs.

## Docker and CI (differs from web)

React Native does **not** get a frontend Dockerfile or a `frontend-*` compose service. The app runs on the host through Expo, Xcode, or Android Studio (simulator, emulator, or a device). Backend and Postgres can still use Docker.

Makefile and CI targets run `bun` in `frontend/` (or `mobile/`) on the host:

```makefile
lint-frontend:
	cd frontend && bun run lint
```

Do not wrap those recipes in `docker compose exec`. See **makefile-operations** and **dockerization-template**.

`make up` still starts backend + Postgres. Start the app separately: `cd frontend && bun run start`.

## Agent may write

- `biome.json`
- `package.json` script additions
- App screens, components, hooks, API client
- `.gitignore` Expo entries

## Agent must NOT execute

- `bunx create-expo-app` / `bun create expo` / `bun create expo-app`
- `bun install` (user runs locally)
- Xcode, Android Studio, `expo prebuild`, or store builds unless the user asks

## Integration with sibling skills

| Skill | When |
|-------|------|
| dockerization-template | Omit frontend Dockerfile and compose service; keep backend + Postgres |
| makefile-operations | Host `bun` targets (`lint-frontend`, `format-frontend`, `lint-fix-frontend`, `test-frontend`, `bun-*`) |
| github-actions | CI still calls `make lint` / `make test`; install Bun on the runner for the frontend |
| project-scaffold | Intake option **React Native (Expo)** |

## Additional resources

- Full command sequence, `biome.json`, and API URL notes: [reference.md](reference.md)
