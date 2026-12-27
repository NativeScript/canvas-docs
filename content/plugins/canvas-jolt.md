---
title: '@nativescript/canvas-jolt'
description: Jolt Physics with the JoltPhysics.js API, running natively on iOS, visionOS, tvOS, Mac Catalyst, Android, Windows, Xbox and Linux.
---

# @nativescript/<wbr>canvas-jolt

[Jolt Physics](https://github.com/jrouwe/JoltPhysics) with the same API as [JoltPhysics.js](https://github.com/jrouwe/JoltPhysics.js). The engine runs as native code instead of WebAssembly. That matters on iOS, where V8 runs without a JIT and has no WebAssembly, so the npm build of JoltPhysics.js can't load.

```bash
npm install @nativescript/canvas-jolt
```

It runs on iOS, visionOS, tvOS, Mac Catalyst, Android, Windows, Xbox and Linux. It matches the API of JoltPhysics.js 1.1.0 (Jolt 5.6).

## Quick start

```ts
import initJolt from '@nativescript/canvas-jolt';

const Jolt = await initJolt();

// Two object layers: static and moving, each in its own broad phase layer.
const LAYER_NON_MOVING = 0;
const LAYER_MOVING = 1;

const settings = new Jolt.JoltSettings();
const objectFilter = new Jolt.ObjectLayerPairFilterTable(2);
objectFilter.EnableCollision(LAYER_NON_MOVING, LAYER_MOVING);
objectFilter.EnableCollision(LAYER_MOVING, LAYER_MOVING);
const bpInterface = new Jolt.BroadPhaseLayerInterfaceTable(2, 2);
bpInterface.MapObjectToBroadPhaseLayer(LAYER_NON_MOVING, new Jolt.BroadPhaseLayer(0));
bpInterface.MapObjectToBroadPhaseLayer(LAYER_MOVING, new Jolt.BroadPhaseLayer(1));
settings.mObjectLayerPairFilter = objectFilter;
settings.mBroadPhaseLayerInterface = bpInterface;
settings.mObjectVsBroadPhaseLayerFilter = new Jolt.ObjectVsBroadPhaseLayerFilterTable(bpInterface, 2, objectFilter, 2);

const jolt = new Jolt.JoltInterface(settings);
Jolt.destroy(settings);
const bodies = jolt.GetPhysicsSystem().GetBodyInterface();

// A static floor
const floorSettings = new Jolt.BodyCreationSettings(
  new Jolt.BoxShape(new Jolt.Vec3(10, 0.5, 10), 0.05, null),
  new Jolt.RVec3(0, -0.5, 0), Jolt.Quat.prototype.sIdentity(),
  Jolt.EMotionType_Static, LAYER_NON_MOVING);
bodies.AddBody(bodies.CreateBody(floorSettings).GetID(), Jolt.EActivation_DontActivate);
Jolt.destroy(floorSettings);

// A falling ball
const ballSettings = new Jolt.BodyCreationSettings(
  new Jolt.SphereShape(0.5, null),
  new Jolt.RVec3(0, 4, 0), Jolt.Quat.prototype.sIdentity(),
  Jolt.EMotionType_Dynamic, LAYER_MOVING);
const ball = bodies.CreateBody(ballSettings);
Jolt.destroy(ballSettings);
bodies.AddBody(ball.GetID(), Jolt.EActivation_Activate);

function frame() {
  jolt.Step(1 / 60, 1);
  console.log(ball.GetPosition().GetY());
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

### Without `await`

`initJolt()` returns a promise so code written for JoltPhysics.js runs unchanged, but loading is synchronous. `initJoltSync()` returns the same module directly:

```ts
import { initJoltSync } from '@nativescript/canvas-jolt';

const Jolt = initJoltSync();
```

## API

Every class, method, attribute, enum and helper from JoltPhysics.js is available under the same name, generated from the same `JoltJS.idl`. The [JoltPhysics.js examples](https://jrouwe.github.io/JoltPhysics.js/) and the [Jolt documentation](https://jrouwe.github.io/JoltPhysics/) apply as written. Types ship with the package: `import type { Jolt } from '@nativescript/canvas-jolt'`.

## Rendering with Three.js

Jolt only simulates. Copy each body's pose to its mesh after every `Step`:

```ts
function frame() {
  jolt.Step(1 / 60, 1);
  for (const { body, mesh } of pairs) {
    const p = body.GetPosition();
    mesh.position.set(p.GetX(), p.GetY(), p.GetZ());
    const q = body.GetRotation();
    mesh.quaternion.set(q.GetX(), q.GetY(), q.GetZ(), q.GetW());
  }
  renderer.render(scene, camera);
  requestAnimationFrame(frame);
}
```

Methods that return a value type, such as `GetPosition()` and `GetRotation()`, return the same temporary object on every call, as in JoltPhysics.js. Read what you need from it before calling the same method again.

## Memory

As in JoltPhysics.js, objects you create with `new` live in native memory until you call `Jolt.destroy(obj)`. Destroy settings objects once the body or system is created from them, and the `JoltInterface` when you are done with the world. Objects that Jolt owns, such as bodies returned by `CreateBody`, are freed through Jolt (`RemoveBody` and `DestroyBody`).

`Jolt.wrapPointer`, `Jolt.getPointer`, `Jolt.castObject`, `Jolt.compare` and `Jolt.NULL` behave as in JoltPhysics.js. There is no WebAssembly heap, so `Jolt.HEAPF32` and the other heap views don't exist. To pass raw buffers, such as triangle lists, use:

```ts
const ptr = Jolt._malloc(byteLength);
const floats = new Float32Array(Jolt.memoryView(ptr, byteLength)); // an ArrayBuffer over that memory
// ... fill floats, pass ptr to Jolt ...
Jolt._free(ptr);
```

## Callbacks

Listeners and filters are the JoltPhysics.js `*JS` classes: create one and assign every method it declares.

```ts
const listener = new Jolt.ContactListenerJS();
listener.OnContactValidate = () => Jolt.ValidateResult_AcceptAllContactsForThisBodyPair;
listener.OnContactAdded = (body1, body2, manifold, settings) => {
  const a = Jolt.wrapPointer(body1, Jolt.Body);
  const b = Jolt.wrapPointer(body2, Jolt.Body);
  console.log(`contact between ${a.GetID().GetIndex()} and ${b.GetID().GetIndex()}`);
};
listener.OnContactPersisted = () => {};
listener.OnContactRemoved = () => {};
jolt.GetPhysicsSystem().SetContactListener(listener);
```

Arguments arrive as pointers; wrap them with `Jolt.wrapPointer` as in JoltPhysics.js.

- **Callbacks run on the JavaScript thread.** While any `*JS` object is alive, `Step` runs its jobs on the calling thread so callbacks can run. Destroy listeners you no longer need to get multithreaded stepping back.
- **Exceptions propagate.** An exception thrown in a callback stops further callbacks for that call, and is rethrown from the call that triggered it, such as `Step` or `CastRay`.

## Differences from JoltPhysics.js

- **No WebAssembly heap.** See [Memory](#memory).
- **Errors throw.** Calling a method on a destroyed or `null` object throws a JavaScript `Error` instead of crashing.
- **Fast calls on Android.** Calls that can't reach JavaScript, which covers most getters, setters and math, use V8 fast API calls once they are optimized.
- **`initJolt` options are ignored.** There is no WebAssembly module to configure, and `initJoltSync()` loads without a promise.

## Platform notes

| Platform | Native library |
| --- | --- |
| iOS, visionOS, tvOS, Mac Catalyst | `CanvasJolt.xcframework`, through the plugin's Swift package |
| Android | `canvasjolt` AAR (arm64-v8a, armeabi-v7a, x86, x86_64) |
| Windows, Xbox, Linux | `canvasjolt.node` (Node-API) |
