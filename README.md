# Yanjaa · Design Portfolio

Static site. No build step, no dependencies. Open `index.html` or serve the folder.

## Run locally
```
cd portfolio-site
python3 -m http.server 8000
# open http://localhost:8000
```
Opening files directly (file://) blocks some pages from loading their parts. Use a local server.

## Deploy (GitHub Pages)
1. Push this folder's contents to the repo root (or `/docs`).
2. Settings → Pages → Deploy from branch → `main` / root.
3. Keep `.nojekyll` so files starting with `.` (image-slot state) are served.

## Structure
- `index.html` redirects to `Portfolio Home.dc.html`
- `*.dc.html` each page is self-contained HTML. Markup sits inside `<x-dc>`, logic in `<script data-dc-script>`, rendered by `support.js`.
- `support.js` runtime that renders every `.dc.html`. Do not edit.
- `image-slot.js` + `.image-slots.state.json` drag-and-drop image slots and the images placed in them.
- `cas-map.html` interactive map embedded in the Climate Action Summit site.
- `assets/` all images, by project.

## Pages
- Portfolio Home, About, Resume
- UN OCHA: UN OCHA Website, Inside Yemen Case Study (+ Inside Yemen.html microsite), UN Social, Climate Action Summit 2019 (+ 2019 Site, Website), Pooled Funds Reports (CERF), CBPF Reports
- MNG Summit: 2026, Website 2026, 2024, 2022, Identity 2019, Newsletter
- Tuushin Hotel, Ger Direction Card
- Riact Identity 2018

## Editing
Styles are inline on each element. Change text and colors directly in the `.dc.html` markup. Filenames contain spaces; links use them as-is, so keep names unchanged when renaming.
