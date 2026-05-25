# WOD Tracker

A single-page CrossFit **WOD / lift / body** tracker that installs as an offline iOS PWA.

**Live app: https://scottlarson828-hash.github.io/wod-tracker/**

## Features

- **Benchmark WODs** — the classic Girls + Hero WODs, plus a full **WOD builder** (movement library, formats: For Time / AMRAP / Rounds For Time / EMOM / Chipper, rep schemes incl. rule-based ladders and death-by).
- **Lifts** — estimated 1RM via Epley (single reps count as the lifted weight).
- **Auto-PR detection** — separate Rx and Scaled buckets.
- **History** — sortable, filterable; per-entry notes.
- **Progress charts** — Rx and Scaled plotted as separate series.
- **Body tracking** — weight + optional body-fat %, with a true 7-day rolling-average trend line.
- **Light / dark theme**, kg + Australian spelling throughout.
- **Offline-first** — Chart.js is inlined, a service worker caches the app shell, and all data lives in **IndexedDB** (durable on iOS, with `navigator.storage.persist()`).
- **Export / Import** — full JSON backup of entries, custom WODs, movements, and body data.

## Install on iPhone

1. Open the live URL in **Safari** (required for a true standalone app).
2. **Share → Add to Home Screen → Add**.
3. Launch from the home screen — full-screen, icon'd, works with no connection.

> Do the first launch **online once** so the service worker can cache the app shell; after that it runs offline. Data is stored on-device.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app (Chart.js inlined, IndexedDB persistence) |
| `manifest.webmanifest` | Web app manifest |
| `sw.js` | Service worker — versioned app-shell cache |
| `icon-180.png` | Apple touch icon |
| `icon-192.png`, `icon-512.png` | Manifest icons |

## Deploying updates

```sh
cd wod-tracker
git add -A
git commit -m "Describe the change"
git push
```

When you change app behaviour, also bump `CACHE_VERSION` in `sw.js` (e.g. `wod-tracker-v2`). The `activate` handler deletes old caches, and navigations are network-first, so the next **online** launch always picks up the new build — no stale version.

Hosted on GitHub Pages from the `main` branch, root (`/`).
