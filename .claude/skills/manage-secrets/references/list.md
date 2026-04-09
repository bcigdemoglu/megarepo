# List secret names

## Docs

- `doppler secrets --help`

## Rule

Only list **names**, never values. There is no legitimate reason for an agent to print secret values to chat.

## How

```bash
cd apps/{name}
doppler secrets --only-names
```

The `--only-names` flag is critical — without it, `doppler secrets` prints values too.
