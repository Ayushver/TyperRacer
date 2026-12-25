# Technical Documentation — TypeRacer

## Current repository state

This repository currently contains project documentation only:

- `README.md`
- `docs/GAME_DESIGN.md`
- `docs/TECHNICAL_DOCUMENTATION.md`

The original playable source has not been committed. The uploaded attachment named `Apex_Keys_Grand_Prix_realistic.html` was readable only as a two-line text stub ("Apex Keys Grand Prix" and "FINISHED"). It did not expose the 206 KB HTML implementation. Therefore the runtime, dependencies, controls and exact typing formulas cannot yet be verified.

## Intended architecture

The following is a proposed direction, not a description of code already present.

### Rendering layer
A lightweight 3D renderer (Three.js is a candidate) can manage:
- Scene, camera and renderer.
- Track geometry and trackside props.
- Player vehicle and opponent vehicles.
- Lighting, materials and optimized shadows.

### Gameplay layer
Keep the typing engine independent from rendering:
- Passage and current input state.
- Keystroke validation.
- WPM and accuracy calculations.
- Error and progress tracking.
- Race-performance output.

The rendering layer should consume gameplay state through a small interface rather than reimplementing typing rules.

### UI layer
Display:
- Target passage and active character.
- WPM, accuracy, errors and progress.
- Speed, RPM, gear, lap and position when those values exist.

## Suggested project layout after source integration

```text
TyperRacer/
├── index.html
├── src/
│   ├── main.js
│   ├── typing/
│   │   └── typing-engine.js
│   ├── racing/
│   │   ├── race-state.js
│   │   └── vehicle-controller.js
│   ├── scene/
│   │   ├── create-scene.js
│   │   ├── track.js
│   │   └── camera.js
│   └── ui/
│       └── hud.js
├── public/
│   ├── models/
│   ├── textures/
│   └── audio/
├── docs/
└── README.md
```

This is a suggested modular layout. Do not move or split the existing code until its current structure and dependencies have been inspected.

## Integration plan

1. Add the original working HTML/source files and any required local assets.
2. Identify the actual entry point and all external dependencies.
3. Record the current typing rules and establish a baseline test.
4. Separate rendering changes from typing logic.
5. Introduce the 3D scene incrementally.
6. Test typing behavior after each change.
7. Measure frame rate and memory use on a typical laptop.
8. Update this document with verified setup, controls and deployment instructions.

## Testing checklist

### Typing regression
- Correct characters advance the passage.
- Incorrect characters behave exactly as before.
- WPM and accuracy match the existing implementation.
- Passage completion and restart work.
- Focus and keyboard input remain reliable.

### Rendering
- Scene resizes with the browser window.
- Camera follows the player smoothly.
- No severe frame drops during normal play.
- Assets load with useful fallback behavior.
- The game remains usable at laptop resolutions.

### Browser and deployment
- Verify the actual browser support after dependencies are known.
- Ensure asset paths work on a static host if applicable.
- Check browser console for runtime and asset-loading errors.

## Dependencies and commands

Not documented yet because the source package and package manifest have not been supplied. Do not run guessed install or build commands. Add the verified commands here after source inspection.

## Asset and licensing notes

Use original or appropriately licensed car models, textures, fonts and sounds. Avoid unauthorized Formula 1 team marks, logos, sponsor branding or proprietary game assets. Record asset sources and licenses in an asset manifest when assets are added.
