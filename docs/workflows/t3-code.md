---
title: T3 Code
description: Start a T3 Code task in a new workspace or an existing checkout.
draft: false
sidebar:
  hidden: false
---

Start a T3 Code thread in a new coordinated or standalone checkout with `aw create --t3`, or an existing checkout with `aw switch --t3`. Create makes the worktrees; switch reuses the selected checkout without creating or moving anything. Your original conversation stays in its current checkout. Arashi starts the task but does not monitor or complete it.

## Open a checkout in the desktop app

Start T3 Code. With the defaults below, `aw create` and `aw switch` open the checkout with `t3 app <path>` without sending a task or starting an agent. Arashi looks for `t3` on PATH, then in `~/.t3/bin`.

- **Configured workspace** — Merge the settings into the existing `.arashi/config.json`. Keep its required `version`, `reposDir`, and `repos` fields. The example is only a fragment of a workspace file.
- **Standalone checkout** — Merge the example into your personal `~/.arashi/config.json`. In a fresh repository, run `aw init --zero-config` once to prepare standalone worktrees. Creating a repository-local `.arashi/config.json` selects workspace mode. Personal defaults also apply in other repositories unless a workspace overrides them.

When Arashi detects VS Code, Cursor, or Kiro, create reads `defaults.editors.<editor>.create.launch` and falls back to `none` if that setting is absent. The example enables T3 for all three editors and for regular terminals.

```json
{
  "version": "1.0.0",
  "defaults": {
    "create": { "launch": "t3" },
    "switch": { "mode": "t3" },
    "editors": {
      "vscode": { "create": { "launch": "t3" } },
      "cursor": { "create": { "launch": "t3" } },
      "kiro": { "create": { "launch": "t3" } }
    }
  }
}
```

Use `aw create <branch> --no-launch` or `aw switch <branch> --cd` to skip the app once. Use `--t3 "task"` for an explicit agent handoff.

## Set up T3 Code

Run Arashi on the host containing your repositories and a running local T3 environment. Both commands support standalone repositories. You need matching supported T3 CLI and server versions. See [Compatibility](#compatibility) for adapter requirements.

Install a compatible release from the [official T3 releases](https://github.com/pingdotgg/t3code/releases) and check the CLI (or run `~/.t3/bin/t3 --version` / `aw doctor --t3` when using a bundled install outside `PATH`):

```bash
t3 --version
```

The official CLI is required for authentication, including when the desktop app manages the server. Arashi creates a five-minute session for the handoff and revokes it when finished.

Set up and authenticate your provider on the same host using T3's [provider setup](https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md).

Arashi uses `~/.t3`, or `T3CODE_HOME` when set. For another profile, pass `--t3-base-dir /absolute/path/to/t3-data`. When `--t3-cli` and `defaults.t3.cli` are unset, Arashi checks `t3` on `PATH` and then falls back to the bundled executable in `<baseDir>/bin/t3` (when a custom base directory is selected) or `~/.t3/bin/t3` (`t3.exe` on Windows). For a CLI in any other location, pass `--t3-cli /absolute/path/to/t3`. The selected profile must belong to a running local environment on the repository host. Remote environments and custom development layouts without T3's runtime file are unsupported. If preflight fails, check the selected profile, CLI/server versions, authentication, and whether the intended environment is running.

## Check readiness

Before starting a task, preview prerequisites for an existing checkout:

```bash
aw doctor --t3 --path /path/to/checkout
```

For live catalog and exact-project checks, add `--t3-authenticated` only when you consent to the selected profile's administrative authority. Doctor creates no task; it issues and cleans up only its own temporary read session. A passing preview is not authenticated readiness, and a missing T3 project leaves selection provisional. See [doctor readiness](/commands/doctor/#t3-readiness) for options, selection, output, and cleanup failures.

## Use an existing checkout

Select an existing parent, child, or standalone checkout and start a task there:

```bash
aw switch --path /path/to/worktree --t3 --prompt-file task.md

# Start a deliberate later session after the previous handoff is resolved
aw switch --path /path/to/worktree --t3 "Review the changes" --t3-intent review-1
```

Switch creates no worktrees and moves no changes. Omitted `--t3-intent` means `default`; reuse of the same intent is a retry, not a new session. On retry, Arashi checks that the accepted thread still belongs to the selected project and checkout. If the thread is unavailable, it reports the problem and preserves the original acceptance without resubmitting. Choose another literal ID only for a deliberate new session, never to bypass an uncertain handoff. Retries retain the saved environment, model/options, and permission even when defaults change.

Use `--repos` for child-only selection or `--all` for both scopes in configured workspaces. Only the selected checkout receives the task. Switch bypasses configured launch modes and does not change the parent shell directory. See the [switch command](/commands/switch/#hand-off-to-t3-code) for options, exact selection, portable intent IDs, JSON output, and recovery. Switch has no `--dry-run`.

## Start a task

For standalone create, use an ordinary non-bare repository with an existing worktrees directory (normally `.worktrees`) or a linked worktree. Ignore the destination in Git when it is inside the repository. Run from the main or linked checkout. Paths resolve from the main checkout using personal worktree and `defaults.t3` settings. No initialization or saved preference change is needed. Bare roots and bare-backed layouts are unsupported in standalone mode. In configured mode, include the coordinating parent.

Supply exactly one prompt, either inline or through a nonempty UTF-8 file:

```bash
aw create feature-auth-refresh --t3 "Implement the accepted design"

# For a longer task
aw create feature-auth-refresh --t3 --prompt-file task.md
```

Make the task self-contained: include the objective, accepted decisions, relevant issue or file links, and completion expectations such as tests and documentation. Arashi does not infer conversation history.

Include the coordinating parent repository when using repository filters. T3 uses the exact created parent or standalone checkout without creating another worktree. Standalone T3 create rejects `--move-changes`. In configured mode with `--move-changes`, all attempted moves must succeed before the task starts.

Use `--dry-run` to preview creation. It checks the CLI version and read-only runtime metadata without creating a session, worktrees, or a task. Authentication and live model validation happen during the actual handoff.

### Permissions

The default permission is `full-access`. Choose `approval-required` or `auto-accept-edits` when needed:

```bash
aw create feature-auth-refresh --t3 --prompt-file task.md \
  --permission approval-required
```

T3 handoff suppresses configured create launch/switch defaults. Do not combine it with `--launch`, `--switch`, `--tab`, `--tmux`, `--sesh`, `--herdr`, or `--rex`. See the [create command](/commands/create/#hand-off-to-t3-code) for the full flag contract.

## Choose a model

Provider, model, and effort flags are optional. Without Arashi overrides or saved preferences, the handoff uses T3's project/server selection and available catalog defaults. If multiple eligible instances match, the diagnostic reports ambiguity (`T3_PROVIDER_AMBIGUOUS`) and asks you to choose explicitly; if a selected or default provider is missing, disabled, errored, unavailable, or unauthenticated, it reports `T3_PROVIDER_UNAVAILABLE`.

To override the selection for one task:

```bash
aw create feature-auth-refresh --t3 --prompt-file task.md \
  --t3-provider codex --t3-model gpt-6.1-sol --t3-effort medium
```

These are example values; the provider, model, and effort must be available in T3. `--t3-provider` accepts a configured instance ID, or a driver name identifying exactly one available instance. Model aliases are supported. Pinning the same provider and model preserves T3's saved options; explicit effort overrides its saved value. Changing provider or model uses catalog defaults for omitted options.

### Save preferences

Add `defaults.t3` to your personal `~/.arashi/config.json`. A user configuration file requires `version` metadata:

```json
{
  "version": "1.0.0",
  "defaults": {
    "t3": {
      "provider": "codex",
      "model": "gpt-6.1-sol",
      "effort": "medium"
    }
  }
}
```

Use the same section in workspace `.arashi/config.json` for shared preferences. Optional `baseDir` (absolute path) and `cli` fields select the profile and executable. Keep credentials out of these files.

See [T3 Code preferences in the configuration reference](/reference/configuration/#t3-code-preferences) for all fields, validation, precedence, and effective-value diagnostics. Changing preferences affects future handoffs, not existing threads.

## Find the new thread

Arashi reports the workspace path, effective permission and model selection, environment, project, and thread identifiers. Select the reported project/thread manually in a T3 desktop, web, or mobile client connected to that same host environment. No browser or desktop window opens automatically. The original conversation remains attached to its original checkout; changing a terminal directory does not move it. The command runs on the repository host, including when you initiate it from a connected phone.

## Recover a failed handoff

For switch recovery, follow the [saved intent guidance](/commands/switch/#prerequisites-output-and-recovery). The following recovery procedure applies to create.

Arashi reports workspace creation and task dispatch separately. If creation succeeds but handoff fails, it preserves the worktrees and exits nonzero.

When Arashi marks a failure safe to retry, reuse the exact workspace with the same task, permission, and selection. Repeat your original overrides. For example, if the original command used these values:

```bash
aw create feature-auth-refresh --conflict REUSE_EXISTING \
  --t3 --prompt-file task.md --permission approval-required \
  --t3-provider codex --t3-model gpt-6.1-sol --t3-effort medium
```

### Inspect a handoff

Run these commands on the host with the exact checkout root. The first reads local state. The second also authorizes a temporary administrative session to compare the saved environment, project root, thread and user message with T3.

```bash
aw doctor --t3-handoffs --path /path/to/checkout
aw doctor --t3-handoffs --path /path/to/checkout --t3-reconcile --json
```

For a nondefault profile, repeat `--t3-base-dir` and `--t3-cli` explicitly during reconciliation. Inspection leaves receipts and locks unchanged. A successful read can report unresolved evidence.

Before downgrading Arashi, complete recovery for every unfinished standalone create handoff. If any handoff remains unresolved, keep a CLI that supports standalone T3 create available until recovery is complete. Reconciliation only reads evidence and leaves the receipt unchanged. Older versions can block switch on an unfinished receipt while rejecting the original create command. Preserve the receipt. Reconciliation exits with an error if Arashi cannot verify removal of its temporary session.

- **Locked** — preserve the lock during inspection. `aw doctor --t3-handoffs` reports whether the lock is `owner-live`, `owner-dead`, `foreign-host`, `legacy-empty`, `unreadable`, or `owner-unverified` without removing anything or relying on age alone. For a verified `owner-dead` lock, preview with [`aw t3 reset --path /path/to/checkout --lock --dry-run`](/commands/t3/) and then rerun without `--dry-run` (adding `--yes` when non-interactive). For elevated states (`foreign-host`, `legacy-empty`, `unreadable`, or `owner-unverified`), first confirm no process owns the checkout and follow the elevated [reset options](/commands/t3/#options) (`--acknowledge no-live-owner`, plus `--yes` and `--expected-digest` for non-interactive or `--json` use). Active kernel locks and live same-host owners (`owner-live`) are always refused.
- **Preparing** — a retry of the original intent may dispatch. Keep the same task, permission and selection. A confirmed project alone does not prove task acceptance.
- **Submitting or legacy** — keep all evidence. Missing messages, inaccessible projects and stale history cannot establish that sending is safe.
- **Accepted or message confirmed** — do not resubmit. Return to the saved thread even if opening a client failed.

Standalone create leaves the checkout in place after a dispatch failure. Inspect it before any further action. For the original intent use `--conflict REUSE_EXISTING` with the same create arguments. Arashi requires the original checkout identity, create receipt and branch, skips creation hooks and checks the saved submission phase. Never bypass a blocking receipt with switch. If preflight failed before creation, fix the prerequisite and repeat create.

### Open a thread

Accepted handoffs include a hosted T3 link scoped to the environment and thread. Check the accompanying project ID. Add `--t3-open` to create or switch to ask the host browser to open the link. This sends the identifiers to T3's hosted app. The JSON field `navigation.reveal` reports `skipped`, `requested`, `failed` or `unavailable`. A request does not confirm selection. The native launch itself remains headless. On mobile, open the link in a client connected to the same environment or select the saved identifiers manually. Opening a link never sends another turn. Arashi cannot submit to an existing thread.

### Retry safely

Arashi records handoff progress to prevent duplicate tasks. A retry reuses recorded project/thread identifiers and the saved model selection. Conflicting flags or Arashi preferences require reconciliation; changes to T3 defaults do not replace the saved selection. If a checkout check or launch ticket request fails before submission, correct the problem and retry the same intent. If the project creation reply was lost, a retry may start the task once T3 confirms the saved project ID at the exact checkout. If acceptance is uncertain, a retry can confirm the recorded message but never submits that task again. A successful receipt blocks another handoff.

Follow the reported recovery instructions and inspect the reported thread before removing any receipt or lock. Confirm an interrupted process has stopped and the original task was never accepted before using [`aw t3 reset`](/commands/t3/) to preview (`--dry-run`) and clear only the exact reported lock or targeted receipt. Before resetting a receipt in environments where older Arashi binaries (`v1.46.0` or earlier, before two-layer locking) may still run, ensure no older Arashi handoff processes are active against the same repository. Never clear recovery files for other workspaces or repeat a successfully dispatched task.

For automation, `--json` returns handoff stages at `data.t3Handoff`, or `error.details.t3Handoff` after a handoff failure. Recovery details appear at `error.details.t3HandoffRecovery` when applicable.

## Compatibility

The adapter accepts stable T3 releases from 0.1.15 onward when the CLI and server versions match and the environment provides orchestration protocol 2 with the required authentication and model catalog. Compatibility is checked during each handoff. Nightly/prerelease builds and incompatible protocols are rejected.

Upgrade both components together, then run `t3 --version` and `aw doctor --t3`. `aw create --t3` uses the newly created parent or standalone checkout as the T3 project root. [`aw switch --t3`](/commands/switch/#hand-off-to-t3-code) uses the exact checkout you select, including a child or standalone checkout. Both commands launch at that root even when the T3 project defaults to a new worktree.

A single launch request includes the first message and permission. If the response is lost, retry the same intent to check the saved thread and user message IDs. Older receipts still prevent duplicate tasks and require manual reconciliation.

Avoid the T3 scratch root. T3 allocates a separate folder there, so Arashi blocks the handoff. Arashi also rejects permissions above a managed policy limit and provider mode options that could bypass requested approvals. Choose another checkout or a compatible provider instead of increasing permissions.

On macOS, matching 0.1.15 components passed preview and create dry-run; on a disposable server, Codex completed one live task each through `create` and `switch` with `approval-required`, and repeating the accepted switch intent returned the original thread with one run. On macOS arm64 with T3 0.1.18, Arashi also passed live bundled CLI auto-discovery (`~/.t3/bin/t3`), distinct provider diagnostics (`T3_PROVIDER_AMBIGUOUS` and `T3_PROVIDER_UNAVAILABLE`), global and checkout-scoped authenticated readiness (reading `/api/projects`, unaffected by `%`-encoded delegated-task threads), live standalone `create --t3` and `switch --t3` on a non-Codex provider (`antigravity` / `gemini-4-neon`, `approval-required`) with hosted link emission and accepted switch replay without a duplicate run, `aw doctor --t3-handoffs --t3-reconcile`, and targeted `aw t3 reset` receipt and lock recovery with verified session cleanup. Lost replies, interrupted submissions, and browser opener failures were tested with fixtures.

## Validation matrix

| Scenario | Evidence |
| --- | --- |
| macOS, Codex, approval required | Prior live coordinated `create` and `switch` on T3 0.1.15, including accepted switch replay with one run. |
| macOS arm64, T3 0.1.16 | Live preview and standalone dry-run passed. Authenticated reconciliation left a synthetic missing-project receipt unchanged and unverified. Readiness reported an ambiguous provider. Temporary session count returned to zero. No provider task ran. |
| macOS arm64, T3 0.1.18 (`antigravity` / `gemini-4-neon`, `approval-required`) | Live bundled `~/.t3/bin/t3` auto-discovery, distinct `T3_PROVIDER_AMBIGUOUS` and `T3_PROVIDER_UNAVAILABLE` diagnostics, global (`global_verified`) and checkout-scoped (`checkout_verified` on a uniquely registered checkout, `unknown` with `selection.provisional: true` on an unregistered standalone checkout, unaffected by delegated-task threads via `/api/projects`) authenticated readiness, live standalone `create --t3` and `switch --t3` with hosted link emission (`navigation.reveal: "skipped"`) and accepted switch replay without duplicate runs, `aw doctor --t3-handoffs --t3-reconcile`, and targeted `aw t3 reset` receipt and lock clearing (`duplicate-risk`, `unreadable`, `foreign-host`). Verified session cleanup returned active session counts to baseline. |
| Standalone create, inspection, and recovery | Real temporary Git checkouts with simulated T3 transport, plus live macOS arm64 standalone `create`, `switch`, reconciliation, and `aw t3 reset` on T3 0.1.18. |
| Lost reply, lock preservation and missing message | Protocol 2 fixtures only. |
| Hosted target and browser failure | Hosted link emission verified live on macOS arm64 T3 0.1.18 (`navigation.reveal: "skipped"`); browser opener invocation and failure tested with simulated fixtures only. |
| Linux x86_64, T3 0.1.16 | Local inspection and standalone dry-run passed. No branch, worktree or receipt was created. Authenticated readiness verified cleanup and reported `T3_PROVIDER_AMBIGUOUS` even with `--t3-provider codex`. Session counts stayed at zero before and after. No provider task ran; live Linux provider dispatch remains pending. |
| Windows CI (automated T3 suites) | Cross-platform dedicated T3 unit and recovery suites run on Windows CI (excluding POSIX-only shebang/`mkfifo`/`node-pty`/`SIGKILL` suites). Live Windows end-to-end validation with a running T3 server remains pending. |
| Windows live, connected mobile, and other providers | Live validation pending. |
| Existing-thread turns | Unsupported (tracked in [arashi-arashi#418](https://github.com/corwinm/arashi-arashi/issues/418)). |

## Related

- [create command](/commands/create/#hand-off-to-t3-code)
- [switch command](/commands/switch/#hand-off-to-t3-code)
- [Agents and specifications](/workflows/agents-and-specs/)
- [Integrations](/workflows/environment-integrations/)
