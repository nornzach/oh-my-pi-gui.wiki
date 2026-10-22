# omp GUI Wiki

Welcome to the **omp GUI** wiki — the desktop control center for the [omp](https://github.com/can1357/oh-my-pi) coding agent.

## What is omp GUI?

omp GUI is a desktop app for macOS, Windows, and Linux that wraps the omp coding agent in a fast Electron shell. It bundles the agent as a built-in binary — **no need to separately install omp, Bun, or Node** — and provides a full visual interface for running parallel agent sessions, inspecting tool calls, and managing models, providers, and usage.

The current release is **v0.9.24**, bundling omp **18.12.6** from monorepo commit `566a0d96` (upstream `main` plus fork changes). Highlights: ask-and-remember approvals that persist file/folder grants (`/forget-approvals` clears them), live job widgets in the Jobs window, subagent stage and completion indicators, and a collapsible provider list in the model picker (thanks @jtmano). It also fixes a class of stalls where approval and confirmation dialogs raised from background tabs never reached the screen, and lifts modal dialogs onto a dedicated z tier so they can no longer hide beneath full-screen windows. See the [release notes](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v0.9.24) — they are authoritative; the gallery may show earlier GUI surfaces.

## Quick Links

- [Getting Started](Getting-Started) — Install, sign in, run your first session
- [Features](Features) — Full feature catalog with screenshots
- [Architecture](Architecture) — How the app works under the hood
- [Keyboard Shortcuts](Keyboard-Shortcuts) — Complete reference
- [Development](Development) — Build from source, dev commands, testing
- [Troubleshooting](Troubleshooting) — Common issues and fixes

## Key Features at a Glance

- **Parallel sessions** — unlimited tabs, each with its own sidecar and optional git worktree; background tabs signal completion and failures
- **Two-session split view** — drag or right-click a tab to run two isolated sessions side by side or stacked
- **Persistent workspace** — open tabs, the active session, and recent-first sidebar order survive restarts and app upgrades
- **Agent/chat separation** — tool-free chats live in a global sidebar section; project workspaces contain agent tasks only
- **Command palette** — every `/` command as a searchable menu (`⌘K`)
- **Visual tool calls** — bash, edit, read, grep, find, task, wait, and coordination protocols rendered live with real diffs and bounded structured details
- **Semantic find** — the `find` tool's ranked hits, verified passages and coverage render natively
- **Model delegation** — tag a model with `^provider/model`; delegations show as chips on your messages
- **Model roles** — assign chat and specialist roles (image, web, speech, dictation, judge) with backend-filtered candidates
- **Conversation dock** — large Todo and Agents collections stay compact, avoid nested scrollbars, and expand into a focused full-list view
- **Model & provider management** — OAuth login, live OpenAI/Anthropic-compatible model discovery, model comparison, usage dashboard
- **`/btw` side questions** — ask outside the main conversation; answers stream, follow-ups stay in the same side topic, and a finished answer can be branched into the session
- **Context strategy row** — the composer shows the running model, its window, and the compaction method that will actually run; click to switch strategy
- **Bundled agent** — zero external dependencies, ships its own omp binary

## Install

Choose the package for your platform from [GitHub Releases](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v0.9.24):

| Platform | Download |
|---|---|
| macOS Apple Silicon | `omp-0.9.24-arm64.dmg` |
| macOS Intel | `omp-0.9.24.dmg` |
| Windows x64 installer | `omp-0.9.24-setup.exe` |
| Windows x64 portable | `omp-0.9.24-portable.exe` |
| Linux x64 AppImage | `omp-0.9.24.AppImage` |
| Linux x64 Debian/Ubuntu | `omp_0.9.24_amd64.deb` |

On macOS, open the DMG and drag **omp** to **Applications**. The app and bundled sidecar are ad-hoc signed but not notarized, so the first launch may require **right-click → Open**. Windows packages are currently unsigned; SmartScreen may require **More info → Run anyway** after confirming the source. On Linux, make the AppImage executable (`chmod +x`) or install the `.deb`.

See [Getting Started](Getting-Started) for the full walkthrough.
