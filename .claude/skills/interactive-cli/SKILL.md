---
description: "Use when a CLI command requires an interactive terminal (TTY) that the agent shell cannot provide. Covers login flows, interactive prompts, and any command that fails with 'non-interactive mode' errors."
---

# interactive-cli

## When to use

- A command fails with "Cannot login in non-interactive mode", "EOF", or similar TTY errors
- A command needs to display a URL and wait for browser-based auth
- A command has interactive prompts that can't be bypassed with flags

## Pattern

macOS `script -q` emulates a TTY. Combined with background execution and a known output file, we can run interactive commands, read their output, and surface URLs/codes to the user.

### Step 1: Start the command with TTY emulation

```bash
OUTFILE=/tmp/megarepo-interactive-$(date +%s).txt
script -q "$OUTFILE" <command> <args>
```

Run this with `run_in_background: true` so the agent isn't blocked.

### Step 2: Read the output after a brief delay

```bash
sleep 3 && cat /tmp/megarepo-interactive-*.txt | strings
```

Use `strings` to strip ANSI escape codes and binary noise from `script` output.

### Step 3: Extract and open URLs

```bash
grep -oE 'https://[^ ]+' /tmp/megarepo-interactive-*.txt | head -1
```

Then open in the user's browser:
```bash
open "<extracted-url>"
```

### Step 4: Wait for completion

The background task will notify on completion. Then verify:
```bash
<tool> whoami  # or whatever checks auth status
```

### Step 5: Clean up

```bash
rm -f /tmp/megarepo-interactive-*.txt
```

## Common interactive commands and their workarounds

Always check `<tool> login --help` first — many CLIs have flags that skip the interactive prompt:

| CLI | Non-interactive flag | Fallback to script pattern |
|---|---|---|
| `doppler` | `doppler login -y` | Not needed — `-y` works |
| `vercel` | Auto-detects agent, opens browser | Not needed |
| `neonctl` | Auto-opens browser | Not needed |
| `railway` | None — always requires TTY | `script -q $OUTFILE railway login -b` |
| `flyctl` | None — always requires TTY | `script -q $OUTFILE flyctl auth login` |
| `supabase` | `supabase login` opens browser | Usually works directly |
| `gh` | `gh auth login` is interactive | `script -q $OUTFILE gh auth login -w` |

## Notes

- `script -q <file> <cmd>` on macOS writes the full terminal transcript (including escape codes) to `<file>`. Use `strings` or `sed` to clean it.
- Some auth flows time out after ~60 seconds. If the background task fails, retry.
- Never automate password entry. The pattern is: surface the URL → user completes in browser → verify auth status.
