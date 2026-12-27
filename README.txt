PrepPilot PWA — NEET-PG / INI-CET Manager

INSTALL ON ANDROID
1. Upload/extract the entire folder to an HTTPS static host (for example, a static website host). PWA installation requires HTTPS (or localhost).
2. Open the deployed site in Google Chrome on Android.
3. Use Chrome menu ⋮ > Install app (or Add to Home screen, depending on Chrome version).
4. Launch PrepPilot from its new home-screen icon.

DATA COMPATIBILITY
- This build deliberately preserves Version 1's localStorage key: preppilot_v1.
- Existing Version 1 data in the same browser origin/profile will be read by this version without a migration.
- If the deployed URL/origin differs from where Version 1 data was stored, browser storage is separate. In that case, use Review > Export backup in V1 and Review > Import backup in this PWA.
- Do not clear Chrome site data before exporting a backup.
- Export backups regularly. Local data is not synced or encrypted.

OFFLINE
- The service worker caches the app shell and same-origin resources after the first successful visit.
- Open the app online once before relying on offline access.
- Updates may require closing and reopening the app after the service worker refreshes.

PACKAGE CONTENTS
- index.html — PrepPilot app
- manifest.webmanifest — PWA identity and install settings
- sw.js — offline caching
- icons/ — app icons
