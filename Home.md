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

## What's New in v0.9.0

- **Plugin marketplace** — browse community plugins with author/license/category/tags metadata and clickable repository/homepage links; installs ask for confirmation before granting local execution rights, and executable plugin changes restart their originating tab (when idle, or right after the running turn) before state refreshes.
- **Declarative plugin themes** — plugins can ship a `gui.theme` token map; validated against the transcript palette and layered over the active theme, with the agent theme winning conflicts.
- **Activation-safe agent upgrades** — the bundled sidecar (omp 17.4.0 + marketplace RPC features) reports restart-required verdicts computed from the installed-plugin runtime snapshot, so enable/disable/features changes never leave the GUI showing stale state.
- **No more white flash on launch** — a pre-paint script applies the saved color scheme before first render; dark-theme users boot straight into dark.
- **`/compact` reliability** — manual compaction now runs on the long-running channel instead of falsely failing after the prompt RPC's 8-second timeout.
- **IME-safe Escape** — pressing Escape mid-CJK-composition dismisses the IME instead of aborting the running turn.

## Install

Download [**v0.9.0**](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v0.9.0):

- **Apple Silicon:** [`omp-0.9.0-arm64.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.9.0/omp-0.9.0-arm64.dmg)
- **Intel:** [`omp-0.9.0.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.9.0/omp-0.9.0.dmg)

Open the `.dmg`, drag **omp** to **Applications**, then **right-click → Open** (the build is unsigned).

See [Getting Started](Getting-Started) for the full walkthrough.
