---
title: '@nativescript/canvas-rapier2d'
description: Rapier 2D physics with the @dimforge/rapier2d-compat API, running natively on iOS, visionOS, tvOS, Mac Catalyst, Android, Windows, Xbox and Linux.
---

# @nativescript/<wbr>canvas-rapier2d

[Rapier](https://rapier.rs) 2D physics with the same API as [`@dimforge/rapier2d-compat`](https://rapier.rs/docs/user_guides/javascript/getting_started_js). The engine runs as native code instead of WebAssembly. That matters on iOS, where V8 runs without a JIT and has no WebAssembly, so the npm build of Rapier can't load.

```bash
npm install @nativescript/canvas-rapier2d
```

It runs on iOS, visionOS, tvOS, Mac Catalyst, Android, Windows, Xbox and Linux. It matches the API of rapier.js 0.19.3. For 3D, use [`@nativescript/canvas-rapier3d`](/plugins/canvas-rapier3d); both can be installed in one app.

## Quick start

Vectors have `x` and `y`, and `rotation()` returns an angle in radians. This draws a falling ball on a 2D canvas, scaling meters to pixels and flipping y so up is up:

```ts
import RAPIER from '@nativescript/canvas-rapier2d';

await RAPIER.init();

const world = new RAPIER.World({ x: 0, y: -9.81 });

// A static floor
world.createCollider(RAPIER.ColliderDesc.cuboid(10, 0.1));

// A falling ball
const body = world.createRigidBody(RAPIER.RigidBodyDesc.dynamic().setTranslation(0, 4));
world.createCollider(RAPIER.ColliderDesc.ball(0.5), body);

const ctx = canvas.getContext('2d');
const scale = 40; // pixels per meter

function frame() {
  world.step();
  const { x, y } = body.translation();
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.save();
  ctx.translate(canvas.width / 2 + x * scale, canvas.height - 40 - y * scale);
  ctx.rotate(-body.rotation());
  ctx.beginPath();
  ctx.arc(0, 0, 0.5 * scale, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

The engine loads when the package is imported, so `init()` resolves immediately and is optional: there is no WebAssembly to fetch. Keep the `await RAPIER.init()` call in code shared with the web, where it is required.

The TypeScript wrapper is rapier.js's own, unchanged, so the [rapier.js user guide](https://rapier.rs/docs/user_guides/javascript/getting_started_js), its API reference and its examples apply as written. Events, scene queries, the character controller, joints, snapshots and `debugRender()` work as on the [3D page](/plugins/canvas-rapier3d#collision-events), with 2D vectors.

## Differences from rapier.js

- **Errors throw.** A panic inside the engine, or a call on an object that was already freed, throws a JavaScript `Error`. In rapier.js it would abort the WebAssembly instance or read freed memory.
- **Fast calls on Android.** Hot methods such as `translation()`, `rotation()`, `setLinvel()` and `applyImpulse()` use V8 fast API calls once they are optimized.
- **Steps use several cores.** `world.step()` runs on up to four threads with the SIMD solver of `@dimforge/rapier2d-simd-compat`. A step given physics hooks (`filterContactPair`, `filterIntersectionPair`) runs on the JavaScript thread so the hooks can be called. `RAPIER.setStepThreads(n)` changes the count: `1` keeps every step on the JavaScript thread, `0` restores the default.

  ```ts
  // rapier.js has no setStepThreads, so guard it in code shared with the web.
  RAPIER.setStepThreads?.(1);
  ```
- **Free what you create.** As in rapier.js, a `World` and an `EventQueue` own native memory: call `free()` on them when you are done.

## Platform notes

| Platform | Native library |
| --- | --- |
| iOS, visionOS, tvOS, Mac Catalyst | `CanvasRapier2D.xcframework`, through the plugin's Swift package |
| Android | `canvasrapier2d` AAR (arm64-v8a, armeabi-v7a, x86, x86_64) |
| Windows, Xbox, Linux | `canvasrapier2d.node` (Node-API) |
