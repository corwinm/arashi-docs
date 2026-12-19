---
title: sesh
description: Create or reuse a worktree session in local Rex or tmux.
---

Use sesh to return to an existing worktree session or start one for a new branch.

```sh
aw switch feature-auth --sesh
aw create feature-search --sesh
```

To use sesh by default, set either or both fields in your Arashi configuration.

```json
{
  "defaults": {
    "switch": { "mode": "sesh" },
    "create": { "launch": "sesh" }
  }
}
```

## Choose the destination

- Inside [tmux](/workflows/tmux-and-sesh/), including tmux nested in Rex, Arashi runs sesh in a new tmux window. Older tmux-compatible sesh releases still work. Adding `--tab` keeps that window.
- In a local [Rex](/workflows/rex/) pane outside tmux, use sesh 2.36.0 or later in the 2.x series, the Rex CLI on PATH and an app that permits Remote Control. Arashi verifies the pane owner or matching full `REX_CLIENT`, looks for one active terminal with the exact worktree directory and asks sesh to create a background session if needed. It selects by full session and client IDs.
- Use `--rex --tab` to target the invoking Rex session explicitly. Bare `--tab` bypasses configured launchers. Inside tmux it opens a tmux window. Automatic Rex tab selection requires `TERM_PROGRAM=rex` outside tmux. Explicit `--sesh --tab` in Rex fails with `TAB_DISPOSITION_UNSUPPORTED` because sesh window targeting cannot guarantee the invoking session by full ID.

## Troubleshooting

Check `sesh --version`, `command -v rex` and `rex --autostart=false session inspect "$REX_BLOCK" --json`. Inside tmux, sesh resolves its backend in the new window. For local Rex, use automatic selection or a matching `multiplexer` pin in `sesh.toml`. Conflicting pins, automatic Herdr detection and Rex all-host discovery can prevent safe local routing. Arashi leaves your settings untouched.

If several sessions show the same directory, inspect `rex ls --json` and choose one manually. If display fails after creation, keep the worktrees and use the reported session ID in Rex or run the printed selection command after checking Remote Control. Check existing sessions before repeating a launch. Creation and display are separate operations.
