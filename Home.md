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
- **Visual tool calls** — bash, edit, read, grep, find, task rendered live with real diffs
- **Semantic find** — the `find` tool's ranked hits, verified passages and coverage render natively
- **Model delegation** — tag a model with `^provider/model`; delegations show as chips on your messages
- **Model roles** — assign chat and specialist roles (image, web, speech, dictation, judge) with backend-filtered candidates
- **Conversation dock** — large Todo and Agents collections stay compact, avoid nested scrollbars, and expand into a focused full-list view
- **Model & provider management** — OAuth login, live OpenAI/Anthropic-compatible model discovery, model comparison, usage dashboard
- **Bundled agent** — zero external dependencies, ships its own omp binary

## What's New in v0.9.7

- **omp 18.2.7 sidecar** — semantic `find` search, `^model` delegation, configurable specialist model roles, batch evaluation/judgment, and `omp stream` livestreaming in the bundled Core.
- **Rebuilt Model Roles window** — backend-filtered eligible models grouped by kind, split into chat and specialized sections, hidden roles omitted.
- **Delegation chips** — models tagged with `^` render as chips on your message in the transcript.
- **Full Chinese coverage** for Core settings and options newly added upstream.
- **Stats dashboard recovery** — no more dead-end "stats unavailable" error while the bundled stats server finishes its first-time re-index; it now stays loading and recovers on its own.

## Install

Download [**v0.9.7**](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v0.9.7):

- **Apple Silicon:** [`omp-0.9.7-arm64.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.9.7/omp-0.9.7-arm64.dmg)
- **Intel:** [`omp-0.9.7.dmg`](https://github.com/nornzach/oh-my-pi-gui/releases/download/v0.9.7/omp-0.9.7.dmg)

Open the `.dmg`, drag **omp** to **Applications**, then **right-click → Open** (the build is ad-hoc signed but not notarized).

See [Getting Started](Getting-Started) for the full walkthrough.
