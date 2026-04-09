---
description: "Use when setting up MegaRepo for the first time, or when a CLI command fails because a tool is missing or not authenticated."
---

# setup-megarepo

Pre-flight check and bootstrap for the MegaRepo development environment.

## When to use

- First time opening this repo
- A CLI command fails with "command not found"
- A CLI command fails with an auth error
- User says "setup", "bootstrap", "check my environment"

## Step 1: Check CLIs

Run `command -v <tool>` for each. Print a clear table of what's installed vs missing.

### Always required

| CLI | Check | Install | Docs |
|---|---|---|---|
| `brew` | `brew --version` | https://brew.sh | https://docs.brew.sh |
| `git` | `git --version` | `brew install git` | https://git-scm.com/doc |
| `pnpm` | `pnpm --version` | `brew install pnpm` | https://pnpm.io/installation |
| `doppler` | `doppler --version` | `brew install dopplerhq/cli/doppler` | https://docs.doppler.com/docs/cli |

### Install based on what the user needs

| CLI | For | Install | Docs |
|---|---|---|---|
| `gh` | GitHub ops | `brew install gh` | https://cli.github.com/manual |
| `vercel` | Vercel deploys | `pnpm add -g vercel` | https://vercel.com/docs/cli |
| `railway` | Railway deploys | `brew install railway` | https://docs.railway.com/reference/cli-api |
| `flyctl` | Fly.io deploys | `brew install flyctl` | https://fly.io/docs/flyctl |
| `neonctl` | Neon databases | `pnpm add -g neonctl` | https://neon.tech/docs/reference/neon-cli |
| `supabase` | Supabase databases | `brew install supabase/tap/supabase` | https://supabase.com/docs/reference/cli |

Only install what the user actually needs. Ask which deploy targets and databases they plan to use.

## Step 2: Verify installed CLIs

For every installed CLI, run `<tool> --version` to confirm it works. If a CLI is installed but errors, it may need a reinstall or path fix.

## Step 3: Authenticate

For each installed CLI that requires auth, check if already logged in, then login if needed:

```bash
# Doppler (always required)
doppler me          # check if logged in
doppler login       # interactive browser login

# GitHub
gh auth status      # check
gh auth login       # interactive

# Vercel
vercel whoami       # check
vercel login        # interactive

# Railway
railway whoami      # check
railway login       # interactive

# Fly.io
flyctl auth whoami  # check
flyctl auth login   # interactive

# Neon
neonctl me          # check
neonctl auth        # interactive

# Supabase
supabase projects list  # check (will fail if not logged in)
supabase login          # interactive
```

**Important:** Auth commands are interactive — they open a browser. For commands that fail with "non-interactive mode" errors (notably `railway login` and `flyctl auth login`), use the `interactive-cli` skill which wraps them with `script -q` TTY emulation, extracts the auth URL, and opens it in the browser.

Verified non-interactive paths (no `interactive-cli` needed):
- `doppler login -y` — works directly
- `vercel login` — auto-detects agent, opens browser
- `neonctl auth` — auto-opens browser
- `gh auth login` — works with `-w` flag

Verified TTY-required paths (use `interactive-cli` skill):
- `railway login -b` — needs `script -q` wrapper
- `flyctl auth login` — needs `script -q` wrapper

## Step 4: Confirm

Print a final summary: what's installed, what's authenticated, what's still missing. If everything critical is green, tell the user they're ready and suggest: "Say 'create a new app' to get started."
