# Vintage Photobooth

A single-page photobooth: vintage film filters, maroon curtains, draggable stickers,
4 photos with a 5-second timer, 4 strip formats and a printable A4 sheet.

## Run locally
Camera access needs HTTPS or localhost:

    python3 -m http.server 8000

then open http://localhost:8000

## Deploy on GitHub Pages
1. Push these files to a repo.
2. Settings → Pages → Deploy from a branch → `main` / root.
3. Open the `https://<user>.github.io/<repo>/` link.

No build step or dependencies (Google Fonts load from the web).
