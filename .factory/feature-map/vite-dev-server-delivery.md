# Vite Development Server Delivery

**Owning Paths:**
- `package.json`
- `vite.config.js`
- `index.html`
- `src/main.js`

## Sub-features

- Starts Vite bound to `127.0.0.1` on port 5173, or on `PORT` when provided
- Fails fast on a port collision via `--strictPort` instead of selecting a different port
- Serves `/`, `/src/main.js`, and `/src/styles/main.css` for the live browser bootstrap

## How to get to it (user POV)

- Entry point: `npm run dev`
- Expected outcome: `npm run dev` starts a server at `http://127.0.0.1:${PORT:-5173}`, `GET /` returns 200 with the app HTML, and the initial page load fetches `/src/main.js` and `/src/styles/main.css` successfully and renders the Lawnfall start screen (`LAWNFALL` and `PLAY!`).

## Driving it with chrome-devtools-mcp

1. From the repository root run `PORT=5173 npm run dev` and capture stdout until Vite reports `http://127.0.0.1:5173/`.
2. Use chrome-devtools-mcp to navigate to `http://127.0.0.1:5173/` and assert the document response status is 200 and `#hud-root [data-testid="start-screen"]` renders with the `LAWNFALL` title and `PLAY!` button.
3. In the browser network log, assert requests for `/src/main.js` and `/src/styles/main.css` return 200 and no request fails.
4. Stop the dev server and save its startup output, network summary, and page screenshot into evidenceDir.

## Gotchas

- `strictPort: true` means an occupied port exits with an error rather than incrementing; free port 5173 or set the same `PORT` override for both the npm script and `vite.config.js`.
- Host is hardcoded to `127.0.0.1`, so verification should use the literal loopback URL rather than relying on `localhost` resolution.
- Vite config sets `fs.strict: false`, so requests are not restricted to the standard workspace filesystem boundary.
