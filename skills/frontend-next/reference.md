# Frontend Next reference

## Complete human-init command block

Copy-paste for the user:

```bash
# From repo root
bunx create-next-app@latest frontend \
  --typescript \
  --tailwind \
  --biome \
  --app \
  --src-dir \
  --import-alias "@/*" \
  --use-bun

cd frontend
bunx --bun shadcn@latest init
bun add lucide-react
bunx --bun shadcn@latest add button card
```

If `@biomejs/biome` or `biome.json` is missing after create:

```bash
bun add -d -E @biomejs/biome
bunx biome init
```

## biome.json (recommended)

`create-next-app --biome` or `bunx biome init` writes a starter file. Align it with this shape (2-space indent, matching the Next template):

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

Keep the `$schema` URL that `create-next-app` or `biome init` wrote. Only set the formatter/linter fields if they differ.

## Example src/app/page.tsx with shadcn + lucide

```tsx
import { Button } from "@/components/ui/button";
import { ArrowRight } from "lucide-react";

export default function Home() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-center">
      <h1 className="text-4xl font-bold">Welcome</h1>
      <Button className="mt-6">
        Get Started
        <ArrowRight className="ml-2 h-4 w-4" />
      </Button>
    </main>
  );
}
```
