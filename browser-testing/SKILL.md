---
name: browser-testing
description: How to check a standalone HTML page (often three.js or a webcam page) really works — in Claude's browser pane, headless Chrome, and at phone width — including the traps that make tests lie (paused animation in hidden tabs, cached HTML, headless minimum width, no camera). Use after changing a page, before reporting it works, when taking screenshots for a README, when testing phone layout, or when testing a face-tracking or camera page without a webcam.
---

# Testing standalone pages

Verify yourself and show proof (screenshot, console output); don't ask the owner to check.

## Serving the page

- Claude's browser pane shows `file://` pages only as static snapshots, and its preview server may not
  read the Desktop folder. Serve the project folder instead and open `http://127.0.0.1:<port>/`:
  - best: an entry in `.claude/launch.json` (`python3 -m http.server <port> --bind 127.0.0.1 --directory "<Project>"`)
    started with `preview_start`;
  - or from Bash in the background: `python3 -m http.server 8766 --bind 127.0.0.1`.
- Add `?v=N` to the URL (bump N) to dodge cached HTML after edits.
- Still confirm the page works from `file://` with headless Chrome (below), since that is how people open it.

## Traps

- **Hidden tab = frozen page.** If the pane or tab is hidden, `requestAnimationFrame` stops and
  screenshots go stale. Front the tab (`tabs_select`) or show the pane first.
- Read the console after loading (`read_console_messages`), especially shader compile errors after
  touching shaders, and 404s for CDN files.
- Prefer `read_page` / `get_page_text` / `javascript_tool` for checking values; screenshots for visuals.
- Expose a small debug object (e.g. `window.chessDebug`) so tests can read state and step animations.

## Headless Chrome

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --use-angle=swiftshader --enable-unsafe-swiftshader --virtual-time-budget=6000 \
  --window-size=1280,800 --screenshot=out.png "file:///full/path/index.html"
```

- `--dump-dom` runs no animation frames: step animations by hand through the debug object.
- A small iframe harness page served next to `index.html` (deleted afterwards) is a handy way to run
  scripted test steps.

## Phone width

Headless Chrome never makes its window narrower than 500px, so a `--window-size=390,…` screenshot is just
the left 390px of a 500px page. Instead:
- in the browser pane, `resize_window` with preset `mobile` (375×812), then reset to `desktop`; or
- a served harness page with a 375px-wide `<iframe src="index.html">`.

Check: no horizontal scroll, controls reachable, text readable, tooltips work by tap.

## Camera pages without a webcam

The browser pane has no camera. Serve the folder, open the page, then replace `getUserMedia` with a canvas
stream that draws a test portrait:

```js
const portrait = new Image();
portrait.crossOrigin = "anonymous";
portrait.src = "https://storage.googleapis.com/mediapipe-assets/portrait.jpg";
await portrait.decode();
const canvas = Object.assign(document.createElement("canvas"), { width: 640, height: 480 });
const context = canvas.getContext("2d");
let offsetX = 0;   // move in small steps: a big jump loses the face lock
(function draw() { context.fillRect(0, 0, 640, 480); context.drawImage(portrait, 120 + offsetX, 40, 400, 400); requestAnimationFrame(draw); })();
navigator.mediaDevices.getUserMedia = async () => canvas.captureStream(30);
```

Then start the page's tracking (its button or start function).

## Screenshots for README

Save to `docs/screenshot.png` and reference it from `README.md`.
