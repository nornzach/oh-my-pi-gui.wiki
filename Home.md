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

## What's New in v0.8.3

- **Code** keeps project-bound agents grouped by workspace; **Work** starts full agents in a GUI-managed default workspace without a folder picker, while tool-free Chats remain available separately.
- The active session header shows live tokens, cost, cache-hit rate, and actual execution time; context usage shows used and remaining capacity.
- Local Markdown, SQL, and text links open directly in the resizable Files drawer.
- Custom provider model discovery is opt-in, so saving one manual model no longer imports hundreds of upstream models unexpectedly.
- Execution disclosures preserve the user's open/closed choice, wide rows click reliably, and the bundled sidecar is upgraded to omp 17.3.8.

## Install

Download [**v0.8.3**](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v0.8.3):

- **Apple Silicon:** [`omp-0.8.3-arm64.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.8.3/omp-0.8.3-arm64.dmg)
- **Intel:** [`omp-0.8.3.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.8.3/omp-0.8.3.dmg)

Open the `.dmg`, drag **omp** to **Applications**, then **right-click → Open** (the build is unsigned).

See [Getting Started](Getting-Started) for the full walkthrough.
