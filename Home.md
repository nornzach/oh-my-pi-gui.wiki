# omp GUI Wiki

Welcome to the **omp GUI** wiki — the desktop control center for the [omp](https://github.com/can1357/oh-my-pi) coding agent.

## What is omp GUI?

omp GUI is a native macOS desktop app that wraps the omp coding agent in a fast Electron shell. It bundles the agent as a built-in binary — **no need to separately install omp, Bun, or Node** — and provides a full visual interface for running parallel agent sessions, inspecting tool calls, and managing models, providers, and usage.

The TUI and GUI coexist and share the same `~/.omp` config and sessions.

## Quick Links

- [Getting Started](Getting-Started) — Install, sign in, run your first session
- [Features](Features) — Full feature catalog with screenshots
- [Architecture](Architecture) — How the app works under the hood
- [Keyboard Shortcuts](Keyboard-Shortcuts) — Complete reference
- [Development](Development) — Build from source, dev commands, testing
- [Troubleshooting](Troubleshooting) — Common issues and fixes

## Key Features at a Glance

- **Parallel sessions** — up to 10 tabs, each with its own sidecar and optional git worktree
- **Two-session split view** — drag or right-click a tab to run two isolated sessions side by side or stacked
- **Persistent workspace** — open tabs, the active session, and recent-first sidebar order survive restarts and app upgrades
- **Agent/chat separation** — tool-free chats live in a global sidebar section; project workspaces contain agent tasks only
- **Command palette** — every `/` command as a searchable menu (`⌘K`)
- **Visual tool calls** — bash, edit, read, grep, task rendered live with real diffs
- **Conversation dock** — large Todo and Agents collections stay compact, avoid nested scrollbars, and expand into a focused full-list view
- **Model & provider management** — OAuth login, live OpenAI/Anthropic-compatible model discovery, model comparison, usage dashboard
- **Bundled agent** — zero external dependencies, ships its own omp binary

## What's New in v0.9.2

- **Two-session split view** — run two isolated sessions side by side or stacked with drag-and-drop, tab context-menu actions, a resizable divider, and restored layout.
- **Stable completed turns** — final transcript hydration no longer duplicates the conversation that just finished streaming.
- **Cleaner recovery** — a new user turn clears stale interruption or network error boxes while preserving partial output.
- **Provider escape hatch** — cancelling a provider edit exits the configuration flow instead of reopening it.
- **In-place Todo progress** — status changes update one history row instead of stacking repeated progress snapshots.
- **omp 18.0.6 sidecar** — the bundled agent includes current provider, browser, task, streaming, TUI, and runtime fixes.

## Install

Download [**v0.9.2**](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v0.9.2):

- **Apple Silicon:** [`omp-0.9.2-arm64.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.9.2/omp-0.9.2-arm64.dmg)
- **Intel:** [`omp-0.9.2.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.9.2/omp-0.9.2.dmg)

Open the `.dmg`, drag **omp** to **Applications**, then **right-click → Open** (the build is ad-hoc signed but not notarized).

See [Getting Started](Getting-Started) for the full walkthrough.
