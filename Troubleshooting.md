# Troubleshooting

## Common Issues

### `Built-in omp not found` at startup

**Cause:** No `resources/omp` binary in the clone (it's gitignored, ~200 MB).

**Fix:** Run `bun run build:omp` (requires the monorepo nested-checkout layout), or drop in a prebuilt sidecar binary at `resources/omp`.

---

### `build-bundled-omp must run inside the omp monorepo`

**Cause:** The GUI repo isn't at `packages/gui/` inside a monorepo clone.

**Fix:** Re-create the nested checkout:

```bash
git clone https://github.com/nornzach/oh-my-pi.git omp-monorepo
cd omp-monorepo && bun install && cd packages
git clone https://github.com/nornzach/oh-my-pi-gui.git gui
cd gui && bun install
```

See [Development](Development) for details.

---

### `replacing stale addon ... version sentinel != <ver>`

**Cause:** Informational message — the cached `pi_natives` was old; the build script replaced it automatically.

**Fix:** No action needed.

---

### `Failed to download @oh-my-pi/pi-natives-<platform>@<ver>`

**Cause:** That natives version isn't on npm yet.

**Fix:** Build from source:

```bash
bun --cwd=packages/natives run build
```

(Rust toolchain required), then re-run `bun run build:omp`.

---

### Intel DMG crashes at launch / sidecar exits immediately

**Cause:** Wrong-architecture sidecar was packaged.

**Fix:** Always use `bun run package:mac:x64` for Intel builds. The arm64 sidecar will not run on Intel Macs.

---

### macOS blocks first launch

**Cause:** The app and bundled sidecar are ad-hoc signed but not notarized, so Gatekeeper may flag them.

**Fix:** Right-click the app -> **Open**, or go to *System Settings -> Privacy & Security -> Open Anyway*.

---

### Windows SmartScreen blocks first launch

**Cause:** The Windows x64 package is currently unsigned.

**Fix:** After confirming the installer or portable executable came from the official [v0.9.24 release](https://github.com/nornzach/oh-my-pi-gui/releases/tag/v0.9.24), choose **More info -> Run anyway**. If your organization blocks unsigned executables, use a signed build or ask an administrator to approve it.

---

### Linux AppImage does not start

**Cause:** The AppImage is not executable, or the distribution lacks `libfuse2`, which the AppImage runtime needs to mount itself (newer Ubuntu releases no longer ship it by default).

**Fix:** `chmod +x omp-<ver>.AppImage`, then install FUSE 2 (`sudo apt install libfuse2`, or `libfuse2t64` on Ubuntu 24.04+). Alternatively, install the `.deb` package, which needs no FUSE.

---

### `/btw` says "A /btw question is still running"

**Cause:** The agent runs one side question at a time. Before v0.9.17, closing the Side Question dialog mid-answer left that answer running in the background, so the next question was rejected.

**Fix:** Update to v0.9.17 or later — closing the dialog now stops the running answer, and **Stop answer** cancels it explicitly. On older builds, wait for the previous answer to finish.

---

### Sidecar crashes repeatedly on startup

**Cause:** The sidecar binary may be corrupted or wrong architecture.

**Fix:**
1. Delete `resources/omp` (or `resources/omp.x64`)
2. Rebuild: `bun run build:omp` (arm64) or `bun run build:omp:x64` (Intel)
3. Restart the app

If the sidecar still fails, check the log viewer (`⌘J` -> Logs panel) for the error output.

---

### Session not appearing in sidebar

**Cause:** Session index may not have picked up the file yet, or the session file is outside `~/.omp/sessions/`.

**Fix:**
1. Verify the session file exists: `ls ~/.omp/sessions/`
2. Restart the app (the session index re-scans on launch)
3. Check that the session file has a valid 256-byte title slot

If the session is a tool-free chat, look under the global **Chats** section rather than its working directory. Chat files retain a `cwd` for runtime context, but they are deliberately not rendered inside workspace groups.

---

### Stats dashboard shows no data

**Cause:** The stats server may not be running, or the app hasn't detected it yet.

**Fix:**
1. Verify the stats server is reachable: `curl http://localhost:3847/api/stats/overview`
2. The stats server starts when omp runs — start a session first
3. The stats tab probes lazily on first open; close and reopen it

---

### Commands seem to queue but don't execute

**Cause:** RPC commands are serialized — only one runs at a time. `bash` is the only exception (runs in background).

**Fix:** Wait for the current command to complete. If stuck, press `Esc` to abort the current turn, which unblocks the queue.

---

### Provider or model selectors look stale

**Cause:** The upstream `/v1/models` request may still be running, or the provider rejected model discovery.

**Fix:**
1. Open **Settings → Providers** and use refresh; explicit refresh bypasses the model cache.
2. Check the provider row for the upstream discovery error.
3. Verify the provider base URL, API key, and `/v1/models` compatibility.

Login, logout, and provider/model add, edit, or delete actions refresh every selector automatically.

---

### Syncing the monorepo with upstream

Run from the monorepo root:

```bash
bash packages/gui/scripts/sync-upstream.sh
```

If the merge stops on a conflict, resolve it first, commit at the monorepo root, and only then resume after the merge step:

```bash
git add -A && git commit
SKIP_MERGE=1 bash packages/gui/scripts/sync-upstream.sh
```

Re-running with `SKIP_MERGE=1` before the merge is committed builds whatever half-resolved tree is on disk.

---

### Window opens blank / black on first launch after install

**Windows, v0.9.14 and earlier:** the packaged app stayed blank because Electron's `en-US.pak` locale was stripped from the build ([#12](https://github.com/nornzach/oh-my-pi-gui/issues/12)). Fixed in v0.9.15 — update to the latest release.

**Cause (macOS, first launch):** The packaged app can stay on its blank pre-paint background for a while on the very first launch (Spotlight indexing, first-run of the ~200 MB sidecar binary, model-provider discovery timeouts) — and the packaged renderer can be stale if `bun run build` wasn't run right before `package:*`.

**Fix:**

1. Wait up to a minute on the first launch — the UI should paint once the sidecar finishes starting.
2. If it stays blank, quit and relaunch from `/Applications` (not from inside the mounted DMG).
3. When packaging yourself, always run `bun run build` immediately before `bun run package:mac:arm64` / `package:mac:x64` — electron-builder only packages `out/`, it never builds it. A stale `out/renderer` produces a package that misses your latest UI changes (looks like an older version).
4. Renderer diagnostics land in `~/Library/Application Support/omp/logs/gui-runtime.jsonl` — check it after a failed launch.

---

## Getting Help

- [Report an issue](https://github.com/nornzach/oh-my-pi-gui/issues)
- [Check existing issues](https://github.com/nornzach/oh-my-pi-gui/issues?q=is%3Aissue)
- [View releases](https://github.com/nornzach/oh-my-pi-gui/releases)
