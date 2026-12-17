# HyperFrames Product Promo

An HTML-based product-promo video project built with HyperFrames: the whole promo is a web page (`index.html`) that a renderer captures frame-by-frame into an MP4. Brand and product details are placeholders — swap in your own.

## Layout

- `index.html` — the promo composition: product shot, animated copy, offer framing, brand sign-off.
- `hyperframes.json` / `meta.json` / `package.json` — project configuration.
- `assets/` — drop your product photography here and update the references in `index.html`.

## Usage

Install the HyperFrames CLI per its documentation, point it at this folder, and render. Preview by opening `index.html` in a browser — what you see is the video, frame for frame.

## Why HTML video

Copy changes are text edits, layout changes are CSS, and the same composition can be re-rendered for every product in a catalog — no timeline editor required.
