# ImageRoom

A browser-native image & PDF toolkit. Everything runs client-side — no backend, no uploads, no API keys. Open `imageroom.html` in a browser and go.

## Live Link

🚀 **Try ImageRoom live:** https://imagebook-xuig.onrender.com

## Tools

| # | Tool | What it does |
|---|------|---------------|
| 01 | **Generate** | Text-to-image via Pollinations.ai (no key required) |
| 02 | **Enhance** | Brightness, contrast, saturation, and a sharpen convolution, rendered live on canvas |
| 03 | **Crop** | Drag-to-select cropping with fixed aspect-ratio presets (Cropper.js) |
| 04 | **Resize** | Scale to exact dimensions, with optional locked aspect ratio |
| 05 | **Compress** | Re-encode as JPEG/WebP at a chosen quality to shrink file size |
| 06 | **Remove BG** | Client-side background removal via `@imgly/background-removal` (downloads a ~40MB model on first run) |
| 07 | **Vectorize** | Raster-to-SVG tracing with ImageTracer.js |
| 08 | **PDF Merge** | Combine multiple PDFs, reorder before merging, via pdf-lib |
| 09 | **Short URL** | Generates a short code for a URL — mapping is stored in this browser only, not a real redirect service |
| 10 | **QR Code** | Encode text/URLs into a scannable QR code (qrcodejs) |
| 11 | **History** | A local, cached log of actions across every tool above (see below) |

## History (local cache)

Every successful action — a generated image, an exported crop, a merged PDF, a shortened link, a generated QR code, etc. — is logged to the **History** tab. Each entry stores a small thumbnail (where applicable), the tool used, a short label, a few details, and a timestamp.

- Cached in `localStorage` under the key `imageroom_history`, capped at the 60 most recent entries.
- Persists across reloads and browser restarts, but stays on this device — nothing is sent anywhere.
- Entries can be removed individually, or cleared all at once from the History tab.

## Theming

A single "seed color" (top-right swatch) drives a full Material 3-style dynamic color scheme — primary, secondary, tertiary, and surface tones — computed in HSL and applied as CSS custom properties. Works in both light and dark mode (toggle via the 🌓 button). Theme, seed color, short-URL mappings, and action history are all persisted in `localStorage`.

## Tech stack

- Vanilla HTML/CSS/JS, no build step
- [Cropper.js](https://github.com/fengyuanchen/cropperjs) — cropping
- [pdf-lib](https://pdf-lib.js.org/) — PDF merging
- [ImageTracer.js](https://github.com/jankovicsandras/imagetracerjs) — vectorization
- [qrcodejs](https://github.com/davidshimjs/qrcodejs) — QR codes
- [@imgly/background-removal](https://github.com/imgly/background-removal-js) — background removal
- [Pollinations.ai](https://pollinations.ai/) — image generation

## Privacy

All image/PDF processing happens locally in the browser. The only network calls are to the Pollinations.ai image-generation endpoint (tool 01) and to fetch the background-removal model on first use (tool 06) — everything else never leaves the page.
