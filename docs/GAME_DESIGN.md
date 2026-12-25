# Game Design — TypeRacer / Apex Keys Grand Prix

## 1. Vision

TypeRacer is a typing game presented as a Formula-style racing experience. The player's typing performance drives the race, making accurate and consistent typing the primary skill.

The visual target is a believable 3D motorsport environment with balanced rendering quality so the game remains usable on everyday laptops.

## 2. Core gameplay loop

1. The player enters a race.
2. A text passage is presented.
3. The player types the passage into the active input area.
4. Typing speed and correctness are reflected in racing performance.
5. The race ends when the passage or race objective is completed.
6. The player reviews typing and race results.

## 3. Typing mechanics (preservation requirement)

The existing typing implementation is authoritative. A graphics upgrade must not silently change its behavior.

Required concepts to preserve and expose:
- **WPM:** typing speed, normally measured in words per minute.
- **Accuracy:** proportion of correct input.
- **Errors:** incorrect keystrokes or mismatches.
- **Progress:** amount of the target passage completed.
- **Streak:** consecutive correct input, if supported by the current game.

The exact WPM formula, error penalty, input rules, text progression and boost logic must be copied from the original source once it is available. Do not assume a formula or replace the existing typing engine during a rendering refactor.

## 4. Racing presentation

### Camera
- Default: third-person chase camera behind the player's car.
- Smooth follow and damping; avoid abrupt camera snaps.
- Keep the car and the next section of track visible.
- Provide a reduced-effects mode if camera motion causes discomfort.

### Car
- Open-wheel, single-seat formula-style silhouette.
- Front and rear wings, exposed wheels, cockpit and halo.
- Rotating tyre meshes and subtle suspension response.
- Original fictional livery; do not use real team logos or sponsor marks without permission.

### Circuit
- Readable asphalt surface, track boundaries and painted lane markings.
- Red-and-white kerbs at corners.
- Safety barriers, runoff areas, pit structures and grandstands.
- Clear start/finish line and lap markers.

### HUD
Recommended information:
- Current speed (km/h).
- Gear and RPM.
- Lap and race position (when implemented).
- Elapsed time.
- WPM, accuracy, errors and passage progress.

The HUD must complement rather than obscure the typing text.

## 5. Balanced graphics and performance

Prioritize stable frame rate over expensive effects.

- Use low-to-medium polygon counts for distant scenery.
- Reuse materials and geometry where practical.
- Use compressed, appropriately sized textures.
- Limit dynamic shadows to important objects.
- Prefer baked or simple ambient lighting for static scenery.
- Use level of detail or distance-based simplification for trackside objects.
- Avoid excessive post-processing, reflections and particle effects.
- Provide quality settings if the rendering engine supports them.

## 6. Accessibility and usability

- Keep text readable at common laptop resolutions.
- Make the active typing target visually obvious.
- Avoid unnecessary camera shake and flashing effects.
- Ensure the game can be played with a keyboard.
- Provide clear feedback for correct and incorrect input.

## 7. Acceptance criteria

A graphics upgrade is acceptable when:
1. The original typing flow still works.
2. WPM, accuracy, errors and progress remain correct.
3. The player car is shown in a stable third-person 3D view.
4. The track is visually readable and has clear boundaries.
5. The game remains responsive on a typical laptop.
6. The project includes accurate setup and run instructions.

## 8. Future features

Potential additions after the core upgrade:
- AI opponents with difficulty levels.
- Race countdown and starting lights.
- Lap timing and personal bests.
- Pit lane and tyre compounds.
- Engine, tyre and environment audio.
- Multiple circuits and fictional car liveries.

These are roadmap ideas, not claims that the current build already implements them.
