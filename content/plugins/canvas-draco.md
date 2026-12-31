---
title: '@nativescript/canvas-draco'
description: Draco mesh compression with the draco3d API, running natively on iOS, visionOS, tvOS, Mac Catalyst, Android, Windows, Xbox and Linux.
---

# @nativescript/<wbr>canvas-draco

[Draco](https://github.com/google/draco) mesh decoding and encoding with the same API as [draco3d](https://www.npmjs.com/package/draco3d). It runs as native code instead of WebAssembly. That matters on iOS, where V8 runs without a JIT and has no WebAssembly, so draco3d's wasm build can't load.

```bash
npm install @nativescript/canvas-draco
```

It runs on iOS, visionOS, tvOS, Mac Catalyst, Android, Windows, Xbox and Linux. It matches the API of draco3d 1.5.9.

There are no decoder files to download or bundle, whichever engine you use.

## Three.js

Import `DRACOLoader` from this package instead of from `three/examples`. It is three's own loader, decoding on native threads in place of web workers.

```ts
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader';
import { DRACOLoader } from '@nativescript/canvas-draco/three';

const loader = new GLTFLoader().setDRACOLoader(new DRACOLoader());
const { scene } = await loader.loadAsync('https://example.com/model.glb');
```

`setDecoderPath`, `setDecoderConfig` and `setWorkerLimit` are accepted and have no effect.

## Babylon.js

Set the configurations before you load a model:

```ts
import { DracoDecoder, DracoEncoder } from '@babylonjs/core';
import { decoderConfiguration, encoderConfiguration } from '@nativescript/canvas-draco/babylon';

DracoDecoder.DefaultConfiguration = decoderConfiguration;
DracoEncoder.DefaultConfiguration = encoderConfiguration;
```

The `babylonjs` package works the same way.

## PlayCanvas

Call this package's `dracoInitialize` in place of PlayCanvas's:

```ts
import * as pc from 'playcanvas';
import { dracoInitialize } from '@nativescript/canvas-draco/playcanvas';

dracoInitialize();
```

::: warning
Load PlayCanvas with `import`. `require('playcanvas')` gives you a second copy of the engine, which this call does not reach.
:::

## Decoding without an engine

`decodeGeometry` decodes on a native thread and hands its buffers over without copying them:

```ts
import { decodeGeometry } from '@nativescript/canvas-draco';

const { index, attributes } = await decodeGeometry(bytes, {
  attributeIDs: { position: 'POSITION', normal: 'NORMAL' },
  attributeTypes: { position: 'Float32Array', normal: 'Float32Array' },
});
```

- `bytes` is the `.drc` file, or the compressed buffer view of a glTF model.
- `index.array` is a `Uint32Array`. `index` is `null` for a point cloud.
- Each entry of `attributes` has a `name`, `array`, `count`, `itemSize` and `stride`.

The options are those of the decode tasks in three's `DRACOLoader`. To look attributes up by their unique id, as glTF does, pass numbers in `attributeIDs` and set `useUniqueIDs: true`.

## The draco3d API

Every class, method and enum of draco3d is available under the same name, generated from the same IDL files. Existing code runs as written.

### Decoding

```ts
import { createDecoderModule } from '@nativescript/canvas-draco';

const draco = await createDecoderModule({});
const decoder = new draco.Decoder();
const mesh = new draco.Mesh();

const status = decoder.DecodeArrayToMesh(bytes, bytes.length, mesh);
if (!status.ok()) {
  throw new Error(status.error_msg());
}

const index = new Uint32Array(mesh.num_faces() * 3);
decoder.GetTrianglesUInt32Array(mesh, index.byteLength, index);

const position = decoder.GetAttribute(mesh, decoder.GetAttributeId(mesh, draco.POSITION));
const positions = new Float32Array(mesh.num_points() * 3);
decoder.GetAttributeDataArrayForAllPoints(mesh, position, draco.DT_FLOAT32, positions.byteLength, positions);

draco.destroy(mesh);
draco.destroy(decoder);
```

This passes typed arrays where draco3d takes a pointer, which fills them directly. Pointers work too, with `_malloc`, `_free` and the `HEAP` views used as in draco3d.

### Encoding

```ts
import { createEncoderModule } from '@nativescript/canvas-draco';

const draco = await createEncoderModule({});
const encoder = new draco.Encoder();
const builder = new draco.MeshBuilder();
const mesh = new draco.Mesh();

builder.AddFacesToMesh(mesh, index.length / 3, index);
builder.AddFloatAttributeToMesh(mesh, draco.POSITION, positions.length / 3, 3, positions);

encoder.SetAttributeQuantization(draco.POSITION, 14);
encoder.SetSpeedOptions(5, 5);

const output = new draco.DracoInt8Array();
const size = encoder.EncodeMeshToDracoBuffer(mesh, output);
if (size === 0) {
  throw new Error('Encoding failed');
}

const bytes = new Uint8Array(size);
for (let i = 0; i < size; i++) {
  bytes[i] = output.GetValue(i);
}

draco.destroy(output);
draco.destroy(mesh);
draco.destroy(builder);
draco.destroy(encoder);
```

### Libraries that import draco3d

Alias the package in `webpack.config.js`:

```js
webpack.chainWebpack((config) => {
  config.resolve.alias.set('draco3d', '@nativescript/canvas-draco');
});
```

## Performance

Median time to decode every mesh of the three.js example model LittlestTokyo. Lower is better.

| | draco3d wasm | draco3d JS | This package, draco3d API | `decodeGeometry` |
| --- | --- | --- | --- | --- |
| iOS simulator | not available | 12,826 ms | 87 ms | 24 ms |
| Android emulator (x86_64) | 132 ms | 331 ms | 104 ms | 34 ms |
| Linux x64 | 115 ms | 316 ms | 89 ms | 33 ms |

The first three columns use one thread. `decodeGeometry` uses up to four, and takes about 1 ms or less of the JavaScript thread for the whole model. The three.js, Babylon.js and PlayCanvas integrations decode this way.

## Differences from draco3d

- **Objects are ids.** An object's `ptr` is an id, not a memory address. The heap holds only what you put there and what methods write to it.
- **Errors throw.** Using a destroyed or `null` object throws a JavaScript `Error`. Destroying an object twice does nothing.
- **Invalid geometry fails to encode.** Encoding returns 0 for geometry that draco3d would read out of bounds, such as faces that refer to missing points.
- **Module options are ignored.** `wasmBinary` and `locateFile` have no effect.
- **Fast calls on Android.** Methods that don't take or return a string use V8 fast API calls.

## Platform notes

| Platform | Native library |
| --- | --- |
| iOS, visionOS, tvOS, Mac Catalyst | `CanvasDraco.xcframework`, through the plugin's Swift package |
| Android | `canvasdraco` AAR (arm64-v8a, armeabi-v7a, x86, x86_64) |
| Windows, Xbox, Linux | `canvasdraco.node` (Node-API) |
