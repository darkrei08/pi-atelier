# Draft PR: workflows sidebar tab

Status: opened as PR [#1](https://github.com/darkrei08/pi-atelier/pull/1). Pushed to `origin/feat/unified-ui-port`; no tag or release version change.

## Problem

The right-side `workflows` tab is part of branch `feat/unified-ui-port` but is not present in installed `pi-atelier` 0.22.0. A separate below-editor `piewf-widget` remains the live PiWorkflow status surface and must not be removed.

## Solution

No source change is required in this checkout. The existing implementation already:

- includes `workflows` in `BUILTIN_SIDEBAR_PANEL_IDS` (`src/sidebar-panels.ts:42-53`) and in the default visible layout (`:55-58`);
- renders `WORKFLOWS` rows from session-scoped runs (`src/sidebar.ts:779-785`, `:404-416`);
- subscribes to `WORKFLOW_EVENT_CHANNELS`, applies events through `applyWorkflowEvent`, and requests repaint (`extensions/index.ts:718-725`);
- supplies session runs to the sidebar snapshot (`extensions/index.ts:236`);
- creates and disposes the sidebar panel registry and workflow subscriptions per session (`extensions/index.ts:753-758`, `:282-302`).

The public contribution protocol (`SIDEBAR_PANEL_EVENT_CHANNEL`, `SIDEBAR_PANEL_PROTOCOL_VERSION`, `registerSidebarPanel`) is exported at `src/sidebar-panels.ts:11-13`, `:501` and `extensions/index.ts:45-78`.

## Local verification

Existing non-TUI coverage: `tests/workflow-runs.test.ts` covers workflow event application; `tests/extension-session.test.ts:25-46` covers session-scoped workflow rows and handler cleanup. TUI unit/e2e tests are intentionally not added because `AGENTS.md:29` and `CONTRIBUTING.md:29` forbid them.

Ephemeral Pi verification used locally (non-interactive load check):

```sh
pi -p --no-session --no-extensions -e ./extensions/index.ts --model opencode-go/hy4-flash-free --no-context-files "Reply with exactly: ATELIER_EPHEMERAL_OK, and name the command registered by this extension for showing the sidebar."
```

Observed exit 0 and `ATELIER_EPHEMERAL_OK — /atelier sidebar on`. This proves the checkout extension loads in an ephemeral Pi session; it does not prove TUI rendering.

Manual TUI session for a maintainer with a real terminal:

```sh
./node_modules/.bin/pi --no-session --no-extensions -e ./extensions/index.ts
```

Manual TODO for a maintainer with a real terminal:

1. Open the ephemeral session above.
2. Start a PiWorkflow run in that session.
3. Confirm the right-side `WORKFLOWS` panel shows the run name, phase and agent count.
4. Confirm the below-editor `piewf-widget` is still visible while the run is active.
5. Confirm the panel disappears or empties when the run reaches a terminal state.
6. Record terminal dimensions, OS, Pi version and a screenshot/recording in the PR.

## Scope limits

- No real Herdr session was started.
- PR #1 was opened at https://github.com/darkrei08/pi-atelier/pull/1; no tag, npm publish, or release was created.
- `wayfinder` is defined in `.agents/skills/wayfinder/SKILL.md`; `leader master orchestrator` and `finish herdr` are not defined in this repo.
