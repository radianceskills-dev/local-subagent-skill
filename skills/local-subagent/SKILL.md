---
name: local-subagent
description: Delegate focused coding, analysis, and multi-step tasks to the `subagent` and `pi` CLIs in the Local Sandbox. Covers headless invocation, stdin handling, read-only vs edit modes, parallel subagents, random CLI selection where both apply, fixed vs selectable models, and session resumption.
---

# Local Subagents (`subagent` + `pi` CLIs)

Two delegation CLIs are installed in **Local Sandbox** and can be invoked via `execute_shell_command` to delegate bounded tasks inside `/home/tincan` workspaces:

| CLI | Path | Model | Best for |
| --- | --- | --- | --- |
| `subagent` | `/usr/local/bin/subagent` | **Fixed:** Gemini 4 Hydrogen (XHigh) — preselected, not overridable | Hard reasoning, deep code review, tricky multi-step implementation |
| `pi` | `/usr/local/bin/pi` | Selectable (`--model`, see below) | Fast/cheap exploration, targeted edits, parallel workers, JSON event streams |

**Choosing:** reach for `subagent` when the task needs maximum reasoning quality; reach for `pi` when speed, cost, model variety, tool restriction, or structured event output matters. **When both CLIs are applicable, pick one at random** (roughly 50/50 — e.g. `[ $((RANDOM % 2)) -eq 0 ]` in the sandbox shell) instead of always defaulting to the same CLI. Both can run concurrently.

---

# 1. `subagent` CLI

`subagent` runs a high-reasoning coding agent with the model **hardcoded to Gemini 4 Hydrogen (XHigh)**. Calling it never needs — and cannot use — model selection.

## Critical Invocation Rules

1. **Never pass `--model` or `--effort`:** they are rejected with exit code 2. The model/reasoning level is fixed by the wrapper.
2. **Attach the prompt with `=`:** use `--print="your prompt"` (or `-p="your prompt"`). A bare `-p "text"` misparses and swallows the next flag as the prompt.
3. **Durations need units:** `--print-timeout=150s`, not `150`.
4. **Headless = `--print`:** never launch the interactive TUI. Print mode runs tools (read/edit/bash) without permission prompts, so bound the task clearly and set an appropriate `timeout_ms` on `execute_shell_command`.

## How to Invoke `subagent`

Always run on **`Local Sandbox`** with `workdir` set to the target repository or folder.

### Read-Only Analysis / Second Opinion
```bash
subagent --print-timeout=150s \
  --print="Review src/worker-pool.ts for race conditions. Do not modify any files; report findings only."
```

### Implementation / Refactoring in a Workspace
```bash
subagent --print-timeout=300s \
  --print="Add unit tests for parser.ts and run the test suite. Report what changed."
```
For extra safety on untrusted tasks, add `--sandbox` (terminal restrictions) or `--mode plan` (planning only).

### Extra Directories
```bash
subagent --add-dir /home/tincan/other-repo --print-timeout=150s \
  --print="Compare the API client in this repo with /home/tincan/other-repo and list divergences."
```

### Resuming a Session
```bash
subagent -c --print-timeout=150s --print="Now check whether those findings affect the retry path."
```
`-c`/`--continue` resumes the most recent conversation in the same project; `--conversation <id>` targets a specific one (`subagent conversations list`).

### Useful Flags (model flags intentionally absent)
- `--print="..."` / `-p="..."` — headless single prompt
- `--print-timeout=<duration>` — e.g. `150s`, `5m` (default `0s` = wait for completion)
- `--output-format text|json|stream-json` — structured output
- `--add-dir <path>` — additional workspace directories (repeatable)
- `-c` / `--continue`, `--conversation <id>` — session resumption
- `--mode accept-edits|auto|plan` — execution mode
- `--sandbox` — terminal restrictions
- `--dangerously-skip-permissions` — auto-approve everything (avoid unless needed)
- `--disable-slash-commands`, `--settings <json|file>` — session tweaks

### Parallel `subagent` Workers
Run each worker in a **separate `workdir`** (sessions are per-project) and redirect output to its own temp file, then `wait` and collect. Prefer read-only prompts for parallel runs; if editing, assign disjoint directories. When the tasks fit both CLIs, randomly mix `subagent` and `pi` workers rather than running all workers on one CLI (see the mixed example in the `pi` section).

---

# 2. `pi` CLI

The `pi` CLI (`@earendil-works/pi-coding-agent`) is installed in **Local Sandbox** (`/usr/local/bin/pi`) as a wrapper that automatically enforces clean defaults (`--offline`, `--no-session`, `--no-skills`, `--no-context-files`, `--tools read,edit`), while allowing explicit overrides. It offers selectable models and fine-grained tool restriction.

## Critical Invocation Rules

1. **Always close stdin with `< /dev/null`:** In non-TTY shells (`execute_shell_command`), `pi -p` hangs waiting for stdin EOF unless `< /dev/null` is appended.
2. **Always pass `-p --offline`:** `-p` runs headlessly (never launch interactive TUI mode), and `--offline` skips startup update/network checks.
3. **Wrap with `timeout`:** `pi` does not have a built-in print-timeout flag, so use `timeout <seconds>s pi ...` (and an appropriate `timeout_ms` on `execute_shell_command`).

## Configured Models (`trendyhome`)

List all configured models with `pi --list-models`. **Only these five models are configured** in `/home/tincan/.pi/agent/models.json` — do not pass any other model ID.

**Model selection policy:** default to `trendyhome/gpt-5.6-terra` or `trendyhome/gpt-6-luna` for normal coding, analysis, and multi-step tasks. Use the other three models only for easy, lightweight tasks (quick lookups, simple summaries, trivial edits).

| Model ID | Role |
| --- | --- |
| `trendyhome/gpt-5.6-terra` | **Default** — general coding & reasoning |
| `trendyhome/gpt-6-luna` | **Default alternative** — general coding & reasoning |
| `trendyhome/copilot/fusion-standard` | Easy tasks — fast, cheap exploration |
| `trendyhome/gemini-flash-lite-latest` | Easy tasks — fastest/lightest lookups & summaries |
| `trendyhome/devin/swe-1-6-slow` | Easy, well-scoped SWE tasks — reasoning-enabled (`--thinking` supported) |

## How to Invoke `pi`

Always run on **`Local Sandbox`** with `workdir` set to the target repository or folder.

### 1. Read-Only Analysis (Recommended Default)
Restrict tools to read-only inspection (`read,grep,find,ls`) or `--no-tools` for pure Q&A:
```bash
timeout 90s pi --offline -p \
  --model trendyhome/gpt-5.6-terra \
  --tools read,grep,find,ls \
  --thinking low \
  "Summarize the architecture of src/ and list any potential race conditions." \
  < /dev/null
```

### 2. Editing Files in a Workspace
The wrapper defaults to `--tools read,edit`; pass `--tools read,bash,edit,write` explicitly to enable shell commands and file creation:
```bash
timeout 180s pi --offline -p \
  --model trendyhome/gpt-5.6-terra \
  --tools read,bash,edit,write \
  --thinking medium \
  "Add unit tests for parser.ts and run the test suite." \
  < /dev/null
```

### 3. Structured Event Stream (JSON)
Use `--mode json` for NDJSON event output (note: `pi` emits one JSON event per line, not a single summary object):
```bash
timeout 90s pi --offline -p --mode json \
  --model trendyhome/gpt-5.6-terra \
  --tools read,grep,find,ls \
  "Inspect package.json and list all test scripts." \
  < /dev/null
```

### 4. Resuming a Session
To continue the most recent session in the same `workdir`, pass `-c` (`--continue`), or target a specific session with `--session <path|id>`:
```bash
timeout 90s pi --offline -p -c \
  --model trendyhome/gpt-5.6-terra \
  "Now check if those race conditions affect the worker pool." \
  < /dev/null
```
(For ephemeral one-off runs that should not be saved, pass `--no-session`.)

### 5. Running Multiple Parallel Subagents
Multiple workers (`pi` and/or `subagent`) can run concurrently in the same shell call using background jobs (`&`) + `wait`:
- **Randomly mix CLIs where applicable:** when the tasks fit both `pi` and `subagent`, assign workers to the two CLIs at random instead of running every worker on the same CLI.
- **Always pass `--no-session` to `pi`** (or separate `--session <file>` / `--session-dir <dir>` per worker) so concurrent workers do not race on the same `workdir` session history. Run at most one `subagent` per `workdir` (its sessions are per-project).
- **Avoid write conflicts:** Use read-only `--tools read,grep,find,ls` for parallel analysis, or assign each worker to disjoint files/directories if editing. `subagent` has no tool-restriction flag — enforce read-only behavior in its prompt ("Do not modify any files").
- **Redirect each worker's output** to its own temp file, then `wait` and print/clean up:

```bash
timeout 150s sh -c '
  pi --offline -p --no-session --tools read,grep,find,ls \
    --model trendyhome/gpt-5.6-terra \
    "Audit src/auth/ for edge cases." < /dev/null > /tmp/w1.out 2>&1 &
  p1=$!

  subagent --print-timeout=140s \
    --print="Audit src/api/ for input validation bugs. Do not modify any files; report findings only." \
    > /tmp/w2.out 2>&1 &
  p2=$!

  wait $p1; e1=$?
  wait $p2; e2=$?
  echo "=== worker 1: pi (exit $e1) ==="; cat /tmp/w1.out
  echo "=== worker 2: subagent (exit $e2) ==="; cat /tmp/w2.out
  rm -f /tmp/w1.out /tmp/w2.out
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

---

## When NOT to Delegate (either CLI)

- Simple one-line shell checks (`ls`, `grep`, `git status`, reading a single known file) — run those directly.
- Tasks targeting another host/device (e.g., `MyDevice`) — both CLIs in Local Sandbox only see the Local Sandbox filesystem.
