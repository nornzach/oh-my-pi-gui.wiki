# Features

## Conversation Core

- **Streaming text** — token-by-token rendering with full Markdown (GFM, syntax-highlighted code, KaTeX math, mermaid diagrams)
- **Thinking blocks** — collapsible reasoning display, toggle visibility with `⌃T`
- **Tool cards** — dedicated renderers for bash, edit, read, grep, glob, find, task, debug, browser, computer, LSP, GitHub, and more
- **Background coordination** — `wait` cards summarize background jobs and peer-agent waits; `read proc://…` exposes process/service state; `write agent://…` and `write proc://…/kill|mode` render peer messages and process controls as structured actions
- **Native PDF pages** — PDF page screenshots returned by the bundled omp reader render directly inside read-tool cards
- **Conversation navigator** — a stack of anchor buttons along the transcript (timestamp + preview) jumps between turns in long sessions; past 32 anchors it switches to a denser list, past 64 it compacts further
- **Execution groups** — reasoning/tool phases collapse to a single-line disclosure and preserve the user's explicit open/closed state across streaming and finalization
- **Steering** — send a follow-up message mid-stream without aborting
- **Follow-up queue** — queue messages to run after the current turn completes
- **Image attachments** — paste or drag images into the composer
- **Native writing assistance** — editable surfaces use platform spelling, autocorrect, sentence capitalization, and replacement suggestions
- **Interrupt mode** — choose between "immediate" (abort on new input) or "wait" (queue)
- **`/btw` side questions** — ask something outside the main conversation without touching its transcript. The answer streams as it is written, follow-ups continue the same side topic, **Stop answer** cancels a running one (closing the dialog does too), and **Branch into conversation** promotes a completed answer into the session. Topics are saved to the session's shared `/btw` history, which the TUI reads as well

## Session Management

- **Code / Work navigation** — Code groups project-bound agents by workspace; Work uses a GUI-managed default workspace with no folder picker; searchable tool-free Chats remain separate
- **Session tabs** — as many parallel tabs as you like, each with its own sidecar; restored tabs start only when you open them
- **Two-session split view** — drag a tab into the workspace or use its context menu to render two isolated sessions side by side or stacked, with a resizable keyboard-accessible divider
- **Persistent tab workspace** — open-tab order and the active session survive restarts and app replacement; disposable empty startup tabs are removed after real work opens
- **Settled background runs** — background tabs continue running until the agent reports `session_settled`, so late session events are not lost
- **Large-history restore** — saved transcripts are restored with byte-bounded paging rather than loading an entire large file at once
- **Recent-first navigation** — sessions and workspace groups move by last use while pinned sessions remain first
- **Branch & fork** — branch inside the current session, or copy the conversation through any user or assistant turn into an independent session opened in a new tab
- **Session tree** — visual fork graph showing session lineage; laid out in linear time, so sessions with tens of thousands of entries open without freezing
- **Session model recovery** — reopening a session whose saved model is gone (provider removed, signed out) offers to continue on your current model; a tab restarted onto such a session falls back to the default model with a warning
- **Handoff** — transfer a session to a new window or teammate
- **Export** — export session as HTML
- **Search** — session picker accessible via sidebar and command palette (`⌘K`)

## Parallel Sessions & Worktrees

- At most two sessions can be visible together; both keep their own transcript, composer, streaming state, and RPC channel
- Split layouts support left/right and top/bottom placement and are restored with the tab workspace
- Each tab can optionally run in its own git worktree
- Worktrees are created at `~/.omp/wt/gui-<name>-<hash7>` on branch `omp/gui/<name>`
- Background tabs keep executing autonomously with status indicators
- Ownership guards prevent two sidecars from attaching to the same session file
- Closing a tab prompts to clean up the worktree

## Model & Provider Management

- **Model picker** — grouped by provider, shows auth status and context-window fit
- **Thinking levels** — 7 levels, from "off" to "max"
- **Fast mode** — quick toggle for lightweight tasks
- **Per-role models** — assign different models to main agent, advisor, and subagents
- **Model comparison** — side-by-side comparison of models
- **Provider config** — add/edit/remove providers, OAuth login, API keys
- **Live provider catalog** — login/logout (sign-out removes every stored credential for the provider) and provider/model mutations refresh all selectors; custom OpenAI and Anthropic Messages endpoints discover `/v1/models` only when explicitly enabled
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
- **Context usage popover** — the composer shows used/available tokens in real time; the popover adds percentage, category breakdown, and explicit used/remaining totals
- **Context report** — per-message token bars for auditing a session's context consumption
- **Session metrics** — the title bar shows total tokens, cost, cache-hit rate, and actual execution time for the active session

## Look & Feel

- One accent family: light mode is warm paper with a teal accent; dark mode is its night version (same hue family, not a separate cobalt palette)
- Clear surface hierarchy: canvas, sidebar, user bubbles (visible hairline border), and inset code blocks
- Hover/press states change only color and alpha — layout never shifts on interaction (motion tokens `--omp-motion-fast` / `--omp-motion-med`, lint-enforced)
- Session switching keeps the old transcript on screen until the new one is ready — no blank flash mid-switch
- Calm motion: transcript turns, tool cards, and panels appear in place rather than sliding or cascading in; dialogs, menus, and toasts use short fades with no bounce or backdrop blur
- Streaming replies render formatted as they arrive — lists, tables, and code blocks take their final shape immediately instead of reflowing when each paragraph completes

## Workspace Drawer

The drawer is reserved for secondary workspace inspection:

| Panel | What it shows |
|---|---|
| **Diff** | File diffs from agent edits |
| **Files** | Workspace file tree plus in-drawer Markdown and text previews for local response links |
| **Logs** | Sidecar log output (tail) |

## Command Palette (`⌘K`)

Every omp slash command is available as a grouped, searchable menu:

- Sub-menus, argument prompts, and toggles all run real RPC
- Fully localized (English + Chinese)
- Fuzzy search across all commands

## Native Management Surfaces

- **Skills** — inspect, enable/disable, preview instructions
- **MCP servers** — add (stdio/http/sse), test connection, manage auth
- **Security Center** — scan results, findings, dispositions
- **SSH hosts** — manage host configs, test connections
- **Plugins & marketplaces** — browse community plugin catalogs (author/license/category/tags, clickable repository/homepage links), install with confirmation before local execution rights are granted, configure plugin features, and manage versions; executable plugin changes restart the originating tab when idle (or right after the running turn) and verify before refreshing
- **Declarative plugin themes** — plugins can ship a `gui.theme` token map; tokens are validated against the transcript palette and layered over the active theme, with the agent theme winning conflicts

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
1. Explicit GUI preference (Settings → GUI → HTTP proxy)
2. Inherited env vars (terminal launch)
3. macOS system proxy (auto-detected via Chromium PAC resolution)
