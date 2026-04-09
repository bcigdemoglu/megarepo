# Hono → Railway (or Fly)

## Docs

- Hono getting started (Node.js): https://hono.dev/docs/getting-started/nodejs
- create-hono: https://github.com/honojs/create-hono
- Railway CLI: https://docs.railway.com/reference/cli-api
- Fly CLI: https://fly.io/docs/flyctl/

## Scaffold

Verify flags first: `pnpm create hono@latest --help`

```bash
pnpm create hono@latest apps/{name} --template nodejs
```

If the template flag doesn't work non-interactively, scaffold manually:

```bash
mkdir -p apps/{name}/src
cd apps/{name}
pnpm init
pnpm add hono @hono/node-server
```

Create `apps/{name}/src/index.ts`:
```ts
import { serve } from '@hono/node-server'
import { Hono } from 'hono'

const app = new Hono()
app.get('/', (c) => c.text('Hello from {name}'))

serve({ fetch: app.fetch, port: {port} })
```

## Wire into MegaRepo

1. Set package name in `apps/{name}/package.json`:
   ```json
   { "name": "@megarepo/{name}", "private": true }
   ```

2. Add workspace dev dependencies and scripts:
   ```json
   {
     "devDependencies": {
       "@megarepo/eslint-config": "workspace:*",
       "@megarepo/typescript-config": "workspace:*",
       "tsx": "latest"
     },
     "scripts": {
       "dev": "tsx watch src/index.ts",
       "build": "tsx src/index.ts",
       "start": "node dist/index.js"
     }
   }
   ```

3. Create `apps/{name}/tsconfig.json`:
   ```json
   {
     "extends": "@megarepo/typescript-config/base.json",
     "compilerOptions": {
       "rootDir": ".",
       "outDir": "dist"
     },
     "include": ["src"],
     "exclude": ["node_modules", "dist"]
   }
   ```

4. Create `apps/{name}/eslint.config.mjs`:
   ```js
   import { config } from "@megarepo/eslint-config/base";
   export default config;
   ```

## Link deploy target

**Railway** (verify: `railway --help`):
```bash
cd apps/{name} && railway init
```

**Fly.io** (verify: `flyctl --help`):
```bash
cd apps/{name} && flyctl launch
```

## App-specific CLAUDE.md

Create `apps/{name}/CLAUDE.md`:
```
# {name}
Hono backend on Railway/Fly. Doppler project: megarepo-{name}. Dev port: {port}.
```
