# TOKYO // NEON HORIZON

A mobile-first third-person cyberpunk exploration prototype.

## Current playable prototype
- WebGL 3D scene rendered with Three.js
- Night street environment with building facades, emissive neon signage, rain and fog
- Procedural third-person character placeholder with walk/run/jump animation
- Touch joystick, run and jump controls, drag-to-look camera
- One simple gateway objective

## Run
Open `index.html` from a web server or GitHub Pages. The current prototype imports Three.js from jsDelivr, so an internet connection is required. It is not an offline/self-contained build yet.

## Performance target
Designed with a low draw-call/low-poly direction for Android phones with 4 GB RAM. Actual performance still needs device testing.

## Next development milestones
1. Replace the procedural character with a properly rigged humanoid GLB.
2. Replace repeated blockout buildings with varied, detailed modular city assets.
3. Add collision, street props, interiors/landmarks and NPCs.
4. Add a mission system, interaction prompts, save state and audio.
5. Integrate Sculta WASM for mesh authoring only after its actual WASM package is present and tested. Do not claim Sculta-generated assets until verified.
6. Optimize and test on the target Android device.

## Scope guardrails
- Keep the project title and cyberpunk Tokyo direction.
- Do not add Nissan vehicles.
- Do not use Meshy or any credit-consuming asset generator.
- Keep the game source isolated under `tokyo-neon-horizon/`.


## Latest implementation update
- Added two fictional parked street vehicles with wheels, glass and neon lamps (no Nissan branding or models).
- Added repeated street lamps and point lights to give the road more depth at night.
- Added a web-app manifest and a service worker that caches the app shell and attempts to cache the Three.js module.
- Offline note: the first successful visit still needs internet because Three.js is imported from jsDelivr. After that module has been cached by the service worker, repeat launches may work offline. Clear browser storage or a failed first load can require internet again.
- This remains an evolving prototype, not a finished open-world game. There is no tested collision system, mission campaign, NPC AI, save system, voice/audio, or production character rig yet.
- The project has not been device-tested in this environment. GitHub repository visibility is controlled at repository level; the game folder itself cannot be made private while its parent repository remains public.


## Gameplay systems added
- A five-fragment 3D signal-recovery objective placed along the street.
- Collectible fragments rotate and pulse; proximity collection updates the HUD progress bar and mission text.
- The gateway objective only completes after all five fragments have been recovered.
- Added a pause/resume control and keyboard movement support alongside the touch joystick and jump/run controls.
- Fixed the input handling so releasing keyboard keys does not leave movement stuck.
- These systems are prototype gameplay logic. There is still no full collision/physics engine, traffic simulation, NPC AI, save progression, voiced dialogue, or production character animation.


## Latest gameplay and environment pass
- Added three in-world neon signboards and a small street bench/vending-machine prop set.
- Added sprint energy: sprint drains the meter, while walking or standing restores it.
- Added simple parked-car blocking so the player cannot walk straight through the two displayed vehicles.
- Added local browser save data for recovered signal fragments and mission completion. Save data is stored on the device/browser and is not synced to GitHub or other devices.
- Fixed an escaped newline in the module script introduced during patching.
- Still a lightweight prototype: vehicle blocking is simple box-distance logic; no driving, traffic, NPCs, interiors, full physics, combat, or production-quality character model/animation are implemented.
