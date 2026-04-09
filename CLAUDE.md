# MegaRepo

> One repo, many projects, zero ops friction.

MegaRepo is a Turborepo monorepo for builders who ship fast. Each app in `apps/` is **completely isolated** — its own framework, its own dependencies, its own deploy target. No app imports from another app. Shared code only lives in `packages/` when explicitly needed.

## Stack Defaults

| What | Default | Alternatives |
|---|---|---|
| Frontend | Next.js on Vercel | — |
| Backend | Hono on Railway | Fly.io |
| Database | Neon Postgres + Drizzle | Supabase |
| Auth | Neon Auth (Better Auth) | Supabase Auth |
| Secrets | Doppler | — |
| Package manager | pnpm | — |

These are recommendations, not requirements. Each app can override — see **Escape Hatches** below.

**Why Neon over Supabase as default?** Neon offers 100 projects on the free tier vs Supabase's 2. For a repo where you constantly create new projects, that matters. See https://neon.com/pricing vs https://supabase.com/pricing. Supabase is still fully supported as a peer alternative.

## Critical Rules

### 0. Verify before you run

**Never assume a CLI command is correct from memory.** Before running any CLI command:
1. Run `<tool> --help` or `<tool> <subcommand> --help` to verify flags and syntax
2. If the CLI is not installed, fetch the official docs from the web first
3. Include the official documentation URL in any skill or reference file you write

This applies to all tools: `doppler`, `vercel`, `railway`, `flyctl`, `neonctl`, `supabase`, `create-next-app`, `pnpm`, etc. CLI flags change between versions — always verify against the installed version, not training data.

### 1. Never write .env files

Secrets live in Doppler. Use `doppler run -- <cmd>` to inject them at runtime.
Never create, commit, or share `.env` files. Never echo a secret value to the chat.
Each app has a `doppler.yaml` that points at its Doppler project/config.

### 2. Never import across apps

Apps in `apps/` must NEVER import from sibling apps. TypeScript and ESLint enforce this.
If you need shared code, create a workspace package in `packages/` and add it as an explicit dependency.

### 3. Each app owns its own config

Every app has its own:
- `tsconfig.json` (extends `@megarepo/typescript-config`)
- `package.json` (all its own dependencies, no implicit sharing)
- `doppler.yaml` (points at its own Doppler project: `megarepo-{appname}`)
- Deploy target (Vercel, Railway, or Fly)

## Skills

Agent-invokable skills live in `.claude/skills/`. Each skill has a `SKILL.md` (high-level guidance + decision tree) and `references/` (vendor-specific or operation-specific recipes).

**Skill architecture: verbs as skills, nouns as references.** Do NOT create per-vendor skills. Always structure as `<verb>/SKILL.md` + `references/<vendor>.md`.

| Skill | When to invoke | References |
|---|---|---|
| `setup-megarepo` | First time setup, missing CLI, auth errors | — |
| `interactive-cli` | A CLI fails with "non-interactive mode" or needs TTY | — |
| `create-new-app` | User wants a new project | `nextjs.md`, `hono.md` |
| `add-database` | User wants a database on an app | `neon.md`, `supabase.md` |
| `setup-auth` | User wants authentication | `neon-auth.md`, `supabase-auth.md`, `google.md`, `email.md` |
| `deploy` | User wants to deploy | `vercel.md`, `railway.md`, `fly.md` |
| `manage-secrets` | User wants to set/update/delete secrets | `set.md`, `update.md`, `delete.md`, `add-environment.md` |

## Escape Hatches

- **Different database per app:** Each app picks its own via `add-database`. Neon is default; Supabase is fully supported.
- **Different auth per app:** Each app picks its own via `setup-auth`. Neon Auth if using Neon; Supabase Auth if using Supabase.
- **Different deploy target per app:** `deploy` supports Vercel, Railway, and Fly.io.
- **Different ORM:** Each app can use Drizzle (default), Prisma, or raw SQL. Apps are isolated.
- **Shared code:** Create a package in `packages/` and add it as a dependency in consuming apps.

## Conventions

- Package scope: `@megarepo/` for workspace packages
- Doppler project naming: `megarepo-{appname}`
- Doppler configs: `dev_personal` for local (per-developer, isolated, safe), `prd` for deployed (synced to Vercel/Railway/Fly via the `deploy` skill). Doppler auto-creates both. The local `doppler.yaml` always points at `dev_personal` so destructive local scripts can never accidentally hit production.
- pnpm only — never npm or yarn
- Turbo task `env` arrays: every env var an app uses must be listed in `turbo.json` for cache correctness

## Required CLIs

MegaRepo is CLI-driven and agent-first. These tools should be installed (only the ones you need):

| CLI | Required | Install |
|---|---|---|
| `brew` | Always | https://brew.sh |
| `gh` | For GitHub ops | `brew install gh` |
| `doppler` | Always (secrets) | `brew install dopplerhq/cli/doppler` |
| `vercel` | For Vercel deploys | `pnpm add -g vercel` |
| `railway` | For Railway deploys | `brew install railway` |
| `flyctl` | For Fly.io deploys | `brew install flyctl` |
| `neonctl` | For Neon databases | `pnpm add -g neonctl` |
| `supabase` | For Supabase databases | `brew install supabase/tap/supabase` |
