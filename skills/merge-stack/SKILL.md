---
name: merge-stack
description: Merge a stack of PRs on GitHub via the gh-stack extension, then pull the merged changes into the local GitButler workspace.
---

Merge stacked PRs with the `gh stack` extension, then sync GitButler.

## Prerequisites

gh-stack extension (install if missing: `gh extension install github/gh-stack`): !`gh extension list 2>/dev/null | grep -i stack || echo "NOT INSTALLED"`

## 1. Show open PRs and their stacks

Open PRs:

!`gh pr list --json number,title,headRefName,baseRefName 2>&1`

Reconstruct the stacks from the list above: a PR whose base branch is another open PR's head branch is stacked on top of it; a PR based on the trunk is a stack bottom (or standalone). Present each stack to the user bottom→top with PR numbers, e.g.:

```
Stack:
  #41 Add auth middleware   (base: main)      ← bottom
  #42 Add API routes        (base: auth-mw)
  #43 Wire up UI            (base: api-routes) ← top
Standalone: #40 Fix typo
```

## 2. Merge the stack

`gh stack merge <pr-number>` merges every PR in the stack up to and including the given one into the base branch, all-or-nothing: if any PR can't be merged, none are. Preferred merge method is **rebase**:

```bash
gh stack merge <top-pr-number> --merge-method rebase
```

- Merge the whole stack: pass the top PR number (or a stack number to merge a stack not checked out locally).
- Merge only the lower layers: pass a lower PR number — the layers above stay open.
- Add `--yes` to skip the confirmation prompt in non-interactive runs. Always pass `--merge-method rebase` explicitly — otherwise a non-interactive merge silently reuses the last-used method.
- If the base branch uses a merge queue, PRs are queued instead of merged directly and `--merge-method` is ignored with a warning (the queue picks the method).

Verify: the merged PRs drop out of `gh pr list` / show as merged in `gh pr list --state merged`.

## 3. Pull merged changes into GitButler

Current GitButler workspace: !`but status 2>&1 | head -30`

The stack was created from GitButler, so finish by updating the workspace:

```bash
but pull
```

This fetches the updated base, removes the local branches now marked `(merged upstream)`, and rebases any remaining workspace branches onto the new base. If commits come back conflicted, resolve them oldest-first (`but resolve <commit>`, edit, `but resolve finish`) — see the gitbutler skill.

Verify: `but status` shows no `(merged upstream)` branches and the base at the new trunk tip.
