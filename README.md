# GreenTrack 360 – Smart Tree Plantation & Carbon Offset Monitoring System

A college-project web app: landing page, dashboard, plantation CRUD, site map, tree health, carbon calculator, reports, login/registration, roles and profile.
This is the exact website from the Claude artifact, split into separate files (HTML, CSS, JavaScript) and run with the Vite dev tool. It is plain JavaScript, not React.

## Required software
- Node.js 18 or newer (https://nodejs.org) – includes npm
- A modern browser (Chrome, Edge, Firefox, Safari)

## 1. Extract the ZIP
- Windows: right-click `GreenTrack360_Website.zip` → Extract All
- macOS/Linux: `unzip GreenTrack360_Website.zip`

Then open a terminal inside the extracted `GreenTrack360` folder.

## 2. Install dependencies
```
npm install
```

## 3. Run locally
```
npm run dev
```
Open http://localhost:5173 (it opens automatically).

## 4. Build the production version
```
npm run build
```
Output goes to `dist/`. Test it with `npm run preview`, or upload the `dist/` folder to any static host.

## Project structure
```
index.html        page markup (header, main container, footer)
src/styles.css    all styling (light/dark theme, responsive, print)
src/main.js       all application logic (views, charts, auth, storage)
public/favicon.svg
package.json, vite.config.js
```

## Demo logins
- Admin: admin@greentrack.demo / admin123
- User: user@greentrack.demo / user123

## Notes
- Data and accounts are stored in the browser's localStorage (per browser/device). The login is demo-only, not production security.
- Sample plantations are demonstration data, marked "Demo".
- Carbon figures are estimates from fixed species rates, not verified carbon credits.
- The map is a schematic plot by latitude/longitude, not real map tiles.
- CSV is available via Copy CSV / Show CSV in Reports; PDF via the browser's Print → Save as PDF (print styles included).
