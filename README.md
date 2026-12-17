# Clickscan

Scan paper to PDF in your browser — like CamScanner, with nothing to install.

Photograph or upload pages, and Clickscan auto-detects the paper edges, crops and straightens each page, enhances it (Auto / Colour / Grey / B&W / Original), and exports a multi-page PDF (A4 / Letter / fit-to-image). Corners can be dragged to fine-tune with a magnifier, pages can be rotated and reordered.

Everything runs locally in the browser: scans are never uploaded, and nothing is stored — closing the page discards the scan.

## Use it

Open `index.html` in any modern browser, or visit the GitHub Pages site once published.

## How it works

A single self-contained `index.html` (no build step, no external resources): edge detection, perspective warp, enhancement filters and PDF assembly are all implemented in-page.
