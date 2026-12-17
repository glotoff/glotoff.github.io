# Hua Hin → Chiang Mai 3-Day Road Trip PWA

Static mobile Progressive Web App (Fri, Dec 18 – Sun, Dec 20, 2026) featuring:
- Auto-selected current day (based on Asia/Bangkok date) + Day 1 / 2 / 3 switcher
- Live GPS tracking (`navigator.geolocation.watchPosition`) + accuracy indicator & preview simulator
- Next Destination card with live road distance (`km`), drive time, and ETA via OSRM (with automatic offline Haversine fallback)
- Interactive Leaflet 1.9.4 map + one-tap Google Maps driving navigation
- Stop checklist (`localStorage`), core vs optional filters, family packing checklist, and hotel info
- Light (sunlight-readable) & dark mode toggle
- Offline-ready Service Worker (`sw.js`) & relative-path manifest (`manifest.webmanifest`) so it works on root or subpath GitHub Pages repos

## Files
- `index.html` — Complete app (HTML/CSS/JS)
- `manifest.webmanifest` — PWA manifest
- `sw.js` — Service worker (caches app shell, icons, Leaflet, and tiles)
- `.nojekyll` — Disables Jekyll processing on GitHub Pages
- `icons/` — `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon.png`

## Deploy to GitHub Pages (2 quick ways)

### Option A — Upload via Browser (no Git needed)
1. Open your GitHub Pages repository (e.g., `github.com/<username>/<repo>`).
2. Click **Add file → Upload files**.
3. Drag all unzipped contents (including `.nojekyll` and `icons/` folder) into the root of the repo (or a subfolder like `roadtrip/`).
4. Click **Commit changes**.
5. Check **Settings → Pages** → source set to `Deploy from a branch` (`main` / `/ (root)`).

### Option B — Push via Git CLI
```bash
git clone https://github.com/<username>/<repo>.git
cd <repo>
cp -r /path/to/unzipped/* .
cp /path/to/unzipped/.nojekyll .
git add .
git commit -m "Add Thailand road trip PWA"
git push
```

## Install on Android Chrome
1. Open your published HTTPS GitHub Pages URL in Chrome.
2. Tap **Install** on the in-app banner (or Chrome menu `⋮` → **Add to Home screen / Install app**).
3. Tap **📍 GPS** inside the app and allow location access.

## Notes
- First load needs internet to fetch Leaflet + map tiles into cache; afterward, daily plans, checklist, GPS coordinates, and offline ETA estimates work without signal.
- Live road routing uses the free public OSRM server (`router.project-osrm.org`) and automatically falls back to straight-line × 1.26 road factor if unavailable or offline.
- Call **Dhanabadee Ceramic Museum** (`+66 61 273 3344`) before driving in on Sunday.
