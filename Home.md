# omp GUI Wiki

Welcome to the **omp GUI** wiki — the desktop control center for the [omp](https://github.com/can1357/oh-my-pi) coding agent.

## What is omp GUI?

omp GUI is a desktop app for macOS and Windows that wraps the omp coding agent in a fast Electron shell. It bundles the agent as a built-in binary — **no need to separately install omp, Bun, or Node** — and provides a full visual interface for running parallel agent sessions, inspecting tool calls, and managing models, providers, and usage.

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
- **Visual tool calls** — bash, edit, read, grep, find, task, wait, and coordination protocols rendered live with real diffs and bounded structured details
- **Semantic find** — the `find` tool's ranked hits, verified passages and coverage render natively
- **Model delegation** — tag a model with `^provider/model`; delegations show as chips on your messages
- **Model roles** — assign chat and specialist roles (image, web, speech, dictation, judge) with backend-filtered candidates
- **Conversation dock** — large Todo and Agents collections stay compact, avoid nested scrollbars, and expand into a focused full-list view
- **Model & provider management** — OAuth login, live OpenAI/Anthropic-compatible model discovery, model comparison, usage dashboard
- **Bundled agent** — zero external dependencies, ships its own omp binary

## Install

Choose the package for your platform from [GitHub Releases](https://github.com/nornzach/oh-my-pi-gui/releases/latest). macOS releases ship Apple Silicon and Intel DMGs; Windows releases ship an x64 NSIS installer and portable executable. The release notes carry the changelog, and [Releases](https://github.com/nornzach/oh-my-pi-gui/releases) is the authoritative source for versioned downloads.

On macOS, open the `.dmg`, drag **omp** to **Applications**, then **right-click → Open** (the build is ad-hoc signed but not notarized). On Windows, run the installer or portable executable; the current package is unsigned, so SmartScreen may require **More info → Run anyway** after confirming the download source.

See [Getting Started](Getting-Started) for the full walkthrough.
