# AGENTS.md

## Cursor Cloud specific instructions

This is a single-file static HTML project (`index.html`) — a birthday greeting page with canvas-based particle animations, a countdown timer, and background music.

### Running the application

Serve the file with any static HTTP server. For example:

```
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/index.html` in Chrome.

### Key notes

- **No build step, no package manager, no dependencies.** The entire application is a single `index.html` file with inline CSS and JavaScript.
- **External assets** (profile image from `wx1.sinaimg.cn`, music from `m10.music.126.net`) are loaded at runtime over HTTP. The page works without internet but will be missing the photo and audio.
- **No lint, test, or build tooling** exists in this repo. Validation is done visually by opening the page in a browser and confirming the particle animations render, text transitions play, and the countdown timer ticks.
