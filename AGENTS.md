# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a single-file static birthday greeting card (`index.html`) with no build system, no package manager, no tests, and no linting configuration. The entire codebase is one HTML file containing inline CSS and JavaScript.

### Running the application

Serve `index.html` with any static HTTP server. Python's built-in server works:

```
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/index.html` in Chrome.

### What the page does

- Canvas-based particle animations cycle through Chinese text messages ("亲爱的", "生日快乐哟"), a countdown, geometric shapes, and a live clock.
- A live age counter at the bottom shows elapsed time since a hardcoded birth date.
- External resources (profile image from `sinaimg.cn`, background music from `music.126.net`) are hotlinked and may be unavailable; the page still renders and animates without them.

### No lint / test / build

There are no linting tools, test frameworks, or build steps configured. The page is pure static HTML/CSS/JS with no dependencies.
