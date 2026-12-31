# Prasad Free Clipping Studio

Long videos in. Shorts that hit.

A free video clipping studio website built by Prasad.

# FREE Cliping NO Ads, NO Need Subscribescion, Just login and uplod video or video link.

## Live Demo
https://prasad-clipping-studio-11oc4i.freebuff.site/studio

## Features
- Upload a video, pick a clip of up to 60 seconds and export it as 720 x 1280 (9:16)
- Add your own on-screen hook (72 characters), choose an accent colour, toggle the watermark
- Exports MP4 or WebM, depending on the browser
- YouTube links can be previewed and saved with start and end times (no video export)
- Other links are saved as clip cards
- Saved shorts are kept in your browser (IndexedDB), separately for each account
- Sign-in with Freebuff

## Technologies
- HTML, CSS, JavaScript (no frontend framework)
- Canvas API and MediaRecorder for export
- Cloudflare Workers (`src/worker.js`), Wrangler, esbuild
- `@freebuff/auth` for sign-in

## Project structure
```
public/            home page, login page, styles, scripts, images
src/worker.js      server: protects /studio, provides /api/me
src/studio.html    studio page (served only after sign-in)
scripts/build.mjs  bundles the worker into build/
wrangler.jsonc     local Cloudflare config
```

## Run locally
Needs a current Node.js LTS version.

```bash
npm ci
npm run dev
``
Open http://127.0.0.1:8787. Sign-in needs internet access to freebuff.com and the client settings in `wrangler.jsonc`.

## Limitations
- Video is centre-cropped to 9:16, with no face or subject tracking
- Captions are typed by hand, not generated from speech
- Export runs in real time, so keep the tab in front
- Saved shorts do not sync between devices

## Screenshots
<img width="1723" height="906" alt="Screenshot 2026-12-20 130515" src="https://github.com/user-attachments/assets/bc529ed0-8d45-4f49-9029-04d6a7149117" />
see

<img width="1867" height="897" alt="Screenshot 2026-12-20 130536" src="https://github.com/user-attachments/assets/2f9da925-bf69-469c-96ce-856c21e8ea8e" />

<img width="1696" height="861" alt="Screenshot 2026-12-20 130721" src="https://github.com/user-attachments/assets/4a690f49-14ad-4f88-bb45-b719d4b700a8" />

<img width="1526" height="890" alt="Screenshot 2026-12-20 130655" src="https://github.com/user-attachments/assets/3d7587d5-14ec-433d-87fa-8d10c3696f16" />

## License
MIT. See [LICENSE](LICENSE).

## Developer
Designed and developed by Prasad Vijay Tambekar.
