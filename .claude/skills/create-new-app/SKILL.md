---
description: "Use when the user wants to create a new app or project inside MegaRepo."
---

# create-new-app

## When to use

User says "create a new app", "new project", "start something called X".

## When NOT to use

User wants to modify an existing app or create a shared package in `packages/`.

## Pre-flight

1. **App name** — lowercase, alphanumeric + hyphens
2. **Framework** — ask user:
   - **Next.js** → deploys to Vercel → load `references/nextjs.md`
   - **Hono** → deploys to Railway or Fly → load `references/hono.md`
3. **Verify CLIs installed** — run `<tool> --help` for each required CLI before proceeding:
   - `doppler` (always)
   - `vercel` (Next.js path)
   - `railway` or `flyctl` (Hono path)

## Steps

1. Scaffold the app per the loaded reference file
2. Create Doppler project (verify exact command: `doppler projects --help`):
   ```bash
   doppler projects create megarepo-{name}
   doppler setup --project megarepo-{name} --config prd --no-interactive
   ```
3. Write `apps/{name}/.doppler.yaml`:
   ```yaml
   setup:
     project: megarepo-{name}
     config: prd
   ```
4. Run `pnpm install` from repo root
5. Verify build: `pnpm turbo build --filter=@megarepo/{name}`
6. Commit

## After creation

Suggest next steps: `add-database`, `setup-auth`, `manage-secrets`, `deploy`.

## Docs

- Doppler CLI: https://docs.doppler.com/docs/cli
- Doppler setup for monorepos: https://docs.doppler.com/docs/cli (see `doppler.yaml` monorepo section)
