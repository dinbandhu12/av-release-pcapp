# Build & Release Guide

How to build the **AVDOWNLOAD** desktop app and publish a new release.

## Project layout

- **Website** — landing page at `/` with the "Download for Windows" button.
- **Web tool** — the video extractor at `/app`.
- **Desktop app** — Electron wrapper that runs the Next.js server locally.

## Prerequisites

- Node.js 18+
- Run once: `npm install`

## Common commands

| Command | What it does |
|---------|--------------|
| `npm run dev` | Run the website + web tool in the browser (`http://localhost:3000`) |
| `npm run app:preview` | Build and launch the desktop app locally to test it |
| `npm run dist` | Build the Windows installer → `dist/AVDOWNLOAD-Setup.exe` |

## Build the installer

```bash
npm run dist
```

Output:

```
dist/AVDOWNLOAD-Setup.exe   (~97 MB)
```

> The `dist/` folder is git-ignored, so the installer never gets committed to this repo.

## Publish a release

The installer is **not** stored in this repo. It lives in a separate
releases repo: **`av-release`**.

1. Go to the `av-release` repo → **Releases** → **Draft a new release**.
2. Pick a tag (e.g. `v1.0.0`).
3. Upload `dist/AVDOWNLOAD-Setup.exe` as a release asset.
4. Publish.
5. Copy the asset download URL, e.g.

   ```
   https://github.com/<you>/av-release/releases/download/v1.0.0/AVDOWNLOAD-Setup.exe
   ```

6. Update the download link in `src/pages/index.jsx` (`INSTALLER_FILE` /
   button `href`) to point at that URL.

## Branding the app icon (optional)

The app currently uses the default Electron icon. To use your own:

1. Create a **256×256** (or larger) icon named `build/icon.ico`.
2. Run `npm run dist` again — electron-builder auto-detects it.
