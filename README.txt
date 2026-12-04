RIPPERDOC — NIGHT SHIFT

CONTENTS
- index.html: the game
- manifest.webmanifest: install metadata for supported browsers
- sw.js: app-shell service worker cache
- icon.svg: app icon

RUN ON A COMPUTER
Open index.html in a modern browser with an internet connection. If the browser blocks module imports from a local file, serve this folder from a local web server (for example VS Code Live Server).

INSTALL ON IPHONE (RECOMMENDED)
1. Upload the entire ripperdoc_app folder to a static HTTPS host such as GitHub Pages, Netlify, or Cloudflare Pages. Do not upload only index.html; keep all four files together.
2. Open the hosted HTTPS address in Safari on your iPhone.
3. Tap Share (the square with the upward arrow).
4. Choose Add to Home Screen.
5. Name it RIPPERDOC and tap Add.
6. Launch it from the new Home Screen icon. On first launch, allow the page to finish loading while online.

NOTES
- Three.js is loaded from jsDelivr, so an internet connection is required to load the 3D engine. The app shell is cached, but this build is not a fully offline game.
- Background music is synthesized by the app with Web Audio; tap SOUND: OFF once to enable it. iPhone requires a user gesture before audio can start.
- Campaign saves use this browser's local storage. Clearing Safari website data can erase them. The three paths are saved independently on the same device/browser.
- This is a playable early game build with a procedural 3D clinic, animated menu environment, Career/Sandbox entry, three separate campaign profiles, patient queue, surgical sequence, stock/vendor, clinic upgrades, local saves and responsive touch UI. It is not a finished commercial-grade 3D production: character animation, voice acting, authored story chapters, external 3D character assets and deep branching endings are not included yet.
