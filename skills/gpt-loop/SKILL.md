---
name: gpt-loop
description: Get a second opinion on the work just done from GPT via opencode, running in the background.
disable-model-invocation: true
---

After finishing the task, get a second opinion via `opencode`. It can run long, so run it in the BACKGROUND and read the answer when it finishes.

Use the session scratchpad directory (given in your system prompt) for all output files. Number rounds: `so-1`, `so-2`, ...

## Prerequisites

Installed opencode version: !`opencode --version`

## Round 1

Assemble a prompt that gives the reviewer everything it needs: a clear statement of what was attempted, the relevant context, and the diff (e.g. `git diff master...` or `but diff`, whichever fits). Ask the reviewer to not just review the diff but also challenge the approach, the design decisions, and the reasoning behind the changes — treating the diff as a trashable draft. Then launch in the background:

```bash
OPENCODE_PERMISSION='{"read":{"**":"allow"},"external_directory":{"**":"allow"}}' opencode run --print-logs -m openrouter/openai/gpt-5.6-sol --variant high "<prompt + diff/context>" > <scratchpad>/so-1.txt 2> <scratchpad>/so-1.log
```

- Poll `so-1.log` for progress while it runs.
- Read `so-1.txt` when it finishes.

## Follow-ups

Continue the SAME session with `-c` and bump the number each round:

```bash
OPENCODE_PERMISSION='{"read":{"**":"allow"},"external_directory":{"**":"allow"}}' opencode run -c --print-logs --variant high "<follow-up>" > <scratchpad>/so-2.txt 2> <scratchpad>/so-2.log
```

Run several rounds based on the difficulty and size of the changes. Each round: poll the `.log`, read the `.txt` when done, decide whether another round is warranted, then report the reviewer's findings back to the user.
