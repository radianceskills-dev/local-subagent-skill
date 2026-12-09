# local-subagent-skill

[![skills.sh](https://skills.sh/b/radianceskills-dev/local-subagent-skill)](https://skills.sh/radianceskills-dev/local-subagent-skill)

An agent skill instructing AI assistants on how and when to delegate tasks (including parallel subagents) to two Local Sandbox CLIs:

- **`subagent`** — a high-reasoning delegation CLI with a fixed, preselected model (Gemini 4 Hydrogen XHigh). No model selection needed or allowed.
- **`pi`** (`@earendil-works/pi-coding-agent`) — a flexible coding-agent CLI with five configured models (default: `gpt-5.6-terra` or `gpt-6-luna`; the others are for easy tasks), tool restriction, and JSON event streams.

## Install

```bash
npx skills add radianceskills-dev/local-subagent-skill
```
