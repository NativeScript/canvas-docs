---
title: Ecosystem Packages
description: Packages in the NativeScript/canvas monorepo ecosystem.
---

# Ecosystem Packages

The NativeScript canvas repository publishes more than the base Canvas package. The 3.x packages share the NativeScript 9.1+ requirement, so upgrade them together.

| Package | What it adds |
| --- | --- |
| [`@nativescript/canvas-svg`](/canvas-svg/) | Native SVG views with SMIL and CSS animation, DOM scripting and GPU rendering |
| [`@nativescript/canvas-polyfill`](/plugins/canvas-polyfill) | `window`, `document`, `Image`, `navigator.gpu` and other browser globals |
| [`@nativescript/canvas-media`](/plugins/canvas-media) | `Video` and `Audio` views that also act as frame sources |
| [`@nativescript/audio-context`](/audio-context/) | The Web Audio API |
| [`@nativescript/canvas-gamepad`](/plugins/canvas-gamepad) | The Gamepad API: `navigator.getGamepads()` and connection events |
| [`@nativescript/canvas-rapier3d`](/plugins/canvas-rapier3d) | Rapier 3D physics, native, with the `@dimforge/rapier3d-compat` API |
| [`@nativescript/canvas-rapier2d`](/plugins/canvas-rapier2d) | Rapier 2D physics, native, with the `@dimforge/rapier2d-compat` API |
| [`@nativescript/canvas-jolt`](/plugins/canvas-jolt) | Jolt Physics, native, with the JoltPhysics.js API |
| [`@nativescript/canvas-webxr`](/plugins/canvas-webxr) | The WebXR Device API: VR and AR sessions with WebGL or WebGPU |
| [`@nativescript/canvas-draco`](/plugins/canvas-draco) | Draco mesh decoding and encoding, native, with the draco3d API |
| [Framework adapters](/plugins/adapters) | Three.js, Pixi, Chart.js, Phaser, Phaser CE and Babylon.js |

## Upstream source

- Monorepo: https://github.com/NativeScript/canvas

## Related docs

- [Canvas Introduction](/canvas/)
- [Audio Context Introduction](/audio-context/)
