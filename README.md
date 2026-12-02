# json-formatter

A tiny, dependency-free JSON formatter, validator, and minifier that runs entirely in your browser — no server, no uploads, no tracking.

## Features

- **Format** — pretty-print JSON with 2-space indentation
- **Minify** — strip all unnecessary whitespace
- **Sort keys** — sort object keys alphabetically, recursively
- **Validate** — check whether the input is valid JSON, with a clear error message
- **Copy / Clear / Sample** — one-click clipboard copy, reset, and a built-in example

## Usage

Open `index.html` in any browser (or serve it with any static file server), paste JSON into the text area, and click a button.

```bash
# quick local preview
python3 -m http.server 8000
# then open http://localhost:8000/index.html
```

## Why single-file?

Everything — HTML, CSS, and JavaScript — lives in `index.html`, so you can save it, share it, or host it anywhere without a build step.
