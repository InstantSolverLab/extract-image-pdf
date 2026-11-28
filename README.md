# PDF Image Extractor

**Get the original images out of any PDF at full quality, right in your browser.**

[![Live app](https://img.shields.io/badge/Live%20app-open-2b59c3)](https://instantsolverlab.github.io/extract-image-pdf/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![Works offline](https://img.shields.io/badge/works-offline-blue)

👉 **Use it now:** https://instantsolverlab.github.io/extract-image-pdf/

Screenshotting a PDF, or using "export page as image", re-renders the page at screen resolution and compresses it again, so you lose detail. This tool reads the image objects stored inside the PDF and saves them directly. You get every pixel the author embedded, at the original resolution.

The whole app is **one HTML file** with no dependencies, no build step and no server. Your PDFs never leave your computer.

---

## Features

- **Original quality.** JPEGs are saved byte-for-byte as they're stored in the PDF. Other images are rebuilt as lossless PNGs at the exact stored size.
- **Fully offline and private.** Everything runs locally in your browser. The page's Content-Security-Policy blocks all network requests, so files can't be uploaded anywhere.
- **Batch friendly.** Drop in several PDFs at once, pick the images you want, and download them as a ZIP.
- **Page numbers.** Every image is labelled with the page(s) it appears on, and files are named to match (`report-p003-02.png`).
- **Duplicates removed.** An image stored several times in a PDF is shown once.
- **Transparency.** Images with soft masks, stencil masks or colour-key masks are combined into PNGs with an alpha channel. You can switch this off.
- **Password-protected PDFs.** RC4 (40/128-bit), AES-128 and AES-256 are supported. PDFs that only restrict copying or printing open without asking for a password.
- **Damaged PDFs.** Files with a broken cross-reference table or wrong stream lengths usually still work.
- **Filters.** Hide tiny images such as icons, bullets and spacer pixels, or show mask images separately.
- **Light and dark mode.** Follows your system setting.

## Supported image types

| Stored in the PDF as | Downloaded as | Quality |
|---|---|---|
| JPEG (`DCTDecode`) | `.jpg` | Byte-for-byte identical |
| JPEG 2000 (`JPXDecode`) | `.jp2` / `.j2k` | Byte-for-byte identical |
| CCITT G3/G4 fax (scanned documents) | `.tif` | Original compressed data, not re-encoded |
| JBIG2 (scanned documents) | `.jb2` | Original compressed data |
| Flate, LZW, RunLength, ASCII85, ASCIIHex (with or without predictors) | `.png` | Lossless. 1/2/4/8/16-bit depths and palette images are preserved |
| Gray, RGB and ICC-based colour | `.png` | Lossless, and the ICC profile is embedded in the PNG |
| CMYK | `.png` (RGB), plus a CMYK `.tif` | The PNG is converted to RGB; the TIFF keeps the exact CMYK values |
| Lab, Separation, DeviceN (spot colours) | `.png` | Converted to RGB |

## How to use

### Online

1. Open **https://instantsolverlab.github.io/extract-image-pdf/**
2. Drag one or more PDF files onto the page, or click **choose files**.
3. Click an image to view it full size, or use **Download** on each card.
4. To download several at once, tick the images you want and click **Download … as ZIP**.

The files are processed on your computer, not on GitHub's servers.

### Offline

1. Download [`index.html`](index.html). On GitHub, open the file and click **Download raw file**.
2. Double-click it to open it in your browser.

That's all. No installation or internet connection is needed. You can keep the file on a USB stick or share it with colleagues.

### Toolbar options

| Option | What it does |
|---|---|
| **Min size** | Hides images smaller than the chosen size (default 16 px) so icons and spacer pixels don't clutter the list |
| **Apply transparency** | Combines images with their transparency masks (PNG with alpha). Untick it to get images exactly as stored, for example the original JPEG bytes |
| **Show mask images** | Lists the alpha masks and stencils themselves as separate images |
| **⋯ menu on each image** | Extra formats: with or without transparency, the mask on its own, a CMYK TIFF, or the raw PDF stream |

## FAQ

**Why does an image look dark, or why does its text disappear, in Windows Photos?**
The image has a transparent background, as it did in the PDF, where it sat on a white page. Windows Photos shows transparent areas against a dark background in dark mode, which can hide black text. Paint and most editors show white instead. For a solid background, use **⋯ → Without transparency** or untick **Apply transparency** before downloading.

**Why is the extracted image larger than (or different from) what I see on the page?**
A PDF can crop, scale, rotate or flip an image when it places it on the page. This tool gives you the full stored image, before any of that is applied.

**Why are some pictures split into several images?**
Some PDF creators store one large picture as several strips or tiles. Each one comes out as its own file.

**Why wasn't my chart, diagram or logo extracted?**
It's probably vector graphics (lines and shapes) or text, not an image. Only embedded raster images can be extracted.

**I can't preview a JPEG 2000, TIFF or JBIG2 file.**
Browsers can't display these formats, but the downloaded files are complete. Open them in an image viewer or editor.

## Limitations

- Inline images (`BI … ID … EI` inside page content, usually tiny icons) aren't extracted.
- CMYK → RGB conversion uses a simple formula, not a full colour-managed transform. Use the CMYK TIFF download if you need exact values.
- Certificate-based (public-key) PDF encryption isn't supported.
- Very large images (hundreds of megapixels) may exceed browser memory.
- Needs a modern browser (2023 or later): Chrome, Edge, Firefox or Safari.

## How it works

The app doesn't use PDF.js or any other library. Everything is written from scratch in one `<script>` block, organised into these sections:

1. **Object scanner.** Finds every `N G obj` in the file instead of trusting the cross-reference table, which makes it tolerant of damaged files. Handles object streams, linearized files and incremental updates (the latest revision wins).
2. **Stream filters.** A built-in, error-tolerant Deflate decoder, plus LZW, ASCII85, ASCIIHex, RunLength, and PNG/TIFF predictors.
3. **Decryption.** Standard security handler revisions 2–6. MD5 and RC4 are implemented in JavaScript; AES and SHA-2 use the browser's Web Crypto API.
4. **Page mapping.** Walks the page tree, including nested Form XObjects, patterns, soft-mask groups and annotation appearances.
5. **Colour.** ICC, Indexed, Lab, Separation and DeviceN, with PDF function types 0, 2, 3 and 4.
6. **Pixel assembly.** `/Decode` arrays, soft masks, stencil masks, colour-key masks and `/Matte` un-premultiplication.
7. **Writers.** PNG (adaptive filtering, compressed with the browser's `CompressionStream`), TIFF and ZIP encoders.

## Project structure

```
index.html            ← the entire app
README.md
LICENSE
tests/
  gen_tests.py        builds test PDFs covering the image types and encryption modes
  run_browser.py      loads them into the app in headless Chromium
  verify.py           compares every extracted image with ground truth
  run_all.py          runs the whole suite
```

## Running the tests

Each test checks that JPEGs match the embedded file byte for byte and that lossless images match pixel for pixel.

```bash
pip install pikepdf pillow numpy playwright
playwright install chromium        # or: export CHROME=/path/to/chrome
python tests/run_all.py
```

## Contributing

Issues and pull requests are welcome. If a PDF doesn't extract correctly, please open an issue and, if you can, attach the file or a sample that shows the problem. Please keep the app a single dependency-free HTML file, so it keeps working offline.

## License

[MIT](LICENSE). Free to use, modify and distribute.
