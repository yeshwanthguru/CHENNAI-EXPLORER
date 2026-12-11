# Explore Chennai

A lightweight, zero-backend Progressive Web App (PWA) for Chennai commuters, newcomers, and tourists.

## Included Files
- `index.html` — 3D / Stylized 3D Chennai map, A→B routing (OSRM), 2026 TN Auto & CMRL/MTC fare estimator, local mobile GPS & get-off proximity alerts, live weather/rain/air/marine data (Open-Meteo), IT corridor & KCBT presets, Tamil phrasebook with speech synthesis, and developer app feedback log.
- `manifest.json` — PWA web app manifest.
- `service-worker.js` — Offline app-shell cache.
- `cumta-stops.json` — Bundled Chennai transit stop seed data.
- `chennai-map.html` — Standalone zero-network 2.5D vector fallback map.

## Upload to GitHub & Enable GitHub Pages
1. Create a new repository on GitHub (e.g. `explore-chennai`).
2. Upload all files from this package to the repository root (`index.html`, `manifest.json`, `service-worker.js`, `cumta-stops.json`, `chennai-map.html`).
3. Go to **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. Open your published `https://<username>.github.io/<repo-name>/` URL on desktop or mobile to test live GPS, offline caching, and all map features.
