# Delete a secret

## Docs

- `doppler secrets delete --help`

## How

1. `cd apps/{name}` so `doppler.yaml` resolves the project + config
2. Confirm with the user which secret(s) to delete
3. Delete:
   ```bash
   doppler secrets delete SECRET_NAME -y
   ```
   Multiple at once:
   ```bash
   doppler secrets delete KEY1 KEY2 KEY3 -y
   ```
4. Remove the name from the relevant task's `env` array in `turbo.json` if it was listed there
5. If the deploy target has Doppler sync, the deletion propagates automatically
