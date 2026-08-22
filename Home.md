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

## What's New in v0.9.1

- **Branch to a new tab** — copy the conversation through any user or assistant turn into an independent session opened in the current window, without changing the source session.
- **Plan save-only review** — approve and save reviewed Markdown under a suggested topic filename without starting execution; cancelled or failed fresh-session transitions report honestly.
- **Model benchmark** — run the bundled omp TTFT, prefill, and decode benchmark from a native results table.
- **Native writing assistance** — the composer and expanded editor now use platform spelling, autocorrect, sentence capitalization, and replacement suggestions.
- **Shared session pins** — GUI pin changes stay synchronized with the bundled agent without clobbering concurrent updates from another window or the CLI.
- **omp 18.0.0 sidecar** — the bundled agent includes the current upstream runtime plus plan-save, thinking-only context shake, entry-id branching, and race-safe session pins.

## Install

Download [**v0.9.1**](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v0.9.1):

- **Apple Silicon:** [`omp-0.9.1-arm64.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.9.1/omp-0.9.1-arm64.dmg)
- **Intel:** [`omp-0.9.1.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.9.1/omp-0.9.1.dmg)

Open the `.dmg`, drag **omp** to **Applications**, then **right-click → Open** (the build is unsigned).

See [Getting Started](Getting-Started) for the full walkthrough.
