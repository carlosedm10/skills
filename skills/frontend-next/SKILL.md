---
name: frontend-next
description: Scaffolds Next.js landing pages with Bun, shadcn/ui, lucide-react icons, and Biome. Official create commands are human-only — the agent provides exact bun commands and configures shadcn after init. Use when creating Next.js landings or when project-scaffold selects Next over React or React Native.
---

# Frontend Next

## When to use

- Landing pages and marketing sites
- Projects needing SSR, SSG, or App Router features
- SEO-critical public-facing pages

Use **frontend-react** for interactive webapps and SPAs that do not need SSR. Use **frontend-react-native** for iOS/Android apps.

## Stack

| Tool | Purpose |
|------|---------|
| Bun | Package manager and runtime |
| Next.js (App Router) + TypeScript | Framework |
| shadcn/ui | Component library |
| lucide-react | Icons |
| Tailwind CSS | Styling (installed via shadcn) |
| Biome (`@biomejs/biome`) | Formatter and linter |
| `tsc --noEmit` | Type-checking (Biome does not replace `tsc`) |

## Directory layout (after human init)

```
frontend/
├── package.json
├── bun.lock
├── tsconfig.json
├── biome.json
├── next.config.ts
├── components.json        # shadcn config
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   ├── components/
│   │   └── ui/            # shadcn components
│   └── lib/
│       └── utils.ts
└── public/
```

## Scaffold workflow

### Phase 1 — Agent prepares

1. **Create** empty `frontend/` directory at repo root (if not exists).
2. **Print** the human-init commands below — do NOT execute them.

### Phase 2 — Human runs official create command

Provide these exact commands for the user:

```bash
# From repo root — creates frontend/ with Next.js App Router + TS + Biome
bunx create-next-app@latest frontend --typescript --tailwind --biome --app --src-dir --import-alias "@/*" --use-bun
```

When prompted interactively, recommend:
- TypeScript: **Yes**
- Linter: **Biome**
- Tailwind CSS: **Yes**
- `src/` directory: **Yes**
- App Router: **Yes**
- Import alias `@/*`: **Yes**
- Bun: **Yes**

Pass `--biome` so `create-next-app` installs Biome as the formatter and linter.

### Phase 3 — Agent continues after human init

Once the user confirms the Next project is created:

1. **Initialize shadcn**:

```bash
cd frontend
bunx --bun shadcn@latest init
```

Recommend:
- Style: **New York**
- Base color: project preference (default **Zinc**)
- CSS variables: **yes**

2. **Add lucide-react**:

```bash
bun add lucide-react
```

3. **Add common shadcn components** as needed:

```bash
bunx --bun shadcn@latest add button card
```

4. **Biome**: `--biome` already installs `@biomejs/biome` and writes `biome.json`. If either is missing:

```bash
bun add -d -E @biomejs/biome
bunx biome init
```

Align `biome.json` with [reference.md](reference.md). Prefer 2-space indent so it matches the Next template.

5. **Configure** `next.config.ts` for Docker dev if needed.
6. **Set** `package.json` scripts to the block below. Replace `next lint` if the template still ships it.

## next.config.ts (Docker-friendly)

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  // Allow Docker dev server
  ...(process.env.NODE_ENV === "development" && {
    webpackDevMiddleware: (config) => {
      config.watchOptions = {
        poll: 1000,
        aggregateTimeout: 300,
      };
      return config;
    },
  }),
};

export default nextConfig;
```

Update `package.json` scripts for Docker binding and Biome:

```json
{
  "scripts": {
    "dev": "next dev --hostname 0.0.0.0",
    "build": "next build",
    "lint": "biome check . && tsc --noEmit",
    "lint:fix": "biome check --write .",
    "format": "biome format --write .",
    "test": "bun test",
    "start": "next start"
  }
}
```

`format` is what `make format-frontend` runs. `lint:fix` is what `make lint-fix-frontend` runs. Do not fold a lint rewrite into `format`.

## Agent may write

- `next.config.ts` adjustments for Docker
- `components.json` after shadcn init
- `biome.json`
- Page components, layouts, API routes
- `package.json` script additions

## Agent must NOT execute

- `bunx create-next-app`
- `bunx shadcn init` / `bunx shadcn add`
- `bun install`

## Integration with sibling skills

| Skill | When |
|-------|------|
| dockerization-template | Next frontend Dockerfile, port `3000:3000` |
| makefile-operations | `bun-add`, `lint-frontend`, `format-frontend`, `lint-fix-frontend`, `test-frontend` |
| github-actions | CI calls `make lint` / `make test` |

## Additional resources

- Full command sequence and `biome.json`: [reference.md](reference.md)
