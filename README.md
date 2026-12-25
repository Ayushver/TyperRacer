# TypeRacer — Apex Keys Grand Prix

A browser-based 3D typing racer. Correct typing advances the passage and drives the player's Formula-style car around an original circuit. The game is a standalone static HTML application.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser, or serve the folder with any static HTTP server.
3. An internet connection is required because Three.js and web fonts are loaded from public CDNs.

No Node.js install or build step is required.

## Deploy to Vercel

- Import this repository from GitHub.
- Set the Framework Preset to **Other**.
- Leave the Build Command and Output Directory empty/default for static HTML hosting.
- Ensure the Root Directory is the repository root (where `index.html` lives).
- Deploy. Vercel should serve `index.html` at the site root.

Every push to the connected production branch (normally `main`) should trigger a new deployment if Git integration is enabled.

## Gameplay

- Choose a mode and target WPM.
- Type the highlighted passage to accelerate.
- Correct keystrokes increase progress and speed; mistakes reduce accuracy and affect performance.
- Use the on-screen camera buttons (or number keys 1–5) to change camera views.
- Add your own text in the start menu.
- Best WPM, settings and progress are saved in the current browser using local storage.

## Runtime notes

- The game uses Three.js r128, loaded from cdnjs with jsDelivr as a fallback.
- The loader now times out a stalled CDN request and tries the fallback instead of waiting indefinitely.
- WebGL is required. If the browser cannot create a WebGL context, the game displays an explanatory error panel.
- This is a client-only game; no server, database or API keys are required.

## Project files

```text
TyperRacer/
├── index.html
├── README.md
└── docs/
    ├── GAME_DESIGN.md
    └── TECHNICAL_DOCUMENTATION.md
```

## Licensing

No license has been selected yet. Until a license is added, the repository contents are not automatically granted an open-source license.
