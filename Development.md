# Development

## Prerequisites

- **Git** (required for all targets)
- **macOS** (required for DMG build targets)
- **Windows x64** can be cross-built from macOS or Linux; Windows runtime smoke testing still needs a Windows x64 host.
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

## Release Checklist

The v0.9.11 GUI release bundles omp **18.4.4** from monorepo commit `041735fbbe`. Record the exact agent revision used for each future build in that release's notes; the sidecar is compiled from whatever `nornzach/oh-my-pi` checkout you ran `build:omp` against.

Before cutting a release:

```bash
bun run check:types          # must pass
bunx biome check .           # must pass
bunx vitest run              # must pass
bun run build                # must succeed
bun run package:mac:arm64   # build omp-0.9.11-arm64.dmg
bun run package:mac:x64     # build omp-0.9.11.dmg
bun run build:omp:win       # build Windows x64 sidecar
bun run package:win          # build omp-0.9.11-setup.exe and omp-0.9.11-portable.exe
```

Publish both ZIP/blockmap update payloads and `latest-mac.yml` with the DMGs, plus the Windows installers, blockmap, and `latest.yml`; record the exact `nornzach/oh-my-pi` commit used to compile the bundled sidecars in the release notes. macOS sidecars are ad-hoc signed during the build; Windows packages remain unsigned.

## Code Conventions

- **No `any` types** — use proper TypeScript types everywhere
- **Private fields** — use `#private` class fields, not underscore convention
- **i18n** — all user-facing strings go through `useT()` hook; update both `en.ts` and `zh.ts`
- **Markdown rendering** — always sanitize model output through `MarkdownRenderer`
- **Tests** — use the linkedom harness pattern for DOM testing

## Upstream Sync

To sync the monorepo with upstream omp changes:

```bash
bash packages/gui/scripts/sync-upstream.sh
```

This re-provisions natives, rebuilds the sidecar, and runs the GUI build + tests.

If you hit a merge conflict during sync:

```bash
SKIP_MERGE=1 bash packages/gui/scripts/sync-upstream.sh
```

Then resolve conflicts manually and re-run.

## Scripts Directory

| Script | Purpose |
|---|---|
| `build-bundled-omp.ts` | Compile the agent sidecar binary (what `build:omp` runs) |
| `check-main-bundle.ts` | Assert the packaged `.app` carries every runtime import of the main bundle |
| `check-protocol.ts` | Diff the renderer's RPC types against the adjacent `coding-agent` source |
| `lint-surfaces.mjs` | Enforce the surface-color and typography policy |
| `gen-types.ts` / `gen-icons.ts` / `gen-settings-schema.ts` | Code generation |
| `capture-showcase.ts` + `showcase-data.ts` / `showcase-fixture.ts` | Regenerate `docs/screenshots/<lang>/` against a synthetic fixture workspace |
| `smoke-sidecar.mjs` | Smoke-test the sidecar binary |
| `sync-upstream.sh` | Sync monorepo with upstream |
| `protocol/contract.ts` | The RPC contract fixture `check:protocol` compares against |

The capture writes PNGs to `docs/screenshots/<lang>/`; the landing page ships WebP copies under `site/assets/`. Screenshots are never captured from a real working directory — `showcase-fixture.ts` builds a throwaway project so nothing personal can end up in a published image.

## Public Site

`site/index.html` is the GitHub Pages landing page; Pages publishes the `site/` directory, not the repo root. Its version string and both download links are hydrated from the Releases API when the page is opened, so cutting a release needs no site edit — the numbers in the HTML are only the no-JS fallback. Never commit a root `index.html`: it is a stale renderer-entry build output, and at the repo root it would replace the landing page live.

## Tech Stack

| Layer | Technology |
|---|---|
| Shell | Electron 35 |
| UI | React 19 |
| State | Zustand |
| Bundler | electron-vite |
| Packager | electron-builder |
| Linter | Biome |
| Tests | Vitest + Playwright |
| Types | TypeScript (strict) |
| Styles | Tailwind CSS |
