# Neon Highway Rush — publish package

This folder contains the V27 HTML game selected for the first release, plus the PWA files missing from the uploaded ZIP.

## Files
- `index.html` — game (original V27 HTML, renamed for web hosting)
- `manifest.webmanifest` — installable web-app metadata
- `sw.js` — service worker for the app shell/offline shell
- `icons/` — app icons
- `.nojekyll` — disables GitHub Pages Jekyll processing

## Publish with GitHub Pages
1. Create a new **public** repository named `neon-highway-rush`.
2. Upload all files and folders in this package to the repository root.
3. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to finish the deployment. The published site URL appears in Settings → Pages.

GitHub Pages websites are public. Do not upload passwords, private keys, personal information, or anything you do not want publicly accessible.

## Notes
- The game is still a web game. These files do not create an Android APK/AAB.
- HTTPS hosting is required for service-worker/PWA features.
- Test the published game on a desktop browser and an Android phone before sharing it widely.
