# Set or update a secret

## Docs

- `doppler secrets set --help`

## Rule

**Never put the secret value in a command the agent runs.** The value lives only in the user's terminal session and Doppler.

## How

1. `cd apps/{name}` so `doppler.yaml` resolves the project + config
2. Tell the user to run, in their own session (the `!` prefix runs it inline so the value stays out of chat history):
   ```
   ! doppler secrets set SECRET_NAME
   ```
   Doppler will prompt interactively for the value. The user types it. Press enter, then `Ctrl+D` to finish.
3. After the user confirms, verify the secret exists (name only, no value):
   ```bash
   doppler secrets --only-names | grep SECRET_NAME
   ```
4. Add `SECRET_NAME` to the relevant task's `env` array in the root `turbo.json`:
   ```json
   {
     "tasks": {
       "build": { "env": ["SECRET_NAME"] }
     }
   }
   ```
5. If the app deploys to Vercel/Railway/Fly and the deploy target has Doppler sync set up, the secret will appear at the deploy target automatically. If not yet synced, see the `deploy` skill.

## Single-line non-secret values

For non-secret config (e.g. `LOG_LEVEL`, `NODE_ENV`), the inline form is acceptable — no prompt needed:

```bash
doppler secrets set LOG_LEVEL='info'
```

But default to the interactive form for anything that looks like a credential.

## Multiple secrets at once

```bash
doppler secrets set KEY1='value1' KEY2='value2'
```

Only do this when none of the values are sensitive.
