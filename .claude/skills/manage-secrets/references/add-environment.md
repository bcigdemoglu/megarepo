# Use a different environment (dev/stg/prd)

## Docs

- `doppler configs --help`
- `doppler configs clone --help`

## Reality check

When you create a Doppler project, Doppler **automatically creates four configs**:

| Config | Environment | Purpose |
|---|---|---|
| `dev` | `dev` | Shared dev secrets |
| `dev_personal` | `dev` | Per-developer overrides (auto-created on `doppler setup`) |
| `stg` | `stg` | Staging |
| `prd` | `prd` | Production |

You don't need to "create" any of them. They're empty by default until you set secrets in them.

MegaRepo's `doppler.yaml` defaults to `prd`. To use a different environment, change the config in `doppler.yaml` or pass `--config` per command.

## Common operations

### Switch this app's default config

Edit `apps/{name}/doppler.yaml`:
```yaml
setup:
  project: megarepo-{name}
  config: dev_personal  # or dev, stg
```

### Run a one-off command against a different config

```bash
doppler run --config dev -- pnpm dev
```

### Set a secret value in a specific environment without changing the default

```bash
doppler secrets set KEY_NAME --config dev
# (interactive — see references/set.md for the agent-safe pattern)
```

### Copy all secrets from one environment to another

When you want `dev` to start with the same values as `prd`:
```bash
doppler secrets download --config prd --no-file --format env | doppler secrets upload --config dev
```

## When to actually create a new config

Only when you need *additional* configs beyond the defaults — e.g. a `prd_canary` that inherits from `prd`. This is rare for vibe-coding solo work.

```bash
doppler configs create prd_canary --environment prd -p megarepo-{name}
```
