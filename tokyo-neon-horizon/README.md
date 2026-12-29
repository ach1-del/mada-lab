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
