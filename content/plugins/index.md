# Packages

These packages are published from the NativeScript/canvas monorepo. The 3.x packages need NativeScript 9.1 or later, and should be upgraded together.

## Core

- [@nativescript/canvas](/canvas/): 2D, WebGL, WebGL2, WebGPU and bitmaprenderer contexts
- [@nativescript/canvas-svg](/canvas-svg/): native SVG with animation, DOM scripting and GPU rendering
- [@nativescript/audio-context](/audio-context/): the Web Audio API

## Supporting packages

- [@nativescript/canvas-polyfill](/plugins/canvas-polyfill): browser globals for web graphics code
- [@nativescript/canvas-media](/plugins/canvas-media): video and audio views that also act as frame sources
- [@nativescript/canvas-gamepad](/plugins/canvas-gamepad): the Gamepad API for game controllers
- [@nativescript/canvas-webxr](/plugins/canvas-webxr): the WebXR Device API for VR and AR
- [@nativescript/canvas-draco](/plugins/canvas-draco): Draco mesh compression for Three.js, Babylon.js, PlayCanvas and the draco3d API

## Physics

Native builds of two physics engines, with the APIs of their WebAssembly releases. They work on iOS, where V8 has no WebAssembly.

- [@nativescript/canvas-rapier3d](/plugins/canvas-rapier3d): Rapier 3D, with the `@dimforge/rapier3d-compat` API
- [@nativescript/canvas-rapier2d](/plugins/canvas-rapier2d): Rapier 2D, with the `@dimforge/rapier2d-compat` API
- [@nativescript/canvas-jolt](/plugins/canvas-jolt): Jolt Physics, with the JoltPhysics.js API

## Framework adapters

- [Three.js, Pixi, Chart.js, Phaser, Phaser CE and Babylon.js](/plugins/adapters)

## Source

- [NativeScript/canvas repository](https://github.com/NativeScript/canvas)
