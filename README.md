# Truck Hour — website, mobile app (PWA), Windows desktop app (.exe)

Contact: truckhour@outlook.com
Channel: https://www.youtube.com/@TruckHour

## Website (mobile + desktop)
One responsive site: the Truck Hour artifact in Muse (`truck-hour`), plus the
self-contained copy in `app/` used by the PWA and the desktop app. It adapts
to phone and desktop widths — no separate mobile/desktop versions.

## Mobile app (PWA)
`app/manifest.webmanifest` + `app/sw.js` + `app/icons/icon-192.png` /
`icon-512.png` make it installable when `app/` is served over HTTPS:
open the site on the phone → browser Share/menu → **Add to Home Screen** /
**Install app**. Note: the Muse artifact card itself is not a public HTTPS
URL, so true PWA install needs `app/` hosted on a public HTTPS site
(e.g. Vercel/GitHub Pages) — that hosting step is not done yet.

## Windows desktop app (.exe)
Built 2026-12-10: `TruckHour-Windows.zip` (116 MB) contains a real
`TruckHour.exe` (PE32+ x86-64, Electron 33.4.11) with the full site inside.
Electron wrapper (`main.js`) around `app/`.

Run it:
- Unzip `TruckHour-win32-x64.zip`, open the folder, run `TruckHour.exe`.
- The .exe is **unsigned** (no code-signing certificate), so Windows
  SmartScreen may warn: *More info → Run anyway* — only if you got it from Ji.
- Keep `TruckHour.exe` together with the other files in its folder; it is a
  portable app folder, not a single-file installer.

Rebuild it:
```
npm install
npm run build:win
```
Output: `dist/TruckHour-win32-x64/TruckHour.exe`
