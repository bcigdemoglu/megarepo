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

## Wire into MegaRepo

1. Set package name in `apps/{name}/package.json`:
   ```json
   { "name": "@megarepo/{name}", "private": true }
   ```

2. Add workspace dev dependencies to `apps/{name}/package.json`:
   ```json
   {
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
     "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
     "exclude": ["node_modules"]
   }
   ```

5. Set unique dev port (3000 + N) in `apps/{name}/package.json` scripts:
   ```json
   { "scripts": { "dev": "next dev --port {port}" } }
   ```

## Link Vercel project

Verify flags first: `vercel --help` and `vercel link --help`

```bash
cd apps/{name} && vercel link --yes
```

## App-specific CLAUDE.md

Create `apps/{name}/CLAUDE.md`:
```
# {name}
Next.js (App Router) on Vercel. Doppler project: megarepo-{name}. Dev port: {port}.
```
