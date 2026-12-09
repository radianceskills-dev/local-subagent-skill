---
name: local-subagent
description: Delegate focused coding, analysis, and multi-step tasks to the `pi` coding-agent CLI in the Local Sandbox. Covers headless invocation, stdin handling, read-only vs edit modes, parallel subagents, model selection, and session resumption.
---

# Local Subagent (`pi` CLI)

The `pi` CLI (`@earendil-works/pi-coding-agent`) is installed in **Local Sandbox** (`/usr/local/bin/pi`) as a wrapper that automatically enforces clean defaults (`--offline`, `--no-session`, `--no-skills`, `--no-context-files`, `--tools read,edit`), while allowing explicit overrides. It can be invoked via `execute_shell_command` to delegate bounded tasks inside `/home/tincan` workspaces.

## Critical Invocation Rules

1. **Always close stdin with `< /dev/null`:** In non-TTY shells (`execute_shell_command`), `pi -p` hangs waiting for stdin EOF unless `< /dev/null` is appended.
2. **Always pass `-p --offline`:** `-p` runs headlessly (never launch interactive TUI mode), and `--offline` skips startup update/network checks.
3. **Wrap with `timeout`:** `pi` does not have a built-in `--print-timeout` flag, so use `timeout <seconds>s pi ...` (and an appropriate `timeout_ms` on `execute_shell_command`).

## When to Use `pi`

- **Codebase exploration & Q&A:** Summarizing modules, tracing call paths, or finding bugs in read-only mode (`--tools read,grep,find,ls`).
- **Targeted implementation & refactoring:** Writing isolated functions, tests, or refactors inside a specific `workdir`.
- **Code review & second opinions:** Reviewing a diff or proposing architectural trade-offs.
- **Parallel sub-tasks:** Running multiple `pi` workers concurrently on independent directories or questions.

**When NOT to use it:**
- Simple one-line shell checks (`ls`, `grep`, `git status`, reading a single known file) — run those directly.
- Tasks targeting another host/device (e.g., `MyDevice`) — `pi` in Local Sandbox only sees the Local Sandbox filesystem.

## Configured Models (`trendyhome`)

List all configured models with `pi --list-models`. Working models in `/home/tincan/.pi/agent/models.json`:

| Model ID | Notes |
| --- | --- |
| `trendyhome/copilot/fusion-standard` | Fast, reliable default for coding/analysis |
| `trendyhome/gpt-5.6-terra` | General coding & reasoning |
| `trendyhome/gpt-6-luna` | General coding & reasoning |
| `trendyhome/devin/swe-1-6-slow` | Reasoning-enabled SWE model (`--thinking` supported) |
| `trendyhome/gemini-4-hydrogen-xhigh` | Reasoning-enabled (`--thinking` supported) |

## How to Invoke `pi`

Always run on **`Local Sandbox`** with `workdir` set to the target repository or folder.

### 1. Read-Only Analysis (Recommended Default)
Restrict tools to read-only inspection (`read,grep,find,ls`) or `--no-tools` for pure Q&A:
```bash
timeout 90s pi --offline -p \
  --model trendyhome/copilot/fusion-standard \
  --tools read,grep,find,ls \
  --thinking low \
  "Summarize the architecture of src/ and list any potential race conditions." \
  < /dev/null
```

### 2. Editing Files in a Workspace
Default tools (`read,bash,edit,write`) are enabled when `--tools` is omitted:
```bash
timeout 180s pi --offline -p \
  --model trendyhome/copilot/fusion-standard \
  --thinking medium \
  "Add unit tests for parser.ts and run the test suite." \
  < /dev/null
```

### 3. Structured Event Stream (JSON)
Use `--mode json` for NDJSON event output (note: `pi` emits one JSON event per line, not a single summary object):
```bash
timeout 90s pi --offline -p --mode json \
  --model trendyhome/copilot/fusion-standard \
  --tools read,grep,find,ls \
  "Inspect package.json and list all test scripts." \
  < /dev/null
```

### 4. Resuming a Session
To continue the most recent session in the same `workdir`, pass `-c` (`--continue`), or target a specific session with `--session <path|id>`:
```bash
timeout 90s pi --offline -p -c \
  --model trendyhome/copilot/fusion-standard \
  "Now check if those race conditions affect the worker pool." \
  < /dev/null
```
(For ephemeral one-off runs that should not be saved, pass `--no-session`.)

### 5. Running Multiple Parallel Subagents
Multiple `pi` instances can run concurrently in the same shell call using background jobs (`&`) + `wait`:
- **Always pass `--no-session`** (or separate `--session <file>` / `--session-dir <dir>` per worker) so concurrent workers do not race on the same `workdir` session history.
- **Avoid write conflicts:** Use read-only `--tools read,grep,find,ls` for parallel analysis, or assign each worker to disjoint files/directories if editing.
- **Redirect each worker's output** to its own temp file, then `wait` and print/clean up:

```bash
timeout 120s sh -c '
  pi --offline -p --no-session --tools read,grep,find,ls \
    --model trendyhome/copilot/fusion-standard \
    "Audit src/auth/ for edge cases." < /dev/null > /tmp/pi_1.out 2>&1 &
  p1=$!

  pi --offline -p --no-session --tools read,grep,find,ls \
    --model trendyhome/copilot/fusion-standard \
    "Audit src/api/ for input validation bugs." < /dev/null > /tmp/pi_2.out 2>&1 &
  p2=$!

  wait $p1; e1=$?
  wait $p2; e2=$?
  echo "=== worker 1 (exit $e1) ==="; cat /tmp/pi_1.out
  echo "=== worker 2 (exit $e2) ==="; cat /tmp/pi_2.out
  rm -f /tmp/pi_1.out /tmp/pi_2.out
'
```

## Flag Reference

- `--model <provider/id>` (or `--model <provider/id>:<thinking>`)
- `--thinking off|minimal|low|medium|high|xhigh|max`
- `--mode text|json|rpc` (output format)
- `--tools read,grep,find,ls` / `--no-tools` (tool restriction)
- `-c` / `--continue` or `--session <path|id>` (session resumption)
- `--no-session` (ephemeral run; required/recommended for parallel workers)
- `--system-prompt "..."` / `--append-system-prompt "..."`
- `--no-skills`, `--no-context-files`, `--no-mcp` (skip extra context for faster/minimal runs)
