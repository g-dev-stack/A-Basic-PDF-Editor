<div align="center">
<!-- Warm Minimalist Header matching A Basic PDF Editor UI -->
<br>
<h1>
  <img src="./assets/logo-header.svg" alt="A Basic PDF Editor" height="68">
</h1>
<p>
  <strong>Private, browser-based PDF toolkit to merge, split, crop, stamp, sign, add text, convert images, and scrub standard metadata—no uploads, no accounts, no paywalls, and no ads.</strong>
</p>
<!-- Status Badges matching the app's pill aesthetic -->
<p>
  <img src="https://img.shields.io/badge/Local_Processing-No_Uploads-d9e8dc?style=for-the-badge&labelColor=e8f2ea&color=2d5a3c" alt="Local Processing No Uploads">
  <img src="https://img.shields.io/badge/Zero_Telemetry-RAM_Only-dce5ef?style=for-the-badge&labelColor=edf2f7&color=3f5b78" alt="Zero Telemetry RAM Only">
  <img src="https://img.shields.io/badge/HTML_App-No_Install-eceae4?style=for-the-badge&labelColor=f5f4f0&color=4a4843" alt="HTML App No Install">
</p>
<br>
<!-- Primary Action Button matching A Basic PDF Editor's crimson accent CTA -->
<a href="./A_Basic_PDF_Editor">
  <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Download_PDFLite-f03737?style=for-the-badge&logoColor=white" alt="Download A Basic PDF Editor" height="42">
</a>
<p>
  <sub><em>(If clicking opens the code view on GitHub, click the <strong>Download raw file</strong> button on the right side to save it.)</em></sub>
</p>
<br>
</div>

---

## Features at a Glance

### 1. Merge &amp; Organize PDFs

<p align="center">
  <img src="./assets/image_1.png" alt="A Basic PDF Editor Merge and Organize Interface" width="100%">
</p>

* **Combine PDFs &amp; Images:** Drop multiple `.pdf`, `.jpg`, `.png`, or `.webp` files into one visual grid. Drag and drop cards—or use the `←` / `→` arrow buttons (handy on touchscreens)—to reorder pages.
* **Quick Page Controls:** Rotate individual pages `90°` left/right, duplicate, delete, sort `A–Z`, reset rotations, and step back/forward with a 30-step **Undo / Redo** stack (`Ctrl+Z` / `Ctrl+Shift+Z`).
* **Smart Image Handling:** Choose `Fit to Image`, `A4`, or `US Letter` sizing for image cards, with automatic EXIF orientation normalization for rotated phone JPEGs.

<br>

### 2. Visual Vector Cropper

<p align="center">
  <img src="./assets/image_2.png" alt="A Basic PDF Editor Visual Vector Cropper Interface" width="100%">
</p>

* **Interactive 8-Handle Crop Box:** Drag any edge or corner directly on the page preview to trim margins, headers, or footers.
* **Aspect Ratio Locks &amp; Page Scope:** Lock to `Freeform`, `A4`, `Letter`, `1:1`, or `16:9`, and apply the crop to the current page, all pages, odd pages, or even pages.
* **True Vector Cropping:** Adjusts PDF `CropBox` and `MediaBox` coordinates in vector points (accounting for page rotation) without rasterizing text.

<br>

### 3. Watermark &amp; Page Numbers (Stamp)

<p align="center">
  <img src="./assets/image_3.png" alt="A Basic PDF Editor Stamp Watermark and Page Numbers Interface" width="100%">
</p>

* **Vector Watermarks:** Add centered or tiled-grid text watermarks with live canvas preview—customize text, font size (`14–110pt`), opacity (`5–90%`), rotation angle (`-90°` to `90°`), color, and page scope (All, Odd, Even, First Only, Skip First).
* **Customizable Page Numbers:** Choose format (`1`, `Page 1`, `1 / N`, `Page 1 of N`), position (6 top/bottom corners &amp; center options), font size, start number, color, and an optional **Skip cover page** toggle.

---

## Get Started

There is nothing to install and no sign-up required. Every PDF is processed inside your web browser using your own computer's RAM.

1. **Download `A_Basic_PDF_Editor.html`** using the button above.
2. **Double-click the file** to open it in Chrome, Edge, Safari, or Firefox.
3. **Optional — 100% Air-Gapped / Offline Use:** `A_Basic_PDF_Editor.html` loads local library files first, and falls back to pinned **jsDelivr** CDN scripts (`pdf-lib`, `PDF.js`, `JSZip`) automatically when internet is available and local copies aren't present. Your PDF files are **never** uploaded anywhere (`connect-src 'none'`). To run with zero internet and zero CDN requests, place these 4 files in the same folder as `A_Basic_PDF_Editor.html`:
   * `pdf-lib.min.js` (`pdf-lib@1.17.1`)
   * `pdf.min.js` (`pdfjs-dist@3.11.174` legacy UMD build)
   * `pdf.worker.min.js` (`pdfjs-dist@3.11.174` legacy worker)
   * `jszip.min.js` (`jszip@3.10.2`)

> **Recommended Soft Limits:** For smooth browser-RAM performance, A Basci PDF Editor suggests up to **50 MB per file**, **10 files per batch**, and **100 MB total**. You can still proceed beyond these limits—a clear warning prompt lets you confirm before loading.

---

## What You Can Do

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Privacy &amp; Architecture</h4>
      <ul>
        <li><strong>No Uploads (<code>connect-src 'none'</code>):</strong> Browser CSP blocks all file uploads, API calls, and telemetry.</li>
        <li><strong>Zero Storage:</strong> No cookies, no <code>localStorage</code>, no accounts, and no analytics—everything stays in volatile RAM.</li>
        <li><strong>Explicit Cleanup:</strong> Clicking <strong>Clear</strong> revokes all object URLs and calls <code>destroy()</code> on internal <code>PDF.js</code> caches.</li>
        <li><strong>Static Background:</strong> Zero idle background animations for lower CPU/GPU and battery usage.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Included PDF Tools</h4>
      <ul>
        <li><strong>Split &amp; Extract:</strong> Click thumbnails or type ranges (e.g. <code>1-3, 5, 8-6</code>) to extract into one PDF, split comma ranges into a ZIP, or burst every <em>N</em> pages.</li>
        <li><strong>Sign (Visual):</strong> Draw, type, or upload a PNG/JPG signature, drag &amp; resize it onto the page, and optionally add a date below it.</li>
        <li><strong>Insert Text:</strong> Add multi-line vector text with font size (<code>6–144pt</code>) and color, draggable directly on the page preview.</li>
        <li><strong>Convert &amp; Metadata:</strong> Convert Images ↔ PDF (<code>72 / 150 / 300 DPI</code>, PNG/JPEG) and inspect, edit, or scrub standard PDF metadata &amp; XMP XML streams.</li>
      </ul>
    </td>
  </tr>
</table>

* **Keyboard Shortcuts:** `Ctrl+Z` / `Ctrl+Shift+Z` (undo/redo in Merge), `←` / `→` (step pages in Crop, Stamp, Sign &amp; Text), `Esc` (close modals).
* **Light &amp; Dark Themes:** Warm daylight palette and obsidian dark mode.

---

## Supported Tools &amp; Details

| Tab | Supported Options &amp; Details | Notes |
| :--- | :--- | :--- |
| **Merge** | PDF, JPG, PNG, WebP · Drag or arrow reorder · Rotate · Duplicate · Delete · Sort `A–Z` · Undo/Redo (30 steps) | EXIF phone rotation normalized automatically. |
| **Split** | Synced thumbnail grid &amp; range input · Odd/Even/All/Clear · Extract to 1 PDF, Split ZIP, or Burst every *N* pages | Multi-file outputs packaged as `.zip`. |
| **Crop** | 8-handle visual crop box · Freeform, A4, Letter, 1:1, 16:9 locks · Current / All / Odd / Even pages | True vector `CropBox` &amp; `MediaBox` edit. |
| **Stamp** | Text watermarks (center/tiled, size, opacity, angle, color, scope) · Page numbers (`1`, `Page 1`, `1 / N`, `Page 1 of N`) | Live canvas preview before export. |
| **Sign** | Draw pad, typed italic text, or PNG/JPG upload · Drag &amp; resize · Optional date · Current or All pages | Visual image overlay (not PKI cryptographic signing). |
| **Text** | Multi-line new text insert · Font size (`6–144pt`) · Color picker · Drag to position · Current or All pages | Selectable vector text (`Helvetica`). |
| **Convert** | Images → PDF (single or ZIP, A4/Letter/Fit, margins) · PDF → Images (`72 / 150 / 300 DPI`, PNG or JPEG w/ quality slider) | Progress indicator shown on multi-page renders. |
| **Metadata** | View &amp; edit Title, Author, Subject, Keywords, Creator, Producer · One-click scrub · Strip dates &amp; XMP XML stream | Does not remove comments or embedded image EXIF. |

---

## Limitations (What A Basic PDF Editor Does Not Do)

To keep expectations clear and honest, here is what A Basic PDF Editor **does not** include right now:

* **Not 100% offline as a single HTML file alone:** Without the 4 local `.js` files beside `A_Basic_PDF_Editor.html`, the browser needs internet once to fetch them from jsDelivr CDN (though your PDFs are never uploaded).
* **No PDF Redaction:** There is no redaction tool or black-box overlay feature. Safe redaction requires rasterizing affected pages so underlying text cannot be recovered.
* **No PDF Compression:** Shrinking/recompressing PDF file sizes is not included.
* **No Password Protect or Unlock:** Encrypted/password-protected PDFs cannot be opened, decrypted, or locked.
* **No Editing of Existing Text:** You can insert *new* text on top of a page, but you cannot rewrite or reflow existing paragraphs already inside a PDF.
* **No Cryptographic Digital Signatures:** Signatures in the **Sign** tab are visual image stamps, not certificate-based PKI digital signatures (like DocuSign or Adobe Sign).
* **No OCR:** Cannot extract or recognize text from scanned image PDFs.
* **Not Forensic Metadata Removal:** Scrubbing clears standard Info fields, timestamps, and XMP streams, not annotations, comments, OCR layers, or EXIF inside embedded images.

---

## Third-Party Libraries

A Basic PDF Editor relies on three open-source JavaScript libraries (all processing runs client-side in your browser):

* **pdf-lib** (`1.17.1`) — MIT License
* **PDF.js** (`pdfjs-dist@3.11.174`) — Apache License 2.0
* **JSZip** (`3.10.2`) — MIT License

---

## License

**Copyright © 2026 Gokul K L. All Rights Reserved.**

A Basic PDF Editor is **free for personal, non-commercial use**. Commercial use, selling, rebranding, or re-launching it under another name or website is not permitted without written permission. See the [LICENSE](./LICENSE) file for full details.

<div align="center">
  <br>
  <code>Your PDFs never leave your device.</code>
</div>
