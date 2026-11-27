# Getting Started

## 1. Install

Download the v1.0.5 package for your platform from [GitHub Releases](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v1.0.5). macOS releases ship both architectures:

| Architecture | File |
|---|---|
| Apple Silicon | `omp-1.0.5-arm64.dmg` |
| Intel | `omp-1.0.5.dmg` |

Open the `.dmg` and drag **omp** into **Applications**.

> The app and bundled macOS sidecar are ad-hoc signed but not notarized. On first launch, macOS may block it: **right-click → Open**, or go to *System Settings → Privacy & Security → Open Anyway*.

Windows x64 releases provide two packages:

| Package | File |
|---|---|
| Installer | `omp-1.0.5-setup.exe` |
| Portable | `omp-1.0.5-portable.exe` |

The Windows package is currently unsigned. After confirming the download source, SmartScreen may require **More info → Run anyway** on first launch.

Linux x64 releases provide three packages:

| Package | File |
|---|---|
| AppImage | `omp-1.0.5.AppImage` |
| Debian/Ubuntu | `omp_1.0.5_amd64.deb` |
| Fedora x64 | RPM from the release assets |

Make the AppImage executable (`chmod +x omp-1.0.5.AppImage`) and run it, or install the `.deb` with `sudo apt install ./omp_1.0.5_amd64.deb`.

## 2. Sign In to a Provider

1. Open **omp** from Applications
2. In the sidebar, open **More → Providers & login**
3. Sign in via **OAuth** (browser flow) or paste an **API key**

Supported providers include OpenAI, Anthropic, Google, Grok, and 50+ others. Third-party OpenAI or Anthropic Messages providers can be added by API endpoint: click **Add provider**, fill in the URL, then **Fetch models** to pull the provider's list, pick the models you want, and edit any row before saving. Keeping the list updated automatically is a separate choice under **Advanced options**.

## 3. Start Your First Session

1. Choose **Code** for a project workspace or **Work** for the GUI-managed default workspace
2. Press `⌘N` to create a new agent; Code asks for a project directory, while Work starts immediately
3. Type a prompt and hit **Enter**
4. The agent streams its response — text, thinking blocks, and tool calls all render live

The sidebar deliberately separates session types: workspace groups contain only coding-agent tasks, while tool-free chats live in the global **Chats** section. Use `⇧⌘T` or the Chats `+` button to start a chat without attaching it to a project group.

## 4. Explore the Command Palette

Press `⌘K` to open the command palette. Every omp `/` command is available as a searchable, grouped menu:

- **Workspace** — directories, context, files
- **Providers** — login, models, API keys
- **Session** — new, switch, branch, handoff
- **Tools** — force tool, active tools, MCP servers
- **Modes** — plan, goal, vibe, loop

## 5. Go Parallel

- Press `⌘T` to spawn a new agent tab, `⇧⌘T` for a chat tab, or `⌥T` for a worktree tab
- Each tab runs independently — background tabs keep running while you work elsewhere
- Drag a tab to reorder the bar, and press `⌘1`–`⌘9` to jump to a tab
- Drag a tab into the workspace, or right-click it and choose a split direction, to keep two isolated sessions visible side by side or stacked
- Optionally bind a tab to a git worktree (`omp/gui/<name>`) so parallel tabs never step on each other's files

## Next Steps

- [Features](Features) — explore the full feature set
- [Keyboard Shortcuts](Keyboard-Shortcuts) — learn the keybindings
- [Architecture](Architecture) — understand how it works under the hood
