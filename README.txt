# Rural Population Manager

An offline-first population register designed for Android phones.

## Files
- `index.html`: the complete app.
- `manifest.webmanifest` and `sw.js`: PWA install/offline support.

## Quick test
Open `index.html` in Chrome. The app stores records in that browser on that device using local browser storage. You can add/edit/delete records, filter by village and age group, view reports, export CSV, and backup/restore JSON.

## Install as an app (PWA)
For Chrome's install option and service-worker offline caching, serve these files from an HTTPS website (or localhost). Open the HTTPS address in Chrome on Android, use the browser menu, then choose **Install app** or **Add to Home screen**. Open it once while online; after caching, the app shell works offline. Records remain on that device/browser.

## Important
This is a starter app, not a certified health-record system. It does not sync between phones or encrypt records. Protect the phone, use backups, and follow local privacy rules. CSV export is suitable for Excel. Do not rely on this as the only copy of important data.
