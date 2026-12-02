---
name: local-subagent
description: Delegate focused coding, analysis, and multi-step tasks to the `subagent` CLI in the Local Sandbox. Explains when to use it, how to invoke it headlessly with safe modes and structured output, and what to expect.
---

# Local Subagent (`subagent` CLI)

A standalone `subagent` CLI is installed in **Local Sandbox** (`/usr/local/bin/subagent`) and can be invoked via `execute_shell_command` to delegate self-contained tasks inside `/home/tincan` workspaces.

## When to Use `subagent`

Use `subagent` when delegating bounded work that benefits from an isolated context window:
- **Codebase exploration & Q&A:** Summarizing unfamiliar modules, tracing call paths, or finding bugs in read-only mode.
- **Targeted implementation & refactoring:** Writing isolated functions, tests, or refactors inside a specific project directory.
- **Code review & second opinions:** Reviewing a diff or proposing architectural trade-offs.
- **Iterative sub-tasks:** Running a multi-turn investigation where each follow-up resumes the same `conversation_id`.

**When NOT to use it:**
- Simple one-line shell checks (`ls`, `grep`, `git status`, reading a single known file) — run those directly.
- Interactive prompts — `subagent` must always be run headlessly (`-p`), never in interactive TUI mode.
- Tasks targeting another host/device (e.g., `MyDevice`) — `subagent` in Local Sandbox only sees the Local Sandbox filesystem.

## How to Invoke It

Always run `subagent` on **`Local Sandbox`** with `workdir` set to the target repository or folder.

### 1. Read-Only Analysis (Recommended Default)
```bash
subagent -p "Summarize the architecture of src/ and list any potential race conditions." \
  --mode plan \
  --effort low \
  --output-format json \
  --print-timeout 60s
```

### 2. Editing Files in a Workspace
```bash
subagent -p "Add unit tests for parser.ts and run the test suite." \
  --mode accept-edits \
  --effort medium \
  --output-format json \
  --print-timeout 180s
```

### 3. Autonomous / Unattended Execution
For multi-step tasks that need command execution without interactive approval:
```bash
subagent -p "Diagnose and fix the failing build." \
  --mode auto \
  --sandbox \
  --output-format json \
  --print-timeout 240s
```
Use `--dangerously-skip-permissions` only when full unattended tool execution is explicitly appropriate for the task.

### 4. Resuming a Subagent Conversation
Every JSON response includes a `conversation_id`. Pass it back to continue the same subagent thread:
```bash
subagent -r "<conversation_id>" \
  -p "Now apply the fix you proposed in step 2." \
  --mode accept-edits \
  --output-format json \
  --print-timeout 120s
```

## Key Flags & Options

| Flag | Purpose | Notes |
| --- | --- | --- |
| `-p`, `--print` | Headless single-turn execution | **Always required** when calling from a tool shell |
| `--mode <mode>` | Permission level | `plan` (read-only), `accept-edits`, `auto` |
| `--output-format <fmt>` | Output format | `json` (recommended), `stream-json`, `text` |
| `--json-schema <schema>` | Enforce structured JSON | Accepts inline JSON schema or file path |
| `--model <id>` | Select model | Run `subagent models` to list available IDs |
| `--effort <level>` | Reasoning depth | `low`, `medium`, `high`, `xhigh`, `max` |
| `--print-timeout <dur>` | CLI turn timeout | e.g. `30s`, `120s`, or `0` to wait until completion |
| `-r`, `--conversation <id>` | Resume session | Continues a prior `conversation_id` |
| `--add-dir <path>` | Extra workspace dir | Repeatable |
| `--sandbox` | Restricted terminal | Recommended with `--mode auto` |

## What to Expect

- **Latency & Model Defaults:**
  - Simple `plan` + `--effort low` (or `--model gemini-4-hydrogen-low`) queries typically return in **3–10 seconds**.
  - Leaving `--model` / `--effort` at defaults on quick prompts can be slow and hit `--print-timeout 30s` (`DEADLINE_EXCEEDED`). Specify `--effort low` for fast lookups and reserve higher effort for complex coding/debugging.
  - Multi-file analysis or edit-and-test loops can take **30–180+ seconds**.
  - Set `--print-timeout` to match or stay slightly below `execute_shell_command`'s `timeout_ms` (or use `background=true` with `--print-timeout 0` for long jobs).
- **Built-in Web Lookup in `--mode plan`:**
  - `subagent` has built-in web grounding and can answer live/current web queries in `--mode plan` without needing shell `curl` or bash permissions.
- **Headless Permission Gotcha (`denied_actions`):**
  - In `--mode plan`, if `subagent` attempts a `Bash` (`command`) tool call, headless mode auto-denies it, prints a plain-text warning before the JSON (`jetski: no output produced...`), and still exits `0` with `"status": "SUCCESS"` and `"response": ""` plus `"denied_actions"`.
  - **Workarounds:**
    - For pure reasoning, Q&A, or web queries in `--mode plan`, explicitly instruct `subagent` in the prompt *"answer without running shell commands or tools"*.
    - For tasks that genuinely need shell execution, use `--mode auto --sandbox` or `--dangerously-skip-permissions` (or allow-rules in `settings.json`).
    - When parsing `--output-format json`, check that `"response"` is non-empty and `"denied_actions"` is absent, and scan for the JSON object in case a warning line precedes `{...}`.
- **JSON Output Structure (`--output-format json`):**
  ```json
  {
    "conversation_id": "...",
    "status": "SUCCESS",
    "response": "...",
    "duration_seconds": 3.72,
    "num_turns": 1,
    "usage": { "input_tokens": 10830, "output_tokens": 87, "total_tokens": 10917 }
  }
  ```
- **Failures & Timeouts:** If the CLI hits `--print-timeout`, it exits non-zero (e.g., `DEADLINE_EXCEEDED`). Retry with a higher `--print-timeout`, narrower prompt scope, or lower `--effort`.
- **Verification:** Always verify changes made by `subagent` (e.g., inspect `git diff`, read edited files, or run tests) before reporting completion.
