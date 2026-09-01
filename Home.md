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

## What's New in v0.9.3

- **Exactly-once work conversations** — live turns hand off to persisted transcript entries by ID, eliminating duplicate or disappearing prompts and replies.
- **Immediate prompt feedback** — messages appear locally before a slow RPC settles, then reconcile without a second bubble.
- **Clearer navigation** — workspace folders, chat icons, nested task alignment, and stronger active states make large sidebars easier to scan.
- **Reliable dialogs and themes** — Escape works after IME composition, and session accent overlays survive global theme changes.
- **Sharpshooter controls** — configure project decision memory model, consolidation interval, and context injection limit from Settings.
- **omp 18.0.11 sidecar** — the bundled agent includes current provider compatibility, model discovery, Anthropic context management, and z.ai OAuth fixes.

## Install

Download [**v0.9.3**](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v0.9.3):

- **Apple Silicon:** [`omp-0.9.3-arm64.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.9.3/omp-0.9.3-arm64.dmg)
- **Intel:** [`omp-0.9.3.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.9.3/omp-0.9.3.dmg)

Open the `.dmg`, drag **omp** to **Applications**, then **right-click → Open** (the build is ad-hoc signed but not notarized).

See [Getting Started](Getting-Started) for the full walkthrough.
