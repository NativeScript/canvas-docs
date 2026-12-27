---
title: '@nativescript/canvas-webxr'
description: The WebXR Device API for VR and AR on Android, iOS, visionOS, Windows and Linux, drawn with WebGL or WebGPU.
---

# @nativescript/<wbr>canvas-webxr

The [WebXR Device API](https://www.w3.org/TR/webxr/) for NativeScript Canvas, with its [Augmented Reality](https://www.w3.org/TR/webxr-ar-module-1/) and [Gamepads](https://www.w3.org/TR/webxr-gamepads-module-1/) modules. Sessions draw with WebGL, WebGL2 or WebGPU.

```bash
npm install @nativescript/canvas-webxr
```

Install the same version of `@nativescript/canvas`.

## Platforms

| Platform | `inline` | `immersive-vr` | `immersive-ar` |
| --- | --- | --- | --- |
| Android | Rotation sensors | OpenXR | OpenXR, on headsets with passthrough or a see-through display |
| iOS | Core Motion | No | ARKit |
| visionOS | Yes | Compositor Services, WebGPU only | No |
| tvOS, Mac Catalyst | Yes | No | No |
| Windows x64 | Yes | OpenXR | OpenXR, on headsets with a see-through display |
| Linux | Yes | OpenXR | OpenXR, on headsets with a see-through display |
| Windows arm64, Xbox | Yes | No | No |

`navigator.xr.isSessionSupported(mode)` answers for the device the app runs on. Without an OpenXR runtime, only `inline` is supported.

Some platforms need [setup](#platform-setup) before an immersive session can start.

## Quick start

[`@nativescript/canvas-polyfill`](/plugins/canvas-polyfill) adds `navigator.xr` and the `XR*` globals when this package is installed.

```ts
import '@nativescript/canvas-polyfill';

const gl = canvas.getContext('webgl2', { xrCompatible: true });
const session = await navigator.xr.requestSession('immersive-vr', {
  optionalFeatures: ['local-floor'],
});
session.updateRenderState({ baseLayer: new XRWebGLLayer(session, gl) });
const space = await session.requestReferenceSpace('local');

session.requestAnimationFrame(function onFrame(time, frame) {
  session.requestAnimationFrame(onFrame);
  const pose = frame.getViewerPose(space);
  if (!pose) return;

  const layer = session.renderState.baseLayer;
  gl.bindFramebuffer(gl.FRAMEBUFFER, layer.framebuffer);
  gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT);
  for (const view of pose.views) {
    const { x, y, width, height } = layer.getViewport(view);
    gl.viewport(x, y, width, height);
    // Draw with view.projectionMatrix and view.transform.inverse.matrix.
  }
});
```

Without the polyfill, import what you need, or call `installWebXRGlobals()` for the same globals:

```ts
import { xr, XRWebGLLayer } from '@nativescript/canvas-webxr';
```

## Input

Controllers, touches and pinches arrive as input sources, with `select` and `squeeze` events on the session:

```ts
session.addEventListener('select', (event) => {
  const pose = event.frame.getPose(event.inputSource.targetRaySpace, space);
  if (pose) {
    // pose.transform.matrix points along the ray.
  }
});
```

| Source | `targetRayMode` |
| --- | --- |
| Headset controllers | `tracked-pointer` |
| Touches on iOS | `screen` |
| Pinches on visionOS | `transient-pointer` |

Controllers also have a `gamepad` with their buttons and axes.

## WebGPU sessions

Request the `webgpu` feature and draw through [`XRGPUBinding`](https://immersive-web.github.io/webxr-webgpu-binding/). Each eye is an array layer of the projection layer's texture.

```ts
const session = await navigator.xr.requestSession('immersive-vr', { requiredFeatures: ['webgpu'] });
const adapter = await navigator.gpu.requestAdapter({ xrCompatible: true });
const device = await adapter.requestDevice();

const binding = new XRGPUBinding(session, device);
const layer = binding.createProjectionLayer({
  colorFormat: binding.getPreferredColorFormat(),
  depthStencilFormat: 'depth24plus',
});
session.updateRenderState({ layers: [layer] });
const space = await session.requestReferenceSpace('local');

session.requestAnimationFrame(function onFrame(time, frame) {
  session.requestAnimationFrame(onFrame);
  const pose = frame.getViewerPose(space);
  if (!pose) return;

  const encoder = device.createCommandEncoder();
  for (const view of pose.views) {
    const image = binding.getViewSubImage(layer, view);
    const eye = image.getViewDescriptor();
    const pass = encoder.beginRenderPass({
      colorAttachments: [{ view: image.colorTexture.createView(eye), loadOp: 'clear', storeOp: 'store' }],
      depthStencilAttachment: {
        view: image.depthStencilTexture.createView(eye),
        depthLoadOp: 'clear',
        depthClearValue: 1,
        depthStoreOp: 'store',
      },
    });
    const { x, y, width, height } = image.viewport;
    pass.setViewport(x, y, width, height, 0, 1);
    // Draw with view.projectionMatrix and view.transform.inverse.matrix.
    pass.end();
  }
  device.queue.submit([encoder.finish()]);
});
```

- `view.projectionMatrix` has WebGPU's depth range, 0 to 1.
- Start each pass with `loadOp: 'clear'`. The texture holds an earlier frame's image until you draw to it.
- A session has one projection layer. The `layers` and `space-warp` features are not supported.

## Platform setup

### Android

The package brings the OpenXR loader and its permissions. Immersive sessions need Android 7.0 (API 24) or later; older devices get inline sessions only.

For a headset to open your app as an immersive one, add this category to the activity's intent filter in `App_Resources/Android/src/main/AndroidManifest.xml`:

```xml
<category android:name="org.khronos.openxr.intent.category.IMMERSIVE_HMD" />
```

On Meta Quest, `immersive-ar` shows the room through the headset's passthrough.

### iOS

`immersive-ar` needs a camera usage description in `App_Resources/iOS/Info.plist`. Without one it reports as not supported.

```xml
<key>NSCameraUsageDescription</key>
<string>Shows 3D objects in your room.</string>
```

The camera shows under the canvas, and the layer's `framebuffer` is `null`. Create the context with `alpha: true` and clear with an alpha of 0, so the camera stays visible.

With WebGPU, configure the canvas before you call `createProjectionLayer()`:

```ts
context.configure({ device, format: binding.getPreferredColorFormat(), alphaMode: 'premultiplied' });
```

### visionOS

Immersive sessions open in a scene of the app. Add `CanvasWebXRSpace()` to `App_Resources/visionOS/src/NativeScriptApp.swift`. Without it `immersive-vr` reports as not supported.

```swift
var body: some Scene {
    NativeScriptMainWindow()
    CanvasWebXRSpace()
}
```

Request the `webgpu` feature, as in [WebGPU sessions](#webgpu-sessions). The app's windows stay in view during the session. The simulator shows one view instead of two.

### Windows

The OpenXR loader ships with the package. Install your headset's OpenXR runtime.

### Linux

Install the loader (`libopenxr-loader1` on Debian and Ubuntu) and a runtime such as Monado.

## Testing without a headset

An emulated headset with two views, a floor and a play area can stand in for the device:

```ts
import { xr } from '@nativescript/canvas-webxr';

xr.__getBackend().setEmulated(true);
const session = await xr.requestSession('immersive-vr');
```
