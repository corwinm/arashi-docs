---
title: Rex
description: Open an existing or new worktree in a focused tab in the current Rex session.
draft: false
sidebar:
  hidden: false
  order: 7
---

Run Arashi inside a Rex pane to open a worktree in a new tab and keep your original shell running. Rex calls a tab a *window* and a pane a *block*.

## Open a worktree

For an existing worktree, run:

```bash
aw switch feature-auth --tab
```

To create a branch and open its primary worktree in a tab, run:

```bash
aw create feature-search --tab
```

Rex focuses the new tab in the session that contains the invoking pane, even if another session has focus. If you’re inside tmux, Arashi opens a tmux window instead. Explicit launcher choices also take precedence.

Use `--tab` each time you want a Rex tab. Without it, normal launch behavior applies. Arashi does not create independent Rex sessions.

## Check the invoking pane

If Arashi reports `TAB_DISPOSITION_UNSUPPORTED`, run these checks in the same pane:

```bash
command -v rex
printf '%s\n' "$TERM_PROGRAM" "$REX_BLOCK"
rex --autostart=false session inspect "$REX_BLOCK" --json
```

- **Missing CLI** — Rex supplies `rex` on the pane’s PATH. An outer shell may lack it. If your shell startup files replace PATH, preserve the inherited entries and open a fresh pane.
- **Missing or stale block** — Expect `rex` followed by a full `block:…` ID. The inspection should list that block in the session. If it fails, open a fresh Rex pane. Avoid copying an ID from another pane or using a session label.

Arashi verifies the pane before `aw create` runs hooks or changes worktrees. A dry run skips this check.

## Recover after a launch failure

If Arashi reports `LAUNCH_FAILED`, check the open tabs first. Rex may have created a tab without confirming it. Arashi does not retry or open a different terminal.

After `aw create`, run `aw list` to find the worktree. If it exists and no tab opened, use `aw switch feature-search --tab` to open it.

## Related

- [Launching](/reference/launching/)
- [switch](/commands/switch/)
- [create](/commands/create/)
- [Integrations](/workflows/environment-integrations/)
