# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Duix.Avatar is an Electron + Vue 3 desktop client (Windows/Ubuntu) for a self-hosted AI avatar pipeline: it drives face-cloning video synthesis and voice cloning/TTS by talking directly, over HTTP on `127.0.0.1`, to two local Docker services — `guiji2025/duix.avatar` (face2face video synthesis, `src/main/api/f2f.js`) and `guiji2025/fish-speech-ziming` (TTS/voice cloning, `src/main/api/tts.js`). A third service, `guiji2025/fun-asr`, is a backend dependency of the TTS service (consumed over WebSocket server-side) — the desktop client never calls it directly. The client itself has no ML code — it's a UI + orchestration layer around those services plus a local SQLite job store. Server-side deployment lives in `/deploy` (docker-compose files); this repo is the desktop client.

## Commands

- `npm run dev` — electron-vite dev server with HMR (main + preload + renderer)
- `npm start` — preview a built app (`electron-vite preview`)
- `npm run build` — production build (`electron-vite build`)
- `npm run build:win` / `npm run build:linux` — build + package with electron-builder (uses `electron-builder.yml`)
- `npm run lint` — ESLint with `--fix` over `.js,.jsx,.cjs,.mjs,.ts,.tsx,.cts,.mts`
- `npm run format` — Prettier write over the whole repo

There is no test suite/runner configured in this repo.

In dev mode (`NODE_ENV=development`), API base URLs point at `http://192.168.4.204:...` instead of `127.0.0.1` (see `src/main/config/config.js`), and `src/main/service/video.js` short-circuits video synthesis to hardcoded `test.wav`/`test.mp4` params — this is a hardcoded dev/debug path, not an env-var toggle.

## Architecture

Standard `electron-vite` three-target layout: `src/main` (Node/Electron main process), `src/preload` (context bridge), `src/renderer` (Vue 3 app). Path alias `@renderer` → `src/renderer/src` (see `electron.vite.config.mjs` / `jsconfig.json`).

### Two parallel IPC systems (don't confuse them)

1. **`src/main/handlers/*`** (`app.js`, `file.js`) — generic OS/window operations (minimize/maximize/close, file pickers, opening the log folder). Each handler module exports `{ name, ...methods }`; `registerWebHandles()` (`src/main/handlers/index.js`) registers every method as `ipcMain.handle('${name}.${method}', ...)`, and `exposeWebHandles()` mirrors the same shape onto `window.client.<name>.<method>()` via preload (`src/preload/index.js`). Renderer consumes these through `src/renderer/src/client/index.js` (`Client.file.selectVideo()`, `Client.app.minimize()`, etc.) — **not** `window.electron.ipcRenderer` directly. This is a static registry, not auto-discovered: `handlers/index.js` imports each module and lists it in a fixed `handles = [file, app]` array, so a new handler module must be imported and added there or it stays unregistered.

2. **`src/main/service/*`** (`video.js`, `model.js`, `context.js`, `voice.js`) — business/domain logic. Each module manually registers its own `ipcMain.handle('<domain>/<action>', ...)` channels in an `init()` function; `registerHandler()` (`src/main/service/index.js`) calls all the `init()`s at startup. Renderer calls these directly via `window.electron.ipcRenderer.invoke('video/page', ...)` in `src/renderer/src/api/index.js` — there is no client wrapper for this half.

When adding a new domain feature (new business capability), follow pattern 2: add a `dao` module, a `service/<domain>.js` with an `init()` registering `ipcMain.handle`, wire it into `service/index.js`, and add a thin invoke wrapper in `renderer/src/api/index.js`. Use pattern 1 (`handlers/`) only for generic app/OS-level operations exposed uniformly to the whole renderer.

### Main-process layering

Renderer IPC calls land in `service/` (business logic), which fans out to both `api/` (HTTP calls to the local Docker services via axios, `src/main/api/request.js` is the shared instance) and `dao/` (raw SQL against `better-sqlite3`); `dao/` in turn calls `db/` (`connect()` singleton + `sql.js`, an ordered array of `{version, script}` migrations run once at startup by `initDB()`/`updateDB()` in `src/main/db/index.js`, tracked via a `context` table `db_version` key). Nothing in `api/` calls back into `service/` — keep that direction one-way. New schema changes are added as a new versioned entry appended to `src/main/db/sql.js`, never by editing an existing version's script.

Raw SQL in `dao/*` is built with string interpolation for some clauses (e.g. `LIKE '%${name}%'` in `dao/video.js` and `dao/f2f-model.js`) — that `name` value is unsanitized text typed into a renderer search box (`videoPage`/`modelPage`), so it can break or alter the query (e.g. a literal `'` in the search term); treat this as a bug to fix with parameterized `?` placeholders when touching these queries, not as safe-by-origin.

`connect()` wraps `better-sqlite3`'s `prepare().run/get/all` to auto-log every query via `electron-log` (`src/main/logger.js`); pass `{ silent: true }` as the trailing arg to suppress logging for hot-path/polling queries (see `dao/video.js`).

### Async job pattern (video synthesis)

Video synthesis is fire-and-forget + polled, not awaited end-to-end:
- `service/video.js: makeVideo()` flips a row to `status: 'waiting'` and returns immediately.
- `interval/interval.js` (started once from `src/main/index.js`) kicks off `loopPending()`, a self-rescheduling `setTimeout` loop (not `setInterval`) that: picks the next `waiting` job and submits it to the face2face API (`synthesisNext`/`synthesisVideo`), or polls the `pending` job's remote status via `api/f2f.js: getVideoStatus()` and updates the DB row (`pending` → `success`/`failed`), then reschedules itself after 2s. Note `synthesisNext()`/`synthesisVideo()` are fired without being awaited before the next `setTimeout` is scheduled, so a slow submission can overlap with the following tick — using `setTimeout` avoids compounding a slow *poll*, but doesn't by itself serialize submission.
- In dev mode (`NODE_ENV=development`), `service/model.js: addModel()` also has its own hardcoded fixture: it trains against `origin_audio/test.wav` instead of the audio actually extracted from the selected model video, so local runs don't validate against real input.
- Voice/TTS is a separate, synchronous shape, not an analogous polling job: `service/voice.js: train()` and `makeAudio()` are `await`ed end-to-end (no status field or polling loop for voice), and `service/model.js: addModel()` waits on `trainVoice()` to finish before inserting the model.

### Renderer

Vue 3 + `vue-router` (hash history) + Pinia stores (`src/renderer/src/stores/`) + `vue-i18n` (English/Chinese, `src/renderer/src/i18n/`, locale sourced from the Pinia `home` store). UI kit is TDesign (`tdesign-vue-next`). Main views live under `src/renderer/src/views/` (`home`, `video-edit`, `account`); `src/renderer/src/components/model-create/` holds the multi-step avatar-model creation modal flow.

`webSecurity` and `contextIsolation` are both disabled in the `BrowserWindow` (`src/main/index.js`), but for different reasons — don't conflate them. `webSecurity: false` is what permits `file://` media and local-server access. `contextIsolation` is unrelated to that; `src/preload/index.js` already branches on `process.contextIsolated` and would expose `window.electron`/`window.client` via `contextBridge` either way, so it could in principle be re-enabled independently. Both are deliberate existing choices for this offline desktop app — don't "fix" either as an incidental hardening pass, but evaluate them separately if asked to.

### Assets on disk

Model videos, TTS output, and voice-training data are *not* stored in the app — they live in a fixed external directory tree defined in `src/main/config/config.js` (`assetPath`): `D:\duix_avatar_data\...` on Windows, `~/duix_avatar_data/...` on Linux/Ubuntu. This must match the volume paths the Docker services (`docker-compose*.yml` in `/deploy`) are configured to read/write.
