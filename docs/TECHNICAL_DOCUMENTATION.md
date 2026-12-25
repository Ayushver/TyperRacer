# Technical Documentation — TypeRacer

## Verified application architecture

The repository now contains the playable application at the root-level `index.html`. It is a standalone HTML/CSS/JavaScript game; there is no framework build step or backend.

### Rendering

- Three.js r128 creates the WebGL scene, camera, circuit, cars, lighting and HUD.
- The game loads Three.js from cdnjs and falls back to jsDelivr.
- The loader has a 12-second timeout for each CDN, preventing a stalled script request from leaving the page waiting forever.
- WebGL context creation failures and context loss are surfaced in an on-screen error panel.
- The renderer caps device pixel ratio at 1.5 to reduce GPU load on ordinary laptops.

### Typing and race logic

The typing system is implemented in the same standalone file:
- Passage selection by difficulty.
- Keystroke validation and live character highlighting.
- WPM, accuracy, errors, streak and progress tracking.
- Race modes, player/opponent pacing, camera selection and results.
- User-provided practice text.

The original typing and race implementation was retained rather than replaced with a new engine.

### Persistence

Settings and progress use browser `localStorage`. Data is local to the current browser profile and is not synchronized between devices. No database or API credentials are needed.

## Local testing

1. Open `index.html` in a modern browser or serve the repository root using a static HTTP server.
2. Confirm the start menu appears.
3. Start a race and type several characters.
4. Verify correct and incorrect characters are highlighted differently.
5. Verify WPM, accuracy, progress and race movement update.
6. Test camera controls and the end-race action.
7. Check the browser console and Network panel for failed CDN or WebGL requests.

The inline JavaScript was checked with Node's syntax checker after the CDN-loader change. A full interactive browser test still needs to be completed in a normal browser with WebGL and CDN access.

## Vercel deployment

Use the repository root as the project root and select Framework Preset **Other**. There is no build command and no output directory to configure for this standalone static site. Vercel serves the root `index.html`.

If the project is configured with a different Root Directory, or a framework preset expecting a missing package manifest, the deployment may not serve this page correctly.

## Known runtime requirements and limitations

- A modern browser with WebGL enabled.
- Internet access for the external Three.js and Google Fonts CDN resources.
- Browser local storage enabled for saving progress.
- No multiplayer, server-side account system or cloud-synced leaderboard is implemented.

## Performance guidance

The renderer uses a capped pixel ratio and a moderate scene. If performance is poor, test with browser hardware acceleration enabled and reduce other GPU-heavy tabs. Do not add expensive shadows or post-processing without profiling.

## Asset and licensing notes

The car and circuit are original fictional game elements. Keep any future models, textures, fonts and audio appropriately licensed. Do not add unauthorized real-world team logos or sponsor marks.
