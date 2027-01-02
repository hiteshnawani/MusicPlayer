# Hitzzz Music Player V9.9 (PWA)

This package converts **Hitzzz Music Player V9.9** into a standalone Progressive Web App (PWA) ready for **GitHub Pages**.

## Files Included
- `index.html` — The V9.9 music player with PWA manifest metadata and service worker registration.
- `manifest.json` — Web app manifest using relative paths (`./`) so it works on both root domains and GitHub Pages project subpaths (`/MusicPlayer/`, etc.).
- `sw.js` — Service worker caching the app shell for fast reloads and offline app-shell launch.
- `icons/` — Standard and maskable PNG icons (`192x192`, `512x512`, and `180x180` Apple touch icon).

## How to Deploy on GitHub Pages
1. Extract the ZIP archive on your computer.
2. Upload the contents of the extracted folder (`index.html`, `manifest.json`, `sw.js`, and the `icons/` folder) to your GitHub repository (for example, your `MusicPlayer` repository).
3. In your GitHub repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select your branch (e.g., `main`) and `/ (root)`, and save.
5. Once published (`https://<your-username>.github.io/<repo-name>/`), open it over HTTPS in Chrome, Samsung Internet, or Safari and tap **Install app** or **Add to Home Screen**.
