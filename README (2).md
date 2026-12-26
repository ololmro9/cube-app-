# Solve the Rubik's Cube – web app

Files:
- index.html   the tutorial (your original page, plus install links)
- manifest.json  makes it installable
- sw.js        service worker, so it works offline after the first visit
- icon.svg     app icon

To run locally: `python3 -m http.server 8000` in this folder, then open http://localhost:8000
To host: upload the folder to any static host (GitHub Pages, Netlify, Vercel, Cloudflare Pages). It must be served over HTTPS for installation and offline mode.
