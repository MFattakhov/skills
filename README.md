# Agent Skills

A collection of [agent skills](https://skills.sh) for Claude Code, Cursor, Codex, and other coding agents.

## Install

```bash
npx skills add MFattakhov/skills
```

Or install a specific skill:

```bash
npx skills add MFattakhov/skills --skill gpt-loop
```

## Skills

### gpt-loop

Get a second opinion on the work just done from GPT via [opencode](https://opencode.ai), running in the background. Runs iterative review rounds that challenge the diff, the approach, and the design decisions.

**Prerequisites:** `opencode` installed and configured with an OpenRouter provider (the skill uses `openrouter/openai/gpt-5.6-sol` by default — adjust the model in `SKILL.md` to match your setup).
