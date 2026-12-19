---
title: Rex
description: Open a worktree in its own Rex session or add a tab to the current session.
draft: false
sidebar:
  hidden: false
  order: 7
---

From a Rex pane, choose a separate session for independent tabs and panes or a new tab alongside your current shell. Rex calls a tab a *window* and a pane a *block*.

## Open a separate session

Run either command from the Rex pane you want to leave open.

```bash
aw switch feature-auth --rex
aw create feature-search --rex
```

Each invocation creates a fresh session with one shell in the selected worktree. Create implies launch and switch and opens only the primary worktree. Return to the original session in Rex to resume your tabs and panes. Repeating the command creates another session even if the label matches. Arashi leaves sessions running when you remove worktrees.

Native sessions need neither tmux nor sesh. Use [sesh](/workflows/sesh/) 2.36+ to reuse a local session by path. Nested [tmux](/workflows/tmux-and-sesh/) takes precedence for sesh. Plain commands retain their automatic behavior, including tmux precedence. To opt in for either command, set the corresponding default in your configuration.

```json
{
  "defaults": {
    "switch": { "mode": "rex" },
    "create": { "launch": "rex" }
  }
}
```

Explicit launchers override defaults. Use `aw switch feature-auth --launch --ignore-configured-launcher` for automatic launch or `aw create feature-search --no-launch` to skip launch. Plain `--tab` bypasses named defaults. Avoid combining `--rex` with other launchers or `--cd`. Launches are unavailable with `--json`.

## Open a tab

For an existing worktree, run:

```bash
aw switch feature-auth --tab
```

To create a branch and open its primary worktree in a tab, run:

```bash
aw create feature-search --tab
```

Rex focuses the new tab in the session that contains the invoking pane, even if another session has focus. If you’re inside tmux, Arashi opens a tmux window instead. Explicit launcher choices also take precedence.

Use `--rex --tab` to request a Rex tab explicitly, including inside tmux. Tabs need no app control and create no session.

## Check the invoking pane

If Arashi reports `TAB_DISPOSITION_UNSUPPORTED`, run these checks in the same pane:

```bash
command -v rex
printf '%s\n' "$TERM_PROGRAM" "$REX_BLOCK"
rex --autostart=false session inspect "$REX_BLOCK" --json
```

- **Missing CLI** — Rex supplies `rex` on the pane’s PATH. An outer shell may lack it. If your shell startup files replace PATH, preserve the inherited entries and open a fresh pane.
- **Missing or stale block** — Expect `rex` followed by a full `block:…` ID. The inspection should list that block in the session. If it fails, open a fresh Rex pane. Avoid copying an ID from another pane or using a session label.

For sessions, Rex must support keyed creation with an initial shell. The pane owner or a full `REX_CLIENT` ID must identify an attached app that supports `session.select`. If both exist, they must agree. Check the exact block and client IDs with the commands below. Never infer the invoking app from the order of attached clients.

```bash
rex --autostart=false api call -s "$REX_BLOCK" session.list_blocks
rex --autostart=false client ls -s "$REX_BLOCK" --json
```

Arashi verifies the pane before `aw create` runs hooks or changes worktrees. A dry run skips this check.

## Recover after a launch failure

**Sessions.** Remote Control can be disabled even if the app advertises selection support. Arashi never changes permissions. If selection fails, the error includes the new label, full session ID and a selection-only command. Choose that session manually or use the command in the original pane. Keep the worktrees and avoid repeating creation. If creation timed out, Arashi can replay the same request once with its original key. Check Rex sessions before starting another launch if the result remains unknown.

**Tabs.** If Arashi reports `LAUNCH_FAILED`, check the open tabs first. Rex may have created a tab without confirming it. Arashi does not retry or open a different terminal.

After `aw create`, run `aw list` to find the worktree. If it exists and no tab opened, use `aw switch feature-search --rex --tab` to open it.

## Related

- [Launching](/reference/launching/)
- [switch](/commands/switch/)
- [create](/commands/create/)
- [Integrations](/workflows/environment-integrations/)
