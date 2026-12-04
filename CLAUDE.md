# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Watermarker: an Electron desktop app that opens a local image, places a text watermark in an interactive editor, and saves a flattened copy in the **same** format as the source (PNG/JPEG/WebP/TIFF/GIF only).

## Source of truth

- `specs/` is the project's brain source, numbered by order of authority. `specs/00-INIT-PLAN.md` is the binding contract. Read it before building anything.
- `specs/01-V2-PLAN.md` is the pending polish round. It adds no new features: it covers reliability/dirty state, canvas limits, a11y/keyboard, ResizeObserver, a vitest/eslint/CI gate, and docs. It may refine v1 behavior, but it never overrides §1–§6 of `00-INIT-PLAN.md`. Leave `00-INIT-PLAN.md` untouched until the polish round lands.
- `AGENTS.md` (imported below) is the detailed project memory: milestone state, IPC handler behavior, non-negotiable spec constraints, verification history, and API gotchas. Keep it current when behavior changes.

@AGENTS.md

## Commands

```bash
npm run dev          # electron-vite dev with HMR
npm run typecheck    # tsc for node (main/preload/shared) + web (renderer) projects
npm run build        # typecheck, then electron-vite build into out/
npm run start        # preview the built app
npm run spike        # spike/spike.mjs: 40 sharp + font-list checks (the only automated test)
npm run icon         # regenerate build/icon.png
npm run pack         # build + unpacked app in release/
npm run dist         # build + installers for the host OS (dist:linux | dist:mac | dist:win)
```

- There is no unit-test runner or linter yet (vitest/eslint are planned in v2). `npm run spike` runs as a single script, so you cannot run one test on its own. To verify a change, run `typecheck`, `build`, and `spike`, then boot the app.
- Package each OS on that OS. npm installs only the host's `@img/sharp-<os>-<arch>`, so a cross-built package cannot load sharp. CI (`.github/workflows/release.yml`) uses a native-OS matrix on `v*` tags.

## Architecture (big picture)

The app has three secure tiers (`contextIsolation: true`, `sandbox: true`, `nodeIntegration: false`):

- **main** (`src/main/`): `index.ts` creates the window. `ipc.ts` holds the handlers and all sharp work: dialogs, `font-list`, decode, composite, and encode. `paths.ts` holds the pure extension-lock helpers.
- **preload** (`src/preload/index.ts`): the typed `contextBridge` bridge, plus the non-IPC `getPathForFile` helper for drag-and-drop.
- **renderer** (`src/renderer/src/`): `main.ts` wires the UI to IPC. `editor.ts` holds the `Editor` class, a DOM overlay for move, rotate, resize, and in-place text editing.
- **shared** (`src/shared/ipc.ts`): `IpcChannelMap` is the contract, with exactly five channels: `list-fonts`, `open-image`, `save-image`, `get-frame-count`, `render-text-layer`. Adding a channel changes the spec contract.

Save pipeline, which spans all tiers:

1. Editor overlay positions are in display px, with `scale = min(areaW/imgW, 500/imgH, 1)`.
2. `renderFullResTextLayer()` draws the text on an offscreen canvas at source size (`source = display / scale`). Text is drawn with Skia in the renderer, never with sharp/Pango, so the preview matches the output.
3. The raw RGBA layer goes to `save-image` at `x:0, y:0`.
4. Main runs `compositeTextLayer()`: sharp `.rotate()` for EXIF, then `.composite()`, then encodes in the source format (JPEG at 90).

The live preview uses the same composite through `render-text-layer` and returns a PNG data URL of at most 1200px.

## Build gotchas

- `package.json` intentionally has **no** `"type": "module"`, because sandboxed preloads must be CJS. That is why the config is `electron.vite.config.mts`.
- The CSP lives in a meta tag in `src/renderer/index.html` (it allows `ws://localhost:*` for dev HMR and `data:`/`blob:` images).
