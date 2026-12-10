---
title: Upgrading to 3.0
description: Requirements, breaking changes and behaviour changes when moving from @nativescript/canvas 2.x to 3.0.
---

# Upgrading to 3.0

## Requirements

- **NativeScript 9.1 or later.** 3.x is compiled against the V8 14 engine shipped in the 9.1 runtimes. It cannot load on older runtimes.
- **Upgrade every package together.** The canvas packages share native code and V8 headers, so mixing major versions leads to build or load failures.

| Package | Version |
| --- | --- |
| `@nativescript/canvas`, `canvas-svg`, `canvas-media`, `canvas-polyfill` | 3.x |
| `canvas-three`, `canvas-pixi`, `canvas-chartjs`, `canvas-phaser`, `canvas-phaser-ce`, `canvas-babylon` | 3.x |
| `@nativescript/audio-context` | 2.x |

```bash
ns clean
npm install @nativescript/core@~9.1 @nativescript/canvas@3 @nativescript/canvas-polyfill@3
npm install -D @nativescript/ios@~9.1 @nativescript/android@~9.1
```

## Build changes

- **No Podfile.** The iOS Podfile has been removed, and native code now arrives entirely through Swift Package Manager. If you copied the old `post_install` header-path hook into your app's Podfile, delete it.
- **C++20.** The plugin's `build.xcconfig` now sets `CLANG_CXX_LANGUAGE_STANDARD = c++20`, which V8 14 needs. Any other C++ code in your iOS app target is compiled as C++20 too.
- **Install into the app's own `node_modules`.** The iOS header and Swift package paths are resolved relative to the app. A copy of the plugin hoisted to a workspace root is not found yet.

## New in 3.0

- [tvOS support](/canvas/installation#platform-support), with Siri Remote presses delivered as [keyboard events](/canvas/events#tvos-remote).
- [Windows and Linux support](/canvas/installation#platform-support).
- [Threaded rendering](/canvas/performance#threaded-rendering): 2D and WebGL do their GPU work off the UI thread by default on Android, iOS and Windows.
- [`OffscreenCanvas`](/canvas/guides/offscreen-canvas), including rendering in a Worker.
- [`ImageAsset.toImageSource()` and `toNativeImage()`](/canvas/guides/images-and-bitmaps#showing-an-asset-in-an-image), to show an asset in an `<Image>`.
- The [`bitmaprenderer` context](/canvas/rendering-contexts#bitmaprenderer), and [`createImageBitmap`](/canvas/guides/images-and-bitmaps#createimagebitmap) from any image, canvas, blob or SVG source.
- Zero-copy [video frames in WebGPU](/canvas/guides/webgpu-recipes#_10-video-frames-as-a-texture) on iOS, tvOS and visionOS.
- [`@nativescript/canvas-svg`](/canvas-svg/), rewritten: a live DOM, SMIL and CSS animation, and GPU rendering.
- `ctx.reset()` and `ctx.getContextAttributes()` on the 2D context. `setTransform()` with no arguments resets the transform.
- Large reductions in per-call cost for 2D text, fonts, `save`/`restore` and WebGL. See [Performance](/canvas/performance).
- Lower image memory: encoded images stay encoded, V8 sees the native size of images, and unused GPU resources are freed. See [Memory](/canvas/performance#memory).

## Behaviour changes

Most of these are spec fixes: the canvas now behaves like a browser where it previously did not. Check your app for each one.

### Threading

- **2D and WebGL run their GPU work on another thread by default** on Android, iOS and Windows. Your code doesn't change, but calls that need a result wait for that thread: 2D readbacks (`getImageData`, `toDataURL`, using the canvas as an image) and WebGL calls that return a value (`getError`, `getParameter`, `readPixels` and so on). Remove `getError` checks from hot paths. To go back to the 2.x behaviour, pass `threaded: false` to `getContext`, or set `Canvas.threaded2D` / `Canvas.threadedWebGL` to `false`. See [Threaded rendering](/canvas/performance#threaded-rendering).
- **`requestAnimationFrame` waits for slow canvases.** While a canvas has a frame that hasn't reached the screen, callbacks are held back by a frame, as in a browser. A scene that can't keep up now runs at a lower, steady frame rate instead of queueing frames.

### Canvas 2D

- **Invalid arguments now throw, as they do in browsers.** A negative radius in `arc`, `ellipse` or `createRadialGradient`, an `addColorStop` offset outside 0 to 1 or with an unparseable colour, and a zero-sized `getImageData` or `createImageData` all throw `IndexSizeError` or `SyntaxError`.
- **Invalid values are ignored instead of applied.** This covers non-finite transform and shadow values; a `lineWidth` or `miterLimit` that is zero or less, NaN or infinite; a non-finite `lineDashOffset`; dash lists with negative entries; and invalid `filter`, `letterSpacing`, `wordSpacing` or `direction` values.
- **Setting `canvas.width` or `canvas.height` resets the context.** It clears the pixels and restores every 2D state to its default (transform, styles, font, dashes and the save stack), as on the web. Changing the layout size does not reset.
- **`setLineDash`, `roundRect` with a radii array, and WebGL2 `drawBuffers` now work on iOS.** In 2.x they did nothing, so drawings that used them will look different.
- `isPointInStroke` now tests the stroked outline (in 2.x it always returned `false`), and `isPointInPath` uses device-space coordinates.
- `globalAlpha` is preserved when `fillStyle` is set later.
- Patterns and filters fade out at their edges instead of smearing.
- The `fillStyle` and `strokeStyle` getters return the same `CanvasGradient` or `CanvasPattern` object you set.
- `createPattern(img, null)` and `createPattern(img, '')` mean `'repeat'`.
- `measureText('')` returns a `TextMetrics` object instead of `undefined`.
- On iOS, `getContext('2d')` returns `null` once the canvas already has a WebGPU context. Android already behaved this way.
- On Android, a canvas you never clear keeps what it drew in earlier frames, as on the web. In 2.x it showed only the latest frame.
- `putImageData` with a dirty rectangle reads the right rows, and `ctx.reset()` also drops clips and the save stack.

### WebGL

- `clear()` respects the scissor rectangle.
- `getFragDataLocation` returns `-1` rather than `null` for an unknown name. Update any `=== null` checks.
- `getParameter` returns values for WebGL2-only parameters, where it used to return an object.
- `getParameter(FRAMEBUFFER_BINDING)` (and `READ_FRAMEBUFFER_BINDING`, `PIXEL_PACK_BUFFER_BINDING`) returns the object you bound, or `null`. Saving and restoring a binding now works.
- `deleteProgram` deletes the program. In 2.x it deleted a framebuffer with the same number, which could leave the canvas drawing into nothing.
- `bindVertexArrayOES(null)` unbinds, `bindTransformFeedback` binds, and `clearBuffer*` takes the buffer enum.
- iOS WebGL no longer uses a `GLKView`. If your native code reaches into the view, `CanvasGLKView` is now `CanvasGLView` and `NSCCanvas.getGlViewPtr()` is now `getGlLayerPtr()`. Depth and stencil are discarded after each frame unless `preserveDrawingBuffer` is set, as before.

### WebGPU

- Missing depth and stencil load/store ops are no longer filled in. Give the ops for each aspect your format has: depth-only formats such as `depth24plus` take only `depthLoadOp` and `depthStoreOp`. This fixes the blank canvas that 2.x showed for depth-only formats. See [recipe 9](/canvas/guides/webgpu-recipes#_9-depth-attachments).
- `setIndexBuffer` treats any format other than `'uint16'` as `'uint32'`.
- The `subgroups` feature is no longer advertised, because the shader compiler can't enable it yet.

### Images

- `createImageBitmap` rejects sources it does not recognise, and bytes it can't decode, instead of never resolving or resolving with an empty bitmap.
- With the polyfill, an `<img>` whose bytes are not an image fires `error` instead of `load`.
- Semi-transparent images drawn scaled in 2D are now filtered premultiplied, which removes a dark halo at their edges. Images with an embedded colour profile are colour-managed when drawn in 2D. Pixel data read back (`getImageData`, WebGL and WebGPU uploads) is unchanged.
- `ImageBitmap.close()` detaches the bitmap, so its `width` and `height` become `0`.
- `resizeHeight` is honoured. In 2.x it was overwritten with `resizeWidth`.
- An `ImageAsset` is no longer kept alive forever once it has loaded. Hold a reference for as long as you need it.

### Framework adapters

- **Chart.js and Pixi size canvases in CSS pixels.** In 2.x the device pixel ratio was applied twice. Remove any workaround, such as `devicePixelRatio: 1` or dividing sizes by `Screen.mainScreen.scale`. With Pixi, pass `width: canvas.clientWidth`, `height: canvas.clientHeight` and `resolution: devicePixelRatio`.

### Polyfill

- `window.addEventListener`, `clearTimeout`, `clearInterval`, `matchMedia` and `devicePixelRatio`, as well as `document.hidden`, `document.visibilityState`, `element.dataset` and `style.setProperty`, are all installed now. You can remove any shims you wrote for them.
- On tvOS, `localStorage`, blobs and downloaded images are stored in `Library/Caches` instead of `Documents`.

### canvas-svg

- The package has been rewritten. See [canvas-svg](/canvas-svg/).
- `initialSVG` and the XMLSerializer-based internals have been removed.
- A document without a `viewBox` no longer gets `viewBox="0 0 100 100"` invented for it. Percentage sizes resolve against the view, and a document larger than its view is scaled down to fit.
- Views with the same `src` now share one document and one animation clock. Set `shareSrc="false"` on any view that needs its own copy.
- CSS animations can be started by any selector, not only `#id`. CSS kept outside the SVG goes in the new [`stylesheet`](/canvas-svg/guides/styling) property.

## Changes in 3.0.x releases

These changed after 3.0.0. If you are moving from an earlier 3.0 release, check the ones newer than your version.

### Canvas size

Since 3.0.25, once your app sets `canvas.width` or `canvas.height`, CSS `width` and `height` only size the view. Before, every CSS size change also resized the drawing buffer, which cleared it. Because a canvas starts with `width: 100%`, attaching a canvas you had already sized replaced its bitmap.

- A canvas whose `width` and `height` you never set still sizes its drawing buffer from its layout. Percentage values don't count as setting them.
- When one CSS axis is `auto`, the view takes that axis from the drawing buffer's aspect ratio, as a `<canvas>` does in a browser, unless its parent gives it an exact size on that axis. A canvas's `height` is `auto` by default.

If you relied on CSS to resize the drawing buffer after setting `width` or `height`, set `width` and `height` again when the layout changes:

```ts
import { Screen } from '@nativescript/core';

canvas.on('layoutChanged', () => {
  const dpr = Screen.mainScreen.scale;
  canvas.width = canvas.clientWidth * dpr;
  canvas.height = canvas.clientHeight * dpr;
});
```

### Platforms and installation

- **3.0.5:** Mac Catalyst builds, Metal only. See [Platform support](/canvas/installation#platform-support).
- **3.0.6:** the iOS, tvOS and visionOS framework is no longer in the npm package. Swift Package Manager downloads it from the GitHub release on the app's first build.
- **3.0.24:** [Xbox support](/canvas/installation#xbox).
- **3.0.27:** Linux renders 2D and WebGL on their own threads by default, as Android, iOS and Windows do. Pass `threaded: false`, or set `Canvas.threaded2D` / `Canvas.threadedWebGL` to `false`, to opt out. See [Threaded rendering](/canvas/performance#threaded-rendering).
- **3.0.27:** Linux sizes the drawing buffer from the window's fractional scale (GTK 4.12+). Before, a 1.5x display rendered at 2x. The polyfill's `devicePixelRatio` on Linux now reports fractional scales too, where `Screen.mainScreen.scale` is `1`.

### Input on Windows and Linux

- **3.0.14:** keys reach `document` and `window` listeners whatever has focus, after the focused canvas. Each key is raised once: the canvas's own key handlers were removed, because they raised `keydown` a second time. See [Keyboard](/canvas/events#keyboard).
- **3.0.14:** a mouse or pen raises hover moves, `pointerover` and `pointerenter`. Lifting it no longer raises `pointerout` and `pointerleave`. Those wait until it leaves the canvas. See [Mouse and pen](/canvas/events#mouse-and-pen-on-windows-and-linux).
- **3.0.27:** on Linux, a focused canvas no longer swallows every key. Only keys whose listener calls `preventDefault()` are kept from the window, so app shortcuts work.

### 2D

- **3.0.25:** a 2D `Canvas` smaller than 128x129 pixels rasterizes on the CPU. Set `Canvas.accelerateSmallCanvases = true` to keep it on the GPU. See [Small 2D canvases](/canvas/performance#small-2d-canvases).
- **3.0.27:** `drawImage` and `createPattern` with a WebGL canvas draw it upright. Before, they drew it upside down, so remove any flip you added to compensate.
- **3.0.27:** `createImageBitmap` keeps translucent pixels at the right brightness. Before, its premultiplied pixels were treated as unpremultiplied, so translucent bitmaps drew darker.

### WebGL

- **3.0.11:** WebGL 1 rejects WebGL 2's sized internal formats and mismatched `internalformat` / `format` pairs, as the spec requires.
- **3.0.12:** `null` is accepted where browsers accept it, for example a `null` uniform location.
- **3.0.25:** Android honours `antialias`. `antialias: false` now really has no multisampling, which can make edges look harder than before.
- **3.0.27:** `getSupportedExtensions()` returns WebGL extension names on every platform. `EXT_disjoint_timer_query_webgl2` returns an extension where the driver supports timer queries, instead of always returning `null`.
- **3.0.27:** `texImage2D` with `LUMINANCE` or `LUMINANCE_ALPHA` from an image takes the red channel, as WebGL does. Before, it took a weighted sum of the colour channels.

See [WebGL and WebGL 2](/canvas/compatibility#webgl-and-webgl-2) for the full list.

### WebGPU

- **3.0.11:** `getCurrentTexture()` returns the same object until the frame is presented, `adapter.info` exists, and `GPUColorWrite` is a global.
- **3.0.16:** `adapter.limits` caps binding counts as browsers do. Request `{ nativeLimits: true }` from `requestAdapter` if you need the backend's own limits.
- **3.0.26:** `configure()` uses the format and `alphaMode` you pass. Before, Android replaced `bgra8unorm` with `rgba8unorm`, Apple platforms replaced formats the surface lacked, and render pipeline targets on Android were rewritten from `bgra8unorm` to `rgba8unorm`. Make your pipeline targets match the format you configure, or use `navigator.gpu.getPreferredCanvasFormat()` for both.
- **3.0.26:** `unmap()` and `destroy()` reject a pending `mapAsync()` with `AbortError`.

### Polyfill

- **3.0.17:** on Windows and Linux, `innerWidth` and `innerHeight` follow the window after it is resized, maximized or made full screen. Before, they could stay at the screen's defaults.

### canvas-svg

- **3.0.25:** on Android, `Svg.fromSrc` rejects markup that fails to rasterize, instead of resolving with empty data.
