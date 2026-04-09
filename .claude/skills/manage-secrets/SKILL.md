---
description: "Use when the user wants to set, update, delete, or list secrets for an app, or fork the secret config into multiple environments (dev/stg/prd)."
---

# manage-secrets

## When to use

User says "set a secret", "add an API key", "update my Stripe key", "delete X", "I need a new env var", "make a staging environment".

## When NOT to use

User wants to *use* a secret in code — that's just `doppler run -- <cmd>`. They don't need a skill for that.

## Architectural rules (non-negotiable)

1. **Never echo a secret value to the chat.** Not in commands, not in output, not in confirmations. The user types the value into their own terminal; the agent never sees it.
2. **Never write `.env` files.** Doppler is the source of truth.
3. **Always operate from the app's directory** so `doppler.yaml` auto-resolves the project + config.
4. **When a new secret name is added, also list it in `turbo.json`'s task `env` array** so Turborepo invalidates cache correctly.

## Decision tree

| User intent | Reference |
|---|---|
| Set a new secret or update an existing one | `references/set.md` |
| Delete a secret | `references/delete.md` |
| List secret names (no values) | `references/list.md` |
| Fork single config into dev/stg/prd | `references/add-environment.md` |

## Pre-flight

- Confirm which app the secret belongs to. The user will name the app or you can detect from cwd.
- Confirm the app has a `doppler.yaml` (run `doppler-skill cd apps/{name} && doppler configure get project` mentally — or just `cd` and check).
- If `doppler` is not authenticated → `setup-megarepo` skill.

## Docs

- Doppler CLI secrets reference: https://docs.doppler.com/docs/cli
- `doppler secrets --help` (verify any command before running it)
