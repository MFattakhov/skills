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

Get a second opinion on the work just done from GPT via the [pi](https://github.com/earendil-works/pi-mono) agent, running in the background. Runs iterative review rounds that challenge the diff, the approach, and the design decisions.

**Prerequisites:** `pi` installed and authenticated with OpenRouter — either `export OPENROUTER_API_KEY=sk-or-...` or an entry in `~/.pi/agent/auth.json`:

```json
{ "openrouter": { "type": "api_key", "key": "sk-or-..." } }
```

The skill uses `openrouter/openai/gpt-5.6-sol` by default — adjust the model in `SKILL.md` to match your setup.
