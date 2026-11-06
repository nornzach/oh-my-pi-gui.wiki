# Keyboard Shortcuts

Press `⌘/` (or `⌃/`) inside the app to open the interactive **Hotkeys Dialog** — a searchable panel where you can view and rebind every shortcut.

## Remappable Actions

All shortcuts below can be customized via the Hotkeys Dialog. Overrides are stored locally in GUI preferences (never written to the TUI's `keybindings.yml`).

| Shortcut | Action | Overlay-safe |
|---|---|---|
| `⌘K` / `⌃K` | Command palette | Yes |
| `⌘,` / `⌃,` | Settings | Yes |
| `⌘B` / `⌃B` | Toggle left sidebar | Yes |
| `⌘J` / `⌃J` | Toggle right workspace panel | Yes |
| `⌘/` / `⌃/` | Open this shortcuts panel | Yes |
| `⌃P` | Cycle to next model | Yes |
| `⇧⌃P` | Cycle to previous model | |
| `⌥R` | Retry last turn | |
| `⌥P` | PR Center panel | |
| `⌥↑` | Dequeue — restore queued messages to composer | |
| `⌥⇧P` | Toggle plan mode | |
| `⌃O` | Expand/collapse all tool cards | |
| `⌃T` | Toggle thinking block visibility | |
| `⌥M` | Open model picker | |
| `⌥A` | Agent hub | |
| `⌘T` | New agent tab | |
| `⇧⌘T` | New chat tab | |
| `⌥T` | New worktree tab (own git worktree) | |

> "Overlay-safe" means the shortcut fires even when a dialog or overlay is open.

## Non-Remappable Shortcuts

| Key | Action | Notes |
|---|---|---|
| `Esc` | Abort current turn | Suppressed when a dialog/overlay is open |
| `⇧Tab` | Cycle thinking level | Only fires when a `<textarea>` has focus |

## Composer Shortcuts

These work when the input box is focused:

| Key | Action |
|---|---|
| `Enter` | Send message |
| `⇧Enter` | New line |
| `Enter` while a turn runs | Steer the running turn |
| `⌘Enter` (`Ctrl+Enter` on Windows and Linux) | Queue a follow-up for when the turn ends; on macOS `⌃Enter` does this too |
| `⌃R` | Toggle history search overlay |
| `⌃G` | Open fullscreen composer editor |
| `↑` (first line) | Recall older prompt from history |
| `↓` (last line) | Recall newer prompt from history |
| `↑` / `↓` (in autocomplete) | Navigate completion items |
| `Tab` / `Enter` (in autocomplete) | Accept completion |
| `Esc` (in autocomplete) | Close menu |
| `Esc` (in paste menu) | Paste inline |

## Tabs

| Key | Action |
|---|---|
| `⌘1`–`⌘9` | Select a tab (`⌘9` selects the last) |
| `⌃Tab` / `⌃⇧Tab` | Next / previous tab |
| `⌥⇧⌘←` / `⌥⇧⌘→` | Move the current tab |

## Find in the Conversation

| Key | Action |
|---|---|
| `⌘F` | Find in the conversation (in the browser page when it has focus) |
| `Enter` / `⇧Enter` | Next / previous match while the find bar is open |
| `⌘G` / `⇧⌘G` | Find next / previous (`F3` / `⇧F3` on Windows and Linux) |
| `Esc` | Close the find bar |

## Sidebar Selection

| Key | Action |
|---|---|
| `⌘`-click | Select or deselect a session |
| `⇧`-click | Select every session between two clicks |
| `⌘A` | Select every session shown (while selecting) |
| `⌫` | Delete the selected sessions (asks first) |
| `Esc` | Leave selection |

## Input Prefixes

Type these at the start of the input box to trigger special modes:

| Prefix | Mode |
|---|---|
| `!` | Shell / bash mode |
| `$` | Python mode |
| `@` | File mention (autocomplete) |
| `/` | Slash command autocomplete |
| `->` / `=>` | Queue shorthand |

## Native Menu Accelerators

| Accelerator | Menu Item |
|---|---|
| `⌘,` | Settings… |
| `⌘N` | New Session |
| `⇧⌘N` | New Window |
| `⌘B` | Toggle Sidebar |
| `⌘J` | Toggle Panel |
| `⌘E` | Export HTML |
| `⌘F` | Find |
| `⌘G` / `⇧⌘G` | Find Next / Find Previous |

> `⌘T` (new tab) and `⇧⌘T` (new chat tab) are intentionally **not** menu accelerators — they live only in the renderer keymap so users can remap them.

## Global Shortcut

| Shortcut | Action |
|---|---|
| `⌘⇧O` | Toggle window visibility — hide if focused, show if hidden, or spawn new window |

This works system-wide when the app is running.
