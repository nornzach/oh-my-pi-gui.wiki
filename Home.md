# omp GUI Wiki

Welcome to the **omp GUI** wiki — the desktop control center for the [omp](https://github.com/can1357/oh-my-pi) coding agent.

## What is omp GUI?

omp GUI is a desktop app for macOS, Windows, and Linux that wraps the omp coding agent in a fast Electron shell. It bundles the agent as a built-in binary — **no need to separately install omp, Bun, or Node** — and provides a full visual interface for running parallel agent sessions, inspecting tool calls, and managing models, providers, and usage.

![omp GUI with a finished conversation and the Agents card](https://raw.githubusercontent.com/nornzach/oh-my-pi-gui/main/docs/screenshots/en/01-conversation.png)

[v1.0.5](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v1.0.5) bundles OMP Core 19.2.1. Dynamic view folds reasoning and tool steps when the answer starts. Tasks and subagents appear on the right and remain available when you reopen a session.

## Quick Links

- [Getting Started](Getting-Started) — Install, sign in, run your first session
- [Features](Features) — Full feature catalog with screenshots
- [Architecture](Architecture) — How the app works under the hood
- [Keyboard Shortcuts](Keyboard-Shortcuts) — Complete reference
- [Development](Development) — Build from source, dev commands, testing
- [Troubleshooting](Troubleshooting) — Common issues and fixes

## Key Features at a Glance

- **Scheduled tasks** — recurring work that runs in the background, read-only or in its own git worktree, with a report per run, an optional shell check, a review queue and an insights page
- **Parallel sessions** — unlimited tabs, each with its own sidecar and optional git worktree; background tabs signal completion and failures
- **Two-session split view** — drag or right-click a tab to run two isolated sessions side by side or stacked; pairs stay together in the tab bar and survive a restart
- **Tab bar control** — drag to reorder, choose compact, standard or wide tabs, wrap onto up to three rows, and find any tab in the all-tabs list
- **Persistent workspace** — open tabs, the active session, and recent-first sidebar order survive restarts and app upgrades
- **Bulk session actions** — select sessions in the sidebar (`⌘`-click, `⇧`-click, `⌘A`) and archive, unarchive or delete them together
- **Agent/chat separation** — tool-free chats live in a global sidebar section; project workspaces contain agent tasks only
- **Command palette** — every `/` command as a searchable menu (`⌘K`)
- **Find in the conversation** — `⌘F` searches the transcript with a match count; `Enter` / `⇧Enter` step through matches
- **Visual tool calls** — bash, edit, read, grep, find, task, wait, and coordination protocols rendered live with real diffs and bounded structured details
- **Semantic find** — the `find` tool's ranked hits, verified passages and coverage render natively
- **Model delegation** — tag a model with `^provider/model`; delegations show as chips on your messages
- **Model roles** — assign chat and specialist roles (image, web, speech, dictation, judge) with backend-filtered candidates
- **Task activity** — view tasks and subagents on the right edge of a conversation or in the open drawer.
- **Model & provider management** — OAuth login, **Fetch models** for custom endpoints with rows you can edit before saving, model comparison, usage dashboard, provider quotas in the tray menu and sidebar
- **Themes** — built-in themes, custom theme files, and a **theme editor** that builds a theme from a few colors with a live preview
- **Subagents** — a live page for each subagent in its own tab, agents under their session in the sidebar, and an Agents tab in the drawer
- **`/btw` side questions** — ask outside the main conversation; answers stream, follow-ups stay in the same side topic, every topic is listed in the drawer's Side questions tab, and a finished answer can be branched into the session
- **Overview tab** — the right drawer opens on context use by category, folder, branch and model, uncommitted files, running work and MCP server state
- **Context strategy row** — the composer shows the running model, its window, and the compaction method that will actually run; click to switch strategy
- **Bundled agent** — zero external dependencies, ships its own omp binary

## Install

Choose the package for your platform from [GitHub Releases](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v1.0.5):

| Platform | Download |
|---|---|
| macOS Apple Silicon | `omp-1.0.5-arm64.dmg` |
| macOS Intel | `omp-1.0.5.dmg` |
| Windows x64 installer | `omp-1.0.5-setup.exe` |
| Windows x64 portable | `omp-1.0.5-portable.exe` |
| Linux x64 AppImage | `omp-1.0.5.AppImage` |
| Linux x64 Debian/Ubuntu | `omp_1.0.5_amd64.deb` |
| Fedora x64 | RPM from the release assets |

On macOS, open the DMG and drag **omp** to **Applications**. The app and bundled sidecar are ad-hoc signed but not notarized, so the first launch may require **right-click → Open**. Windows packages are currently unsigned; SmartScreen may require **More info → Run anyway** after confirming the source. On Linux, make the AppImage executable (`chmod +x`) or install the `.deb`.

See [Getting Started](Getting-Started) for the full walkthrough.
