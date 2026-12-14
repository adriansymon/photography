# Adrian Soco Photography

A minimalist static photography portfolio built for GitHub Pages. This repository hosts the visual storytelling archive of Adrian Symon Soco, featuring curated DSLR, mobile, and drone photography as a creative branch of the [Adrian Symon Brand Portfolio](https://adriansymon.github.io/adrian/).

**Live Site:** [https://adriansymon.github.io/photography/](https://adriansymon.github.io/photography/)

## Overview

The website is structured as a single, self-contained `index.html` file using pure HTML, CSS, and vanilla JavaScript. It requires no external frameworks, package managers, or build steps, allowing direct deployment and simple updates through GitHub.

## Features

* **Gallery-First Layout:** Opens directly on a plain full-width featured photograph followed by flush two-column rows with uniform 12 px spacing and sharp corners.
* **Automatic Aspect Ratio Matching:** Each grid tile reads the natural dimensions of the loaded photograph so paired images align cleanly without awkward cropping.
* **Minimal Navigation:** Includes an auto-hiding frosted header with a borderless dark portrait mark on the left and a single dropdown menu on the right (`Work`, `Series`, `About`, `Contact`, and `Brand Portfolio`).
* **Pure Inter Typography:** Uses a single-family Inter type scale with tabular numerals for camera metadata and tightly spaced uppercase lettering in the footer.
* **Full-Screen Dark Lightbox:** Clicking any photograph opens a high-contrast dark viewer displaying the title, medium category, location, caption, and EXIF metadata (camera, lens, aperture, shutter speed, and ISO), with keyboard arrow navigation and mobile touch swipe support.
* **Curated Visual Series:** Organizes selected photographs into thematic collections that open sequentially inside the lightbox.
* **Direct Print and Licensing Inquiries:** Provides a dedicated Contact view and a lightbox inquiry button that pre-fills a `mailto:` request with the selected photograph title.
* **Performance and Image Protection:** Uses native lazy loading, asynchronous image decoding, configurable CSS word watermarks (`ADRIAN SOCO PHOTOGRAPHY`), subtle right-click and drag deterrents on photographs, and Open Graph meta tags for clean link previews.

## Repository Structure

All image paths inside `index.html` use relative paths (`./assets/...` and `./photos/...`) so assets resolve reliably both locally and under the `/photography/` GitHub Pages subpath.

```text
photography/
├── index.html
├── README.md
├── assets/
│   ├── logo.jpg          # Portrait icon rendered in dark monochrome in the header and About view
│   ├── brand-icon.jpg    # Stylized A monogram rendered in dark monochrome in the footer
│   └── og-preview.jpg    # 1200x630 preview image for link sharing
└── photos/
    ├── hero.jpg          # Full-width featured opening photograph
    ├── dslr/             # DSLR photographs
    ├── mobile/           # Mobile photographs
    └── drone/            # Drone photographs
