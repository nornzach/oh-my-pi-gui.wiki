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
- **Persistent workspace** — open tabs, the active session, and recent-first sidebar order survive restarts and app upgrades
- **Agent/chat separation** — tool-free chats live in a global sidebar section; project workspaces contain agent tasks only
- **Command palette** — every `/` command as a searchable menu (`⌘K`)
- **Visual tool calls** — bash, edit, read, grep, task rendered live with real diffs
- **Conversation dock** — large Todo and Agents collections stay compact, avoid nested scrollbars, and expand into a focused full-list view
- **Model & provider management** — OAuth login, live OpenAI/Anthropic-compatible model discovery, model comparison, usage dashboard
- **Bundled agent** — zero external dependencies, ships its own omp binary

## What's New in v0.8.1

- Provider login/logout and custom provider/model changes refresh every model selector automatically.
- Custom OpenAI and Anthropic Messages providers can discover upstream models from `/v1/models`.
- Tabs and the active session persist across restarts and upgrades; workspaces and sessions sort by recent use.
- Tool history is quieter, completed work collapses automatically, and duplicate loading animations are removed.
- The bundled omp 17.3.5 sidecar adds native PDF page rendering, improved retries, current model metadata, and stale Agent Hub activity detection.

## Install

Download [**v0.8.1**](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v0.8.1):

- **Apple Silicon:** [`omp-0.8.1-arm64.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.8.1/omp-0.8.1-arm64.dmg)
- **Intel:** [`omp-0.8.1.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.8.1/omp-0.8.1.dmg)

Open the `.dmg`, drag **omp** to **Applications**, then **right-click → Open** (the build is unsigned).

See [Getting Started](Getting-Started) for the full walkthrough.
