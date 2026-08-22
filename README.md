# 📘 ImageBook

> A fast, browser-native toolkit for everyday image and PDF processing. 

ImageBook is a lightweight, single-file web application that brings a suite of powerful editing tools directly to your browser. Built with **Material Design 3 (M3)** principles, it features a responsive layout, a dynamic Light/Dark mode, and a vibrant Cyan theme. 

Crucially, **almost all processing happens 100% locally on your device**. No files are ever uploaded to a backend server, ensuring complete privacy and blazing-fast performance.

---

## ✨ Features

ImageBook packs 8 distinct tools into a single, unified interface:

### 🖼️ Image Tools
*   **AI Image Generator:** A text-to-image engine featuring a custom "Art Style" injector (Painted Anime, Cinematic, Cyberpunk, etc.). Powered by the open `pollinations.ai` endpoint.
*   **Enhance:** Apply live matrix convolutions and CSS filters to adjust Brightness, Contrast, Saturation, and Sharpening on an HTML5 Canvas.
*   **Crop:** Visually frame and crop images with freeform or locked aspect ratios (1:1, 16:9, 4:3, etc.).
*   **Resize:** Scale images to exact pixel dimensions with an aspect-ratio lock to prevent distortion.
*   **Compress:** Re-encode images into lightweight JPEGs or WebPs with an adjustable quality slider to drastically shrink file sizes.
*   **Remove Background:** Runs a machine-learning segmentation model *entirely in your browser* to cleanly strip backgrounds from subjects.
*   **Vectorize:** Trace raster graphics (PNG/JPG) and convert them into infinitely scalable, detailed SVG paths.

### 📄 PDF Tools
*   **PDF Merger:** Drag, drop, rearrange, and seamlessly combine multiple PDF documents into a single file.

---

## 🎨 UI/UX Highlights

*   **Material Design 3:** Features modern M3 components including pill-shaped buttons, outlined input fields, and rich interactive states.
*   **Light & Dark Mode:** A toggleable theme that saves your preference locally (`localStorage`) for your next visit.
*   **Fully Responsive:** The application gracefully degrades from a desktop sidebar layout to a swipeable top-navigation bar on mobile devices, ensuring usability on screens of all sizes.

---

## 🚀 Getting Started

ImageBook requires **zero build steps, zero dependencies, and zero backend infrastructure**. 

1. **Clone or Download** this repository.
2. Open `index.html` in any modern web browser (Chrome, Firefox, Edge, Safari).
3. Start editing!

---

## 🛠️ Tech Stack & Libraries

This project is built using standard HTML, CSS, and Vanilla JavaScript. It leverages the following open-source libraries via CDN:

*   **[Cropper.js](https://fengyuanchen.github.io/cropperjs/)** – For robust image cropping.
*   **[PDF-lib](https://pdf-lib.js.org/)** – For reading, modifying, and merging PDF arrays locally.
*   **[ImageTracer.js](https://github.com/jankovicsandras/imagetracerjs)** – For raster-to-SVG vectorization.
*   **[@imgly/background-removal](https://github.com/imgly/background-removal-js)** – For client-side AI background segmentation via WebAssembly/ONNX.
*   **[Pollinations.ai](https://pollinations.ai/)** – For the open API text-to-image generation.

---

## 🔒 Privacy & Security

With the exception of the **AI Image Generator** (which sends your text prompt to Pollinations.ai to generate the image), **no user data ever leaves your device**. 

Enhancing, cropping, resizing, compressing, background removal, vectorizing, and PDF merging are all executed locally in your browser's memory using Canvas APIs, WebAssembly, and ArrayBuffers.
