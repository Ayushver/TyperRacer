# TypeRacer — Apex Keys Grand Prix

TypeRacer is a typing-powered racing game project. Its central gameplay idea is to connect typing accuracy and speed with racing performance: players type text correctly to maintain or increase their pace while mistakes affect their progress.

> **Project status:** Repository and project documentation initialized. The playable game source has not yet been added because the available uploaded HTML attachment contains only the text "Apex Keys Grand Prix / FINISHED", not the actual game implementation. Add the original game source before treating this repository as a runnable release.

## Planned experience

- 3D third-person racing perspective.
- Formula-style open-wheel cars and a circuit environment.
- Balanced graphics intended for ordinary laptops.
- Racing HUD for speed, RPM, gear, lap and typing statistics.
- Typing-first gameplay with WPM, accuracy, error and streak feedback.
- Optional AI opponents, race starts, lap timing and sound.

## Typing gameplay principles

The typing system is the core feature and should be preserved during visual upgrades.

- Correct keystrokes advance the active text.
- Typing speed (WPM) influences racing pace.
- Incorrect keystrokes affect performance according to the existing game rules.
- Accuracy and streaks should remain visible to the player.

The exact formulas and controls must be documented from the actual source code once it is committed; this repository intentionally does not invent implementation details.

## Repository layout

```text
TyperRacer/
├── README.md
└── docs/
    ├── GAME_DESIGN.md
    └── TECHNICAL_DOCUMENTATION.md
```

The application entry point, assets, dependencies and build scripts will be added after the original source is supplied and reviewed.

## Running the game

There is no runnable entry point in this initial documentation commit yet. Once the game source is added, the run instructions will be updated to match its actual architecture (for example, a standalone HTML file or a framework-based project).

## Development roadmap

1. Import and verify the existing game source.
2. Preserve and test the typing engine.
3. Add a performant 3D third-person scene.
4. Add car, track, kerbs, barriers and trackside environment.
5. Add HUD and camera polish.
6. Profile performance on integrated graphics and typical laptops.
7. Document controls, scoring formulas and deployment steps.

## Contributing

Keep changes focused and test typing behavior after any gameplay or rendering change. Avoid introducing large assets or expensive real-time effects without measuring their performance.

## License

No license has been selected yet. Until one is added, the repository's contents are not automatically granted an open-source license.
