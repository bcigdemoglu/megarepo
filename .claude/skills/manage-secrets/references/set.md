# Set or update a secret

## Docs

- `doppler secrets set --help`
- `doppler secrets get --help`
- `doppler secrets delete --help`

## Rules

1. **Never put a sensitive value in a command the agent runs directly.** The user types the value into their own terminal via the `!` prefix; the agent never sees it.
2. **Always ask the user about scope** before setting (decision below).
3. The agent CAN run commands that *pipe values between configs* without leaking, as long as the destination's stdout is suppressed (`> /dev/null 2>&1`).

## Decision: shared or separated value

Before setting any secret, ask the user:

> "Do you want this secret to have the **same value in dev and prod** (move fast, single source of truth) or **different values per environment** (recommended for safety — local dev never accidentally uses prod credentials)?"

Recommend **separated** unless the user explicitly says they want fast.

## Path A: separated (recommended)

The user wants `dev_personal` and `prd` to hold different values.

1. `cd apps/{name}` so `doppler.yaml` resolves the project + dev_personal config
2. Tell the user to set the **dev** value first, in their own terminal:
   ```
   ! doppler secrets set SECRET_NAME
   ```
   Doppler prompts interactively. The user types the value, then `Ctrl+D` to finish.
3. After they confirm, tell them to set the **prod** value:
   ```
   ! doppler secrets set SECRET_NAME --config prd
   ```
4. Verify both are set (names only, no values):
   ```bash
   doppler secrets --only-names
   doppler secrets --only-names --config prd
   ```
5. Add `SECRET_NAME` to the relevant task's `env` array in root `turbo.json`

## Path B: shared (move fast)

The user wants the same value in both `dev_personal` and `prd`.

1. `cd apps/{name}`
2. Tell the user to set the value once in `dev_personal`, in their own terminal:
   ```
   ! doppler secrets set SECRET_NAME
   ```
   Interactive — user types value, `Ctrl+D` to finish.
3. The agent then copies the value to `prd` without leaking it:
   ```bash
   doppler secrets get SECRET_NAME --plain --raw \
     | doppler secrets set SECRET_NAME --config prd > /dev/null 2>&1 \
     && echo "copied to prd"
   ```
   The value flows through the pipe, never to the agent's stdout. The destination's table output is suppressed.
4. Verify both configs have it (names only):
   ```bash
   doppler secrets --only-names
   doppler secrets --only-names --config prd
   ```
5. Add `SECRET_NAME` to the relevant task's `env` array in root `turbo.json`

## Single-line non-secret values

For non-secret config (e.g. `LOG_LEVEL`, `NODE_ENV`), the inline form is acceptable in either path:

```bash
doppler secrets set LOG_LEVEL='info'
doppler secrets set LOG_LEVEL='warn' --config prd
```

The agent can run these directly because the value is not sensitive.

## Multiple non-sensitive values at once

```bash
doppler secrets set KEY1='value1' KEY2='value2'
```

Only when none of the values are sensitive.
