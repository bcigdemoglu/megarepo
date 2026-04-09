# Next.js → Vercel

## Docs

- create-next-app: https://nextjs.org/docs/app/api-reference/cli/create-next-app
- Vercel CLI: https://vercel.com/docs/cli
- Vercel link: https://vercel.com/docs/cli/link
- Vercel deploy: https://vercel.com/docs/cli/deploy

## Scaffold

Verify flags first: `pnpm dlx create-next-app@latest --help`

```bash
pnpm dlx create-next-app@latest apps/{name} \
  --typescript --tailwind --eslint --app --src-dir \
  --import-alias "@/*" --use-pnpm --yes --disable-git
```

## Clean up create-next-app artifacts

`create-next-app` writes files that conflict with the parent pnpm workspace. Remove them:

```bash
rm -rf apps/{name}/node_modules apps/{name}/pnpm-lock.yaml apps/{name}/pnpm-workspace.yaml
```

If `apps/{name}/pnpm-workspace.yaml` had `ignoredBuiltDependencies` (sharp, unrs-resolver, etc.), merge them into the **root** `pnpm-workspace.yaml` instead — pnpm only honors that field at the workspace root.

**Preserve** `apps/{name}/AGENTS.md` and `apps/{name}/CLAUDE.md` if create-next-app generated them — Next.js 16+ ships them with version-specific warnings (e.g. "this is not the Next.js you know"). Append MegaRepo-specific info; do not overwrite.

## Wire into MegaRepo

1. Set package name in `apps/{name}/package.json`:
   ```json
   { "name": "@megarepo/{name}", "private": true }
   ```

2. Add workspace dev dependencies and scripts to `apps/{name}/package.json`:
   ```json
   {
     "scripts": {
       "dev": "next dev --port {port}",
       "build": "next build",
       "start": "next start --port {port}",
       "lint": "eslint",
       "check-types": "tsc --noEmit"
     },
     "devDependencies": {
       "@megarepo/eslint-config": "workspace:*",
       "@megarepo/typescript-config": "workspace:*"
     }
   }
   ```

3. Replace `apps/{name}/eslint.config.mjs`:
   ```js
   import { nextJsConfig } from "@megarepo/eslint-config/next-js";
   export default nextJsConfig;
   ```

4. Replace `apps/{name}/tsconfig.json`:
   ```json
   {
     "extends": "@megarepo/typescript-config/nextjs.json",
     "compilerOptions": {
       "rootDir": ".",
       "baseUrl": ".",
       "paths": { "@/*": ["./src/*"] },
       "plugins": [{ "name": "next" }]
     },
     "include": [
       "next-env.d.ts",
       "**/*.ts",
       "**/*.tsx",
       ".next/types/**/*.ts",
       ".next/dev/types/**/*.ts"
     ],
     "exclude": ["node_modules"]
   }
   ```

5. Pick a unique dev port (3000 + N where N is the count of existing Next.js apps).

## Doppler

```bash
doppler projects create megarepo-{name}
```

Create `apps/{name}/doppler.yaml` (NOT `.doppler.yaml` — Doppler will not recognize the dotted name):
```yaml
setup:
  project: megarepo-{name}
  config: dev_personal
```

**Why `dev_personal` and not `prd`?** Local `pnpm dev` runs against this config. Pointing it at `prd` would mean a destructive local script (e.g. a Drizzle migration) hits production. Doppler auto-creates `dev_personal` (a per-developer empty config) on first `doppler setup`. Production secrets live in the `prd` config and flow to deploys via Doppler→target sync (set up in the `deploy` skill).

Verify:
```bash
cd apps/{name} && doppler setup --no-interactive
```

## Install + verify

```bash
# From repo root
pnpm install
pnpm turbo build lint check-types --filter=@megarepo/{name}
```

## Link Vercel project

Verify flags first: `vercel --help` and `vercel link --help`

Link with explicit project name to keep naming consistent with Doppler. If you omit `--project`, Vercel will use the directory name (`{name}`) which won't match the `megarepo-{name}` convention.

```bash
cd apps/{name} && vercel link --yes --project megarepo-{name}
```

This creates `.vercel/` (gitignored) and creates the project on Vercel if it doesn't exist.

## App-specific AGENTS.md / CLAUDE.md

If `create-next-app` left `AGENTS.md` and `CLAUDE.md` in the app, append MegaRepo info to `AGENTS.md`:

```
## MegaRepo
- Deploy: Vercel
- Doppler project: megarepo-{name}
- Dev port: {port}
```

If they don't exist, create both fresh.
