# Three Playground

A live three.js scene: a metallic hero shape, orbiting satellites, a reflective floor and a starfield.
Drag to orbit, pinch to zoom, and use the two buttons to cycle the shape and the colour palette.

- `index.html` — the whole app. three.js comes from jsDelivr with an import map, so there is no build step.
- three.js version: 0.187.0 (WebGL renderer, physical material, environment lighting).
- Addons used: `OrbitControls`, `RoomEnvironment`.

## Where to go next

- Swap the hero shape: add a factory to `geometries` in `index.html`.
- Load a real model (`.glb`) with `GLTFLoader` from `three/addons/loaders/GLTFLoader.js`.
- Add physics with `three/addons/libs/rapier.js` or Cannon.
- AR on the phone with `three/addons/webxr/ARButton.js`.

## Running it

Tap Run in the chat to build and open the private preview link. For a public link, tap Publish in
Project Details.
