# Frontend React Native reference

## Complete human-init command block

Copy-paste for the user:

```bash
# From repo root
bunx create-expo-app@latest frontend --template default
cd frontend
bun install
bun add -d -E @biomejs/biome
bunx biome init
```

`--template default` is Expo Router + TypeScript. `--template tabs` is the same stack with a tab layout. `--template blank-typescript` skips the router.

## biome.json (recommended)

`bunx biome init` writes a starter file. Align it with this shape (2-space indent, matching the Expo template):

```json
{
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "linter": {
    "enabled": true,
    "rules": {
      "preset": "recommended"
    }
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "double"
    }
  }
}
```

Keep the `$schema` URL that `biome init` wrote. Only set the formatter/linter fields if they differ.

## package.json scripts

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

## Backend URL from the app

| Runtime | API origin |
|---------|------------|
| iOS simulator | `http://localhost:8000` |
| Android emulator | `http://10.0.2.2:8000` |
| Physical device | `http://<LAN-IP>:8000` |

The backend still listens on host port `8000` from Docker. The compose service hostname (`backend-PROJECT_SLUG`) resolves only inside the Docker network, so the app uses a host URL from the table above.

## Extra `.gitignore` entries

Add these next to the **env-secrets** Node block:

```
# Expo
.expo/
dist/
web-build/
expo-env.d.ts
```

## Local development

```bash
# Terminal 1 — API + Postgres
make up

# Terminal 2 — Expo
cd frontend
bun run start
```

Then open iOS Simulator, Android emulator, or Expo Go. There is no `http://localhost:3000` web frontend unless the user also runs `bun run web`.
