# Development

## Prerequisites

- **Git** (required for all targets)
- **macOS** (required for DMG build targets)
- **Windows x64** can be cross-built from macOS or Linux; Windows runtime smoke testing still needs a Windows x64 host.
- **Linux x64** release packages (AppImage + deb) are built by CI (`.github/workflows/release-linux.yml`), not locally.
- **Bun >= 1.4** (`build:omp` fails on 1.3 — check `bun --version` before packaging, and beware a Homebrew `bun` earlier than the one in `~/.bun/bin`)
- Two repos checked out in a nested layout:

```
omp-monorepo/                    # clone of omp (the agent)
├── packages/
│   ├── gui/                     # clone of oh-my-pi-gui (this repo)
│   ├── coding-agent/
│   └── natives/
└── ...
```

## Clone & Setup

```bash
# 1. Clone the monorepo
git clone https://github.com/nornzach/oh-my-pi.git omp-monorepo
cd omp-monorepo && bun install && cd ..

# 2. Clone the GUI into packages/gui
cd omp-monorepo/packages
git clone https://github.com/nornzach/oh-my-pi-gui.git gui
cd gui && bun install
```

## Build Commands

From `packages/gui/`:

```bash
# Build renderer + main + preload -> out/
bun run build

# Compile the agent sidecar binary
bun run build:omp           # arm64 (Apple Silicon)
bun run build:omp:x64       # x64 (Intel)
bun run build:omp:win       # Windows x64 -> resources/omp.exe

# Package into DMG
bun run package:mac:arm64   # -> dist/omp-<ver>-arm64.dmg
bun run package:mac:x64     # -> dist/omp-<ver>.dmg

# Windows x64 (NSIS + portable)
bun run package:win -- --publish never

```

> `resources/omp*` are gitignored build artifacts (~200 MB each). You must run `build:omp` before packaging.

## Dev Commands

```bash
# Start dev mode with HMR
bun run dev

# Run against monorepo agent source instead of bundled sidecar
OMP_SIDECAR=source bun run dev

# Type checking
bun run check:types         # tsc --noEmit

# Lint & format
bun run check               # surface lint + biome check + tsc
bun run lint                # biome lint
bun run fix                 # biome check --write --unsafe
bun run fmt                 # biome format --write

# Tests
bun run test                # vitest run
bun run test:watch          # vitest (watch mode)
bun run test:e2e            # playwright
bun run bench               # vitest bench

# RPC contract between renderer and sidecar
bun run check:protocol      # scripts/check-protocol.ts
```

## Code Generation

```bash
bun run gen:types                   # Generate TypeScript types
bun run gen:icons                   # Generate icons
bun scripts/gen-settings-schema.ts  # Generate settings schema
```

## Release Process

The canonical, step-by-step procedure is the [Release Runbook in `AGENTS.md`](https://github.com/nornzach/oh-my-pi-gui/blob/main/AGENTS.md#release-runbook). Every release follows it in order:

1. **Preconditions** — both checkouts (GUI and monorepo) on `main` and clean.
2. **Upstream sync** — `bash packages/gui/scripts/sync-upstream.sh`; push monorepo results to the fork.
3. **Release prep** — bump `package.json`, write the `CHANGELOG.md` section, update the README (English **and** 中文), then `bunx vitest run && bun run check:types && bun run build`.
4. **Commit, tag, push** — `release(gui): vX.Y.Z`, tag `vX.Y.Z`.
5. **Sidecars** — `bun run build:omp` and `bun run build:omp:x64`, `file` to confirm each architecture, `bun scripts/smoke-sidecar.mjs` on each.
6. **Installers** — `bun run package:mac:arm64 -- --publish never` and `bun run package:mac:x64 -- --publish never` (never plain `package:mac`); verify `codesign --verify --deep --strict` and the bundled sidecar's architecture; merge both architectures into one `latest-mac.yml`.
7. **Publish** — the GitHub Release with both DMGs, both ZIPs, blockmaps and the merged `latest-mac.yml`; record the monorepo commit the sidecars were built from.
8. **Windows and Linux** — built by CI on release publish (`release-windows.yml`, `release-linux.yml`): each reproduces the sidecar from `sidecar-source.json`'s monorepo pin, smoke-tests it, and attaches its installers plus `latest.yml` / `latest-linux.yml`.

v0.9.37 bundles omp from upstream `main` past **18.17.0**, monorepo commit `4f05e213`, with its native addon from npm 18.17.0. The sidecar is compiled from whatever `nornzach/oh-my-pi` checkout you ran `build:omp` against, so always record the revision.

## Code Conventions

- **No `any` types** — use proper TypeScript types everywhere
- **Private fields** — use `#private` class fields, not underscore convention
- **i18n** — all user-facing strings go through `useT()` hook; update `en.ts`, `zh.ts` and `ru.ts`
- **Markdown rendering** — always sanitize model output through `MarkdownRenderer`
- **Tests** — use the linkedom harness pattern for DOM testing

## Upstream Sync

To sync the monorepo with upstream omp changes:

```bash
bash packages/gui/scripts/sync-upstream.sh
```

This fetches upstream, merges `upstream/main`, re-provisions natives, rebuilds the sidecar, and runs the GUI build + tests.

If the merge stops on a conflict, resolve it **first**, commit at the monorepo root, then resume after the merge step:

```bash
# at the monorepo root (git there = the nornzach/oh-my-pi fork)
git add -A && git commit
SKIP_MERGE=1 bash packages/gui/scripts/sync-upstream.sh
git push origin main            # never push to upstream
```

Format monorepo files with the monorepo's own tooling (`oxfmt` / `oxlint`), not the GUI's Biome — Biome reformatting there creates large diffs against upstream and future merge conflicts.

## Scripts Directory

| Script | Purpose |
|---|---|
| `build-bundled-omp.ts` | Compile the agent sidecar binary (what `build:omp` runs) |
| `check-main-bundle.ts` | Assert the packaged `.app` carries every runtime import of the main bundle |
| `check-protocol.ts` | Diff the renderer's RPC types against the adjacent `coding-agent` source |
| `lint-surfaces.mjs` | Enforce the surface-color and typography policy |
| `gen-types.ts` / `gen-icons.ts` / `gen-settings-schema.ts` | Code generation |
| `capture-showcase.ts` + `showcase-data.ts` / `showcase-fixture.ts` | Regenerate `docs/screenshots/<lang>/` and the landing page's `site/assets/` against a synthetic fixture workspace |
| `smoke-sidecar.mjs` | Smoke-test the sidecar binary |
| `sync-upstream.sh` | Sync monorepo with upstream |
| `protocol/contract.ts` | The RPC contract fixture `check:protocol` compares against |

Run `bun run build && bun scripts/capture-showcase.ts`. The capture writes PNGs to `docs/screenshots/<lang>/`, then cuts the landing page's WebP copies into `site/assets/`, which needs `cwebp`. This wiki links the English PNGs from the repository's `main` branch, so its images update with them. Screenshots are never captured from a real working directory — `showcase-fixture.ts` builds a throwaway project so nothing personal can end up in a published image.

## Public Site

`site/index.html` is the GitHub Pages landing page; Pages publishes the `site/` directory, not the repo root. Its version string and download links (both DMGs, the Windows installer, and the Linux AppImage) are hydrated from the Releases API when the page is opened, so cutting a release needs no site edit — the numbers in the HTML are only the no-JS fallback. Never commit a root `index.html`: it is a stale renderer-entry build output, and at the repo root it would replace the landing page live.

## Tech Stack

| Layer | Technology |
|---|---|
| Shell | Electron 36 |
| UI | React 19 |
| State | Zustand |
| Bundler | electron-vite |
| Packager | electron-builder |
| Linter | Biome |
| Tests | Vitest + Playwright |
| Types | TypeScript (strict) |
| Styles | Tailwind CSS |
