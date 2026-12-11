# 🗺️ CHENNAI EXPLORER

[![Live App](https://img.shields.io/badge/Live%20PWA-GitHub%20Pages-c7f34b?style=for-the-badge)](https://yeshwanthguru.github.io/CHENNAI-EXPLORER/)
[![Repository](https://img.shields.io/badge/GitHub-CHENNAI--EXPLORER-10141c?style=for-the-badge&logo=github)](https://github.com/yeshwanthguru/CHENNAI-EXPLORER)
[![Architecture](https://img.shields.io/badge/Stack-%240%20Keyless%20PWA-38bdf8?style=for-the-badge)](#zero-cost--keyless-architecture)
[![Offline](https://img.shields.io/badge/Offline-Service%20Worker%20%2B%202.5D-a855f7?style=for-the-badge)](#project-structure)

> **A zero-cost, self-contained Progressive Web App (PWA) built for Chennai daily commuters, newcomers, and tourists — combining 3D city views, transit corridors, fare transparency, on-device GPS alerts, and offline resilience without API keys or backend servers.**

**Live Web App:** [https://yeshwanthguru.github.io/CHENNAI-EXPLORER/](https://yeshwanthguru.github.io/CHENNAI-EXPLORER/)  
**GitHub Repository:** [https://github.com/yeshwanthguru/CHENNAI-EXPLORER](https://github.com/yeshwanthguru/CHENNAI-EXPLORER)

---

## ✨ Key Capabilities

* **A → B Routing, Fare Estimator & Flood Watch**
  * Calculates routes across **Car / Auto Rickshaw**, **Bicycle**, and **Walking** via OSRM with local route caching.
  * Estimates fares upfront for **TN Auto Meter** (₹50 base for the first 1.8 km, ₹25/km thereafter, and 1.5× night tariff between 10 PM and 5 AM), **CMRL Metro** (`₹10–₹50` slabs plus 20% NCMC/QR discount), and **MTC Bus tiers** (Ordinary, Express, Deluxe/Electric, and Electric AC).
  * Checks **SRTM route elevation**, warns about low-lying terrain, and lets users toggle flood-watch subways closed locally so routes flag potential waterlogging ahead.
* **Chennai Transit, IT Corridors & 500 m Walkability**
  * Renders **3D building massing** and a **Stylized 3D** visual mode centered on real Chennai landmarks.
  * Maps **CMRL Blue Line**, **Green Line**, **Yellow Line Phase 2** (*Poonamallee Bypass – Vadapalani*), **upcoming Phase 2 preview corridors**, and **Suburban Rail** lines.
  * Provides quick presets for **Kilambakkam (KCBT)**, **Chennai Airport**, and major IT hubs (**Tidel Park / Taramani**, **Perungudi**, **Thoraipakkam**, **Sholinganallur**, **Siruseri SIPCOT**, and **DLF IT Park Porur**), alongside **MTC bus corridors** (`21G`, `27B`, `102`, `M70`, `MAA1`, `18A`, `515K`).
  * Draws **500 m station walk rings**, displays station exit/transfer hints, and queries live nearby places (public toilets, drinking water, bus stops, hospitals, pharmacies, ATMs, filter coffee, South Indian tiffin, temples, and museums) via OSM Overpass.
* **Newcomer, Tourist & Commuter Tools**
  * **On-Device Mobile GPS & Get-Off Alert** — tracks live location locally with Balanced, Battery Saver, and High Accuracy modes, triggering vibration and spoken proximity alerts within 400 m of your destination.
  * **Weather, Rain & Bay of Bengal Telemetry** — displays live temperature, rainfall, 8-hour rain forecast bars, PM2.5/PM10 air quality, and coastal wave/sea temperature data via Open-Meteo.
  * **Bilingual EN / தமிழ் & Spoken Phrasebook** — switches labels between English and Tamil (`தமிழ்`) and speaks everyday Tamil phrases (`ta-IN`) via Web Speech synthesis.
  * **Trip Sharing, GPX Notebook & App Feedback** — shares destination links, saves frequent routes, records/imports/exports GPX tracks, opens a standalone offline 2.5D fallback map, and stores app bug reports or feature suggestions locally.

---

## 🧱 Zero-Cost & Keyless Architecture

Everything runs client-side with free, keyless public services and browser `localStorage` — no paid keys, cloud servers, or municipal complaint mediation:

* **Vector Tiles & 3D Rendering:** OpenFreeMap + MapLibre GL JS
* **Route Calculation:** OSRM
* **Weather, Rain, Air, Elevation & Marine:** Open-Meteo
* **Places, Transit POIs & Search:** OpenStreetMap Overpass & Nominatim
* **Satellite Raster Overlays:** NASA GIBS

---

## 📁 Repository Layout

```text
CHENNAI-EXPLORER/
├── index.html          # Main 3D / Stylized 3D PWA, routing, fares, GPS, weather & feedback
├── manifest.json       # PWA installation manifest
├── service-worker.js   # Offline app-shell caching
├── cumta-stops.json    # Bundled Chennai transit stop seed data
└── chennai-map.html    # Standalone zero-network 2.5D vector fallback map
```

---

## 🚀 Publishing on GitHub Pages

1. Ensure `https://github.com/yeshwanthguru/CHENNAI-EXPLORER` is set to **Public** under **Settings → General → Change repository visibility** (free GitHub Pages on personal accounts requires a public repository).
2. Upload `index.html`, `manifest.json`, `service-worker.js`, `cumta-stops.json`, and `chennai-map.html` to the repository root (`/`).
3. Go to **Settings → Pages**, select **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
4. Open [https://yeshwanthguru.github.io/CHENNAI-EXPLORER/](https://yeshwanthguru.github.io/CHENNAI-EXPLORER/) on desktop or mobile to test routes, fare slabs, transit overlays, Tamil voice phrases, and local GPS tracking.
