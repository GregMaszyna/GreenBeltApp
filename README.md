# DC Time Study v1.3 — Garment Detrashing App

Mobile-first Progressive Web App (PWA) for the Six Sigma Green Belt Measure phase.
Zero external dependencies (works offline and behind corporate firewalls).

## Changes in v1.3
- Replaced **Complexity Class** dropdown with a manual numeric **Department** input (preserves leading zeros like `042`).
- Updated CSV export column header to `Department` and log entries to display `Dept <number>`.

## Deploy to GitHub Pages
1. Upload all files inside this package (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `.nojekyll`) directly into the root of your repository (replacing older files).
2. Wait ~60 seconds for GitHub Pages to rebuild.
3. Hard-refresh the page until the top bar displays **DC TIME STUDY v1.3**.
