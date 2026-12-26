# A4 Polaroid Board

A self-contained, browser-based **A4 Landscape (297 × 210 mm)** Polaroid collage editor with 8 independently editable frames in a 4 × 2 grid, inline handwritten captions, live image positioning, and print-ready exports.

Built by **Piyush Raval** ([@piyushh4881](https://github.com/piyushh4881))

---

## Features

- **Exact A4 Landscape Canvas:** Maintains a 297 × 210 mm (`1.414:1`) aspect ratio centered in the workspace with a customizable board background.
- **8 Independent Polaroid Frames (4 × 2 Grid):** Equal spacing, consistent margins, and white Polaroid borders with dedicated caption space underneath each photo.
- **Image Management:**
  - Drag and drop photos directly onto any frame (JPG, JPEG, PNG, WebP).
  - Click an empty frame to upload, or use **Upload Multiple** to populate all 8 frames at once.
  - Replace or remove individual images without affecting the frame.
- **Image Positioning:**
  - Drag directly inside a frame to pan.
  - Adjust Zoom (`100%–300%`), Horizontal (`X`), and Vertical (`Y`) offsets via the sidebar, or reset positioning with one click.
- **Handwritten Caption Editor:**
  - Click beneath any photo to type multiline captions inline.
  - Google Fonts support: `Caveat` (default), `Patrick Hand`, `Kalam`, `Shadows Into Light`, and `Inter`.
  - Customize font family, size, color, alignment, line height, bold, italic, and vertical offset per frame.
  - **Apply Font & Size to All 8** for uniform board typography.
- **State Persistence:** Built-in Undo/Redo stack and automatic `localStorage` saving/restoration.
- **Export & Print System:**
  - **A4 PDF:** High-resolution (`scale: 3`) capture placed at exact `297 × 210 mm` landscape dimensions via `jsPDF`.
  - **PNG / JPG:** High-resolution raster exports via `html2canvas`.
  - **Print:** Uses `@page { size: A4 landscape; margin: 0; }` and `@media print` to hide all toolbars, sidebars, and footer credits.

---

## Quick Start

1. Save the HTML code as `polaroid-board.html` (or `index.html`).
2. Double-click the file to open it in any modern browser (Chrome, Edge, Brave, Firefox, or Safari).
3. An internet connection is only required on first load to fetch Google Fonts, Tailwind CSS, `html2canvas`, and `jsPDF` from CDNs. No backend, account, or build step is needed.

---

## Printing Without Extra Text

The app hides its own toolbar, sidebar, and credit footer automatically during printing. If your browser still prints the page title, file path, or date at the top/bottom:

1. In the Print dialog, click **More settings**.
2. Uncheck **Headers and footers**.
3. Set **Layout** to **Landscape** and **Paper size** to **A4**.

---

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** (single self-contained file)
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [Google Fonts](https://fonts.google.com/) (`Caveat`, `Patrick Hand`, `Kalam`, `Shadows Into Light`, `Inter`)
- [html2canvas](https://html2canvas.hertzen.com/)
- [jsPDF](https://github.com/parallax/jsPDF)

---

## Author

**Piyush Raval** — [@piyushh4881](https://github.com/piyushh4881)
