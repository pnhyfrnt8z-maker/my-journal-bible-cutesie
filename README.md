# My Journal Bible — PWA v35

This folder contains the PWA-ready build based on your uploaded `Journal_Bible_v34.html`.

## Files
- `index.html` — your v34 app, with PWA metadata and service-worker registration added.
- `manifest.webmanifest` — install name, display mode, theme and icons.
- `sw.js` — offline app-shell caching and offline navigation fallback.
- `icons/` — app icons.

## Publish with GitHub Pages
1. Create a new GitHub repository (for example, `my-journal-bible`).
2. Upload **all files and folders inside this folder** to the repository root. Do not upload only the ZIP.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Open the published HTTPS address once while online.
7. On Android Chrome: menu `⋮` → **Install app** or **Add to Home screen**.
   On iPhone Safari: Share → **Add to Home Screen**.

## Offline notes
- Open the published app once while online and allow the service worker to finish installing/caching.
- The HTML contains the embedded Bible data, so the main app shell can be opened offline after caching.
- Features that depend on external services, browser permissions, or remote content may still require internet.
- Keep using the app's own Backup & Restore feature before major updates or changing devices.
- GitHub Pages updates can take a short time to deploy. Reopen the app online after publishing an update.

## Important
This build preserves the existing v34 app source and its storage logic. The PWA service worker caches the app shell; it does not sync journal data to GitHub or upload private journal content.
