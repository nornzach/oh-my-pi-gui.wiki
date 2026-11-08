# Features

## Conversation Core

- **Streaming text** — token-by-token rendering with full Markdown (GFM, syntax-highlighted code, KaTeX math, mermaid diagrams)
- **Thinking blocks** — collapsible reasoning display, toggle visibility with `⌃T`
- **Tool cards** — dedicated renderers for bash, edit, read, grep, glob, find, task, debug, browser, computer, LSP, GitHub, and more
- **Background coordination** — `wait` cards summarize background jobs and peer-agent waits; `read proc://…` exposes process/service state; `write agent://…` and `write proc://…/kill|mode` render peer messages and process controls as structured actions
- **Native PDF pages** — PDF page screenshots returned by the bundled omp reader render directly inside read-tool cards
- **Conversation navigator** — a stack of anchor buttons along the transcript (timestamp + preview) jumps between turns in long sessions; past 32 anchors it switches to a denser list, past 64 it compacts further
- **Execution groups** — reasoning/tool phases collapse to a single-line disclosure and preserve the user's explicit open/closed state across streaming and finalization
- **Steering** — while a turn runs, `Enter` sends your message into it without aborting
- **Follow-up queue** — `⌘Enter` (`Ctrl+Enter` on Windows and Linux) queues a message for when the turn ends; hold `⌘` (or `Ctrl`) with a message typed to see **Follow-up** beside Send
- **Image attachments** — paste or drag images into the composer; click an image, there or in the conversation, to see it full-window with zoom and pan
- **Native writing assistance** — editable surfaces use platform spelling, autocorrect, sentence capitalization, and replacement suggestions
- **Interrupt mode** — choose between "immediate" (abort on new input) or "wait" (queue)
- **`/btw` side questions** — ask something outside the main conversation without touching its transcript. The answer streams as it is written, follow-ups continue the same side topic, **Stop answer** cancels a running one, and **Branch into conversation** promotes a completed answer into the session. The drawer's **Side questions** tab lists every topic in the session and shows each full thread; `/btw` on its own opens it, and closing the `/btw` window leaves the answer streaming there. Topics are saved to the session's shared `/btw` history, which the TUI reads as well. With **/btw Steering Inject** on (Settings → Interaction), an answer that drafts a steering prompt offers **Send to main session**
- **Find in the conversation** — **Edit → Find** (`⌘F`) opens a find bar over the transcript with a match count; `Enter` / `⇧Enter` (or `⌘G` / `⇧⌘G`) step through matches. In the browser panel `⌘F` still searches the page
- **Links** — web addresses and file paths in replies and tool output are links: a click opens a page in the Browser panel or a file in the Files preview at the named line, `⌘`/`Ctrl`-click opens it in your browser or default app, and right-click reveals it in Finder or copies it
- **Minimized output** — Bash cards say when the agent's output minimizer shortened a command's output, with the filter that ran and the size before and after

## Session Management

- **Code / Work navigation** — Code groups project-bound agents by workspace; Work uses a GUI-managed default workspace with no folder picker; searchable tool-free Chats remain separate
- **Session tabs** — as many parallel tabs as you like, each with its own sidecar; restored tabs start only when you open them. Drag a tab to reorder the bar, choose compact, standard or wide tabs and wrap them onto up to three rows in Settings → GUI, and use the all-tabs button for a searchable list
- **Generated titles** — new sessions get a generated title in the sidebar and the tab
- **Instant open** — a session clicked in the sidebar opens right away: an idle agent is kept running in a workspace you already have open, and the tab takes it over
- **Two-session split view** — drag a tab into the workspace or use its context menu to render two isolated sessions side by side or stacked, with a resizable keyboard-accessible divider. Pairs stay together: two split tabs merge into one chip and one sidebar frame, a window can hold several pairs, and **Split with…** / **Separate pair** in a tab's menu change them
- **Persistent tab workspace** — open-tab order and the active session survive restarts and app replacement; disposable empty startup tabs are removed after real work opens
- **Settled background runs** — background tabs continue running until the agent reports `session_settled`, so late session events are not lost
- **Large-history restore** — saved transcripts are restored with byte-bounded paging rather than loading an entire large file at once
- **Recent-first navigation** — sessions and workspace groups move by last use while pinned sessions remain first
- **Branch & fork** — branch inside the current session, or copy the conversation through any user or assistant turn into an independent session opened in a new tab. In the sidebar, forks sit one level under their first session, and a session that moved to a new file stays one row with its pin and archive state
- **Session tree** — visual fork graph showing session lineage; laid out in linear time, so sessions with tens of thousands of entries open without freezing
- **Session model recovery** — reopening a session whose saved model is gone (provider removed, signed out) offers to continue on your current model; a tab restarted onto such a session falls back to the default model with a warning
- **Handoff** — transfer a session to a new window or teammate
- **Export** — export session as HTML
- **Search** — session picker accessible via sidebar and command palette (`⌘K`); opening a global search result lands on the matching message
- **Bulk selection** — turn on **Select** in the sidebar, or `⌘`-click and `⇧`-click sessions, then archive, unarchive or delete them together. `⌘A` selects every shown session and `⌫` deletes; deleting asks first, reports progress and skips running sessions. Archived sessions sit in their own collapsible section
- **Chat tabs** — click the row under a chat's composer to pick **Continuous** or **Single turn**, cap how many earlier turns go with each message, and write a system prompt that replaces the default one. The chat still shows every turn; Settings → Context → Chat sets the defaults

## Scheduled Tasks

Recurring work that runs in the background while omp is open.

![Scheduled tasks with a run history](https://raw.githubusercontent.com/nornzach/oh-my-pi-gui/main/docs/screenshots/en/14-tasks.png)

- **Created from a conversation or the sidebar** — ask the agent to do something on a schedule ("check the dashboard every weekday at 9") and it creates the task right away and reports it in the conversation, or create one from **Scheduled tasks** in the sidebar. The agent can also list, change, pause, resume or delete the workspace's tasks; only you can let a task's runs edit files
- **Depth** — **Check** takes one pass, **Goal** keeps working until the task is done, and **Research** digs deeper over several rounds (3 by default)
- **Schedules** — once, every hour, day, weekday or week, a fixed interval, or a cron expression, with the next run times previewed as you edit; each task can be paused, run now, edited or archived
- **Access** — read-only runs only look; workspace runs edit in their own git worktree, can run a shell check (for example `bun test`), and wait in a **Review** queue when they changed files
- **Reports** — every run ends with a short report (done, nothing new, or failed with the reason); notifications and a dock badge flag what needs you, per the task's notify setting, and a bell at the top right of the window lists finished runs with a count of the ones you have not opened
- **Insights** — runs per day, success rate, checks passed, cost by task, median duration and recent failures over 7, 30 or 90 days
- **No catch-up storms** — slots the computer slept through are recorded as missed, never replayed

## Subagents

- **Subagent pages** — click a subagent anywhere to open its page in a tab beside its session: its conversation, live while it works, with Stop, Revive, Open beside and Keep open. A page only reads; it never acts on the session
- **Agents in the sidebar** — each open session lists this turn's agents under its row, labeled by their task: five at most, then a count of the hidden working and failed ones. A finished subagent's row folds, and resting on a row shows its status, current step and last steps
- **Agents tab** — in the right drawer: this turn's agents or all of them, as a list or a graph, with pause, stop and expand

## Parallel Sessions & Worktrees

- At most two sessions can be visible together; both keep their own transcript, composer, streaming state, and RPC channel
- Split layouts support left/right and top/bottom placement and are restored with the tab workspace
- Each tab can optionally run in its own git worktree
- Worktrees are created at `~/.omp/wt/gui-<name>-<hash7>` on branch `omp/gui/<name>`
- Background tabs keep executing autonomously with status indicators
- Ownership guards prevent two sidecars from attaching to the same session file
- Closing a tab prompts to clean up the worktree

## Model & Provider Management

![Add provider form with models fetched from an endpoint](https://raw.githubusercontent.com/nornzach/oh-my-pi-gui/main/docs/screenshots/en/17-fetch-models.png)

- **Model picker** — grouped by provider, shows auth status and context-window fit
- **Thinking levels** — 7 levels, from "off" to "max"
- **Fast mode** — quick toggle for lightweight tasks
- **Per-role models** — assign different models to main agent, advisor, and subagents
- **Model comparison** — side-by-side comparison of models
- **Provider config** — add/edit/remove providers, OAuth login, API keys
- **Live provider catalog** — login/logout (sign-out removes every stored credential for the provider) and provider/model mutations refresh all selectors
- **Fetch models** — a custom provider's form pulls the list from your OpenAI or Anthropic Messages endpoint so you can pick models and edit any row before saving; keeping the list updated automatically is a separate choice under **Advanced options**
- **Provider quotas** — the tray menu shows each provider's used share per time window, and **Quotas in the sidebar** (Settings → GUI, off by default) adds a strip above Settings
- **Usage dashboard** — requests, tokens, cost, cache-hit, speed, errors with time ranges and charts
- **Model benchmark** — run the bundled omp TTFT, prefill, and decode benchmark from a native results table

## Conversation Dock

Live execution state renders between the transcript and composer instead of in a separate drawer:

| Card | What it supports |
|---|---|
| **Todo** | Phase progress, status cycling, inline editing, drag reorder, and read-only change snapshots preserved in the transcript |
| **Plan** | Rendered steps or raw Markdown, approval, save-only review with suggested topic filenames, per-step feedback, refresh, and plan-mode controls |
| **Agents** | Live roster, list/graph views, labeled tasks, status, stale/no-active-turn warnings, cancellation, and expandable subagent transcripts |
| **Queue** | Inline queued-message bubbles plus a manager for reorder, remove, clear, and cross-lane moves between steering and follow-up |

Cards self-gate when inactive, collapse independently, and share one scrollable dock kept well below half the window so the transcript stays usable; focusing a card gives it more room, and the divider is draggable. Large Todo and Agents collections render bounded summaries that preserve actionable or urgent rows and the newest completed work. “View all” focuses one card, exposes the complete list, reduces sibling cards to headers, and keeps the composer reachable without nested vertical scrollbars.

A compact **goal strip** in the dock carries the session's active goal and its controls.

## Context

- **Context strategy row** — one line under the composer shows the running model, its context window, the compaction strategy, and the method that will really run for that model; click it to switch between Balanced, Preserve detail, and the experimental Notes-backed mode, tune the threshold and kept history, and toggle automatic compaction and larger-model promotion
- **Context breakdown by category** — `/context` and the usage popover beside Send show one stacked bar and a row per category (messages, tool schemas, system prompt, system context, skills) with tokens and share of the window, plus the auto-compact buffer and free space, matching the compaction threshold the strategy row shows
- **Context report** — per-message token bars for auditing a session's context consumption
- **Session metrics** — the title bar shows total tokens, cost, cache-hit rate, and actual execution time for the active session
- **Prompt cache** — Session Info says whether your next message reads the prompt cache: until when or why not, and how many tokens it reads or re-sends

## Look & Feel

- The default theme uses one accent family: light mode is warm paper with a teal accent; dark mode is its night version (same hue family, not a separate cobalt palette)
- The window header looks the same on macOS, Windows and Linux: it lines up with the window controls, the panel and settings headers match its height and drag the window, and Windows and Linux open the app menu from a header button
- Clear surface hierarchy: canvas, sidebar, user bubbles (visible hairline border), and inset code blocks
- Hover/press states change only color and alpha — layout never shifts on interaction (motion tokens `--omp-motion-fast` / `--omp-motion-med`, lint-enforced)
- Session switching keeps the old transcript on screen until the new one is ready — no blank flash mid-switch
- Calm motion: transcript turns, tool cards, and panels appear in place rather than sliding or cascading in; dialogs, menus, and toasts use short fades with no bounce or backdrop blur
- Streaming replies render formatted as they arrive — lists, tables, and code blocks take their final shape immediately instead of reflowing when each paragraph completes

## Themes

![Theme editor with color pickers and a live preview](https://raw.githubusercontent.com/nornzach/oh-my-pi-gui/main/docs/screenshots/en/16-theme-editor.png)

- **Built-in themes** — pick one from the theme picker, Rosé Pine included
- **Theme editor** — click **New theme** in the theme picker to make a theme without writing JSON: pick colors for the background, text, accent, sidebar, title bar, borders, your messages and the status colors, and every other color follows, with a live preview. **Generate from accent** builds matching surfaces from one color, and the pencil beside a custom theme changes or deletes it
- **Theme files** — add `.json` files to `~/.omp/gui/themes`. A theme starts from a built-in one (`"extends": "nord"`) and overrides any of the GUI's colors; edits apply while the app runs, and the picker lists anything it had to skip

## Workspace Drawer

The drawer is reserved for secondary workspace inspection:

| Panel | What it shows |
|---|---|
| **Overview** | Where the drawer opens: context use by category, folder, branch and model, uncommitted files, what is running (the agent, subagents, side questions, todo progress) and each MCP server's state, with links to the full views. Chat tabs show only context, workspace and running work |
| **Side questions** | This session's `/btw` topics and their full threads, with follow-up, stop, copy and branch |
| **Changes** | File diffs from agent edits |
| **Files** | Workspace file tree plus in-drawer Markdown, text and image previews (PNG, JPEG, GIF, WebP, AVIF, BMP, ICO and SVG; click an image to zoom) for local response links; right-click a file to reveal, open, preview or copy its path |
| **Agents** | This turn's agents or all of them, as a list or a graph, with pause, stop and expand |
| **Terminal** | Terminal sessions for the workspace. The agent can also work in sessions you watch here, on this machine or over SSH; password, passphrase and new-host prompts wait for you, and the agent never sees what you type |
| **Browser** | An in-app browser page |

## Command Palette (`⌘K`)

Every omp slash command is available as a grouped, searchable menu:

- Sub-menus, argument prompts, and toggles all run real RPC
- Fully localized (English, Chinese and Russian)
- Fuzzy search across all commands

## Native Management Surfaces

- **Skills** — inspect, enable/disable, preview instructions
- **MCP servers** — add (stdio/http/sse), test connection, manage auth
- **Security Center** — scan results, findings, dispositions
- **SSH hosts** — manage host configs, test connections
- **Plugins & marketplaces** — browse community plugin catalogs (author/license/category/tags, clickable repository/homepage links), install with confirmation before local execution rights are granted, configure plugin features, and manage versions; executable plugin changes restart the originating tab when idle (or right after the running turn) and verify before refreshing
- **Declarative plugin themes** — plugins can ship a `gui.theme` token map; tokens are validated against the transcript palette and layered over the active theme, with the agent theme winning conflicts

## Voice, Collaboration & Debugging

- **Live voice** — real-time speech sessions with live transcripts, levels and mute

  ![Live voice dialog](https://raw.githubusercontent.com/nornzach/oh-my-pi-gui/main/docs/screenshots/en/18-voice.png)

- **Collaboration** — host or join a shared session over a relay, with editable and read-only links and a participant list

  ![Live collaboration dialog](https://raw.githubusercontent.com/nornzach/oh-my-pi-gui/main/docs/screenshots/en/19-collab.png)

- **Debugger console** — see the agent's debug sessions, inspect threads and stack frames, and continue, pause, step or terminate them

  ![Debugger console with a stopped session](https://raw.githubusercontent.com/nornzach/oh-my-pi-gui/main/docs/screenshots/en/20-debug.png)

## Auto-Update

- Checks GitHub Releases shortly after launch, then every few hours
- Per-version dismissal (won't nag about a version you skipped)
- Download stays user-initiated and reports live progress
- Platform-aware update metadata: macOS clients use `latest-mac.yml` and architecture-matched DMGs, Windows x64 clients use `latest.yml` and the NSIS installer, and Linux clients use `latest-linux.yml`; every payload is verified against its release metadata before replacement

## Crash Recovery

- Renderer crashes auto-recover with rate limiting
- Runtime errors logged to bounded JSONL at `~/Library/Application Support/omp/logs/gui-runtime.jsonl`
- Replacing app resources triggers clean relaunch (no white screen)

## Proxy Support

The app resolves proxy settings in order:
1. Explicit GUI preference (Settings → System & advanced → Advanced → HTTP proxy)
2. Inherited env vars (terminal launch)
3. macOS system proxy (auto-detected via Chromium PAC resolution)

The agent can only use HTTP and HTTPS proxies. The HTTP proxy setting refuses anything else with an explanation, and a SOCKS proxy from a saved setting, the environment or the system is skipped with a warning, so use your proxy client's HTTP port.
