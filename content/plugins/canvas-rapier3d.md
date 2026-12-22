---
title: '@nativescript/canvas-rapier3d'
description: Rapier 3D physics with the @dimforge/rapier3d-compat API, running natively on iOS, visionOS, tvOS, Mac Catalyst, Android, Windows, Xbox and Linux.
---

# @nativescript/<wbr>canvas-rapier3d

[Rapier](https://rapier.rs) 3D physics with the same API as [`@dimforge/rapier3d-compat`](https://rapier.rs/docs/user_guides/javascript/getting_started_js). The engine runs as native code instead of WebAssembly. That matters on iOS, where V8 runs without a JIT and has no WebAssembly, so the npm build of Rapier can't load.

```bash
npm install @nativescript/canvas-rapier3d
```

It runs on iOS, visionOS, tvOS, Mac Catalyst, Android, Windows, Xbox and Linux. It matches the API of rapier.js 0.19.3. For 2D, use [`@nativescript/canvas-rapier2d`](/plugins/canvas-rapier2d); both can be installed in one app.

## Quick start

```ts
import RAPIER from '@nativescript/canvas-rapier3d';

await RAPIER.init();

const world = new RAPIER.World({ x: 0, y: -9.81, z: 0 });

// A static floor
world.createCollider(RAPIER.ColliderDesc.cuboid(10, 0.1, 10));

// A falling ball
const body = world.createRigidBody(RAPIER.RigidBodyDesc.dynamic().setTranslation(0, 4, 0));
world.createCollider(RAPIER.ColliderDesc.ball(0.5), body);

function frame() {
  world.step();
  const p = body.translation();
  console.log(p.y);
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

The engine loads when the package is imported, so `init()` resolves immediately and is optional: there is no WebAssembly to fetch. Synchronous code works too:

```ts
import RAPIER from '@nativescript/canvas-rapier3d';

const world = new RAPIER.World({ x: 0, y: -9.81, z: 0 });
```

Keep the `await RAPIER.init()` call in code shared with the web, where it is required.

The TypeScript wrapper is rapier.js's own, unchanged, so the [rapier.js user guide](https://rapier.rs/docs/user_guides/javascript/getting_started_js), its API reference and its examples apply as written.

## Rendering with Three.js

Rapier only simulates. Draw the bodies with any renderer; with [Three.js](/plugins/adapters) on a `<canvas:Canvas>`, copy each body's pose to its mesh after every step:

```ts
import * as THREE from 'three';
import RAPIER from '@nativescript/canvas-rapier3d';

await RAPIER.init();
const world = new RAPIER.World({ x: 0, y: -9.81, z: 0 });
world.createCollider(RAPIER.ColliderDesc.cuboid(10, 0.1, 10));

const pairs: { body: RAPIER.RigidBody; mesh: THREE.Mesh }[] = [];

function addBox(scene: THREE.Scene, x: number, y: number, z: number) {
  const body = world.createRigidBody(RAPIER.RigidBodyDesc.dynamic().setTranslation(x, y, z));
  world.createCollider(RAPIER.ColliderDesc.cuboid(0.5, 0.5, 0.5), body);
  const mesh = new THREE.Mesh(new THREE.BoxGeometry(1, 1, 1), new THREE.MeshStandardMaterial());
  scene.add(mesh);
  pairs.push({ body, mesh });
}

function frame() {
  world.step();
  for (const { body, mesh } of pairs) {
    const p = body.translation();
    const q = body.rotation();
    mesh.position.set(p.x, p.y, p.z);
    mesh.quaternion.set(q.x, q.y, q.z, q.w);
  }
  renderer.render(scene, camera);
  requestAnimationFrame(frame);
}
```

## Collision events

Events are collected in an `EventQueue` passed to `step`, and drained afterwards, as in rapier.js:

```ts
const queue = new RAPIER.EventQueue(true);
collider.setActiveEvents(RAPIER.ActiveEvents.COLLISION_EVENTS);

world.step(queue);
queue.drainCollisionEvents((handle1, handle2, started) => {
  if (started) console.log(`collider ${handle1} hit ${handle2}`);
});
```

Scene queries (`castRay`, `castShape`, `intersectionsWithRay`, ...), the kinematic character controller, joints, snapshots (`takeSnapshot` and `World.restoreSnapshot`) and `debugRender()` work the same way.

## Differences from rapier.js

- **Errors throw.** A panic inside the engine, or a call on an object that was already freed, throws a JavaScript `Error`. In rapier.js it would abort the WebAssembly instance or read freed memory.
- **Fast calls on Android.** Hot methods such as `translation()`, `rotation()`, `setLinvel()` and `applyImpulse()` use V8 fast API calls once they are optimized.
- **Steps use several cores.** `world.step()` runs on up to four threads with the SIMD solver of `@dimforge/rapier3d-simd-compat`. A step given physics hooks (`filterContactPair`, `filterIntersectionPair`) runs on the JavaScript thread so the hooks can be called, and steps without hooks are still spread across threads. `RAPIER.setStepThreads(n)` changes the count: `1` keeps every step on the JavaScript thread, `0` restores the default.

  ```ts
  // rapier.js has no setStepThreads, so guard it in code shared with the web.
  RAPIER.setStepThreads?.(1);
  ```
- **Free what you create.** As in rapier.js, a `World` and an `EventQueue` own native memory: call `free()` on them when you are done.

## Platform notes

| Platform | Native library |
| --- | --- |
| iOS, visionOS, tvOS, Mac Catalyst | `CanvasRapier3D.xcframework`, through the plugin's Swift package |
| Android | `canvasrapier3d` AAR (arm64-v8a, armeabi-v7a, x86, x86_64) |
| Windows, Xbox, Linux | `canvasrapier3d.node` (Node-API) |
