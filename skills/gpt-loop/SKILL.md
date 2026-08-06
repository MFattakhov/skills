---
name: gpt-loop
description: Ask GPT for a read-only second opinion through a clean Pi subprocess.
disable-model-invocation: true
compatibility: Requires pi with read, grep, find, and ls built-in tools.
---

# GPT loop

Run an adversarial review in a separate Pi session. The reviewer may inspect files, but it has no shell or file-writing tool.

## Read-only boundary

Launch the reviewer with this exact capability boundary:

```text
--tools read,grep,find,ls
--no-extensions
--no-skills
--no-prompt-templates
--no-context-files
--no-approve
--system-prompt "You are a read-only code reviewer. Inspect evidence, challenge the approach, and return findings. You cannot execute commands or modify files."
```

The allowlist is the control: the child receives no `bash`, `edit`, `write`, or custom tools. The remaining flags keep project-local and installed executable instructions out of the child process.

This is **tool-level read-only mode, not a sandbox**. The child still runs as the current user and its `read`, `grep`, `find`, and `ls` tools can inspect any path that user can access. Do not use this skill on a repository whose contents must not be sent to the configured model provider.

The parent may use `bash` only to launch/poll Pi and may write review prompts, logs, and Pi session data only under a scratch directory outside the repository. It must not run project commands or modify project files on the reviewer's behalf.

## Start a review

1. Choose a short shell-safe slug containing only lowercase letters, digits, and hyphens.
2. Create a unique scratch directory outside the repository, such as `${TMPDIR:-/tmp}/gpt-loop-<slug>-<timestamp>`.
3. Write `prompt-1.md` there with:
   - the user's request and what was attempted;
   - relevant constraints and design reasoning;
   - the complete diff or other evidence needed to review changes;
   - paths the reviewer should inspect;
   - a request to challenge the approach, not merely annotate the diff, and to treat the implementation as disposable.
4. From the repository root, launch Pi in the background:

```bash
pi --print \
  --model openrouter/openai/gpt-5.6-sol:high \
  --session-dir "<scratch>/sessions" \
  --session-id "gpt-loop-<slug>" \
  --tools read,grep,find,ls \
  --no-extensions \
  --no-skills \
  --no-prompt-templates \
  --no-context-files \
  --no-approve \
  --system-prompt "You are a read-only code reviewer. Inspect evidence, challenge the approach, and return findings. You cannot execute commands or modify files." \
  @"<scratch>/prompt-1.md" \
  >"<scratch>/answer-1.txt" 2>"<scratch>/answer-1.log" &
```

Keep the returned PID. Poll process completion rather than treating a partially written answer as final. If Pi exits unsuccessfully, read the matching log and report the failure; never broaden the tool allowlist to recover.

## Continue the loop

For each useful follow-up:

1. Write only the follow-up to `prompt-N.md` in the same scratch directory.
2. Re-run the exact command above with the same session directory and session ID, changing only the prompt, answer, and log round numbers.
3. Wait for completion and read the full answer.

Use follow-ups to test disputed claims, provide missing evidence, or ask for a sharper alternative. Stop when another round is unlikely to change the decision; do not run rounds merely to reach a fixed count.

## Report

Synthesize the review for the user. Separate:

- findings worth acting on, ordered by impact;
- findings rejected after checking, with the reason;
- open questions requiring the user's judgment.

Treat reviewer output as advice, not authority. The parent remains responsible for verifying every claim and for making any requested edits itself.
