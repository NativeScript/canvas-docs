---
title: Web API Compatibility
description: Which web Canvas APIs @nativescript/canvas 3.0 supports, which are no-ops, and which are not available yet.
---

# Web API Compatibility

`@nativescript/canvas` 3.0 implements almost all of the modern Canvas API, so most web code runs without changes. This page lists every interface it provides and calls out anything that behaves differently from a browser.

Each entry has one of three statuses:

- **Supported**: behaves as on the web.
- **No-op**: the member exists so web code doesn't throw, but it does nothing.
- **Not yet**: not available in 3.0. Calling a missing method throws a `TypeError`. Assigning a missing property sets a plain JavaScript property that has no effect on drawing.

## Not available yet

Everything else on this page is supported. These are the exceptions:

| API | Status | Workaround |
| --- | --- | --- |
| `postMessage(…, [offscreen])` on Android and iOS | Not yet | Send `OffscreenCanvas._toHandle(offscreen)` instead (see [OffscreenCanvas and Workers](/canvas/guides/offscreen-canvas#rendering-in-a-worker)). Windows supports the transfer list. |
| `canvas.toBlob()` | Not yet | Use `canvas.toDataURL()`, or `OffscreenCanvas.convertToBlob()`. |
| 2D `fontKerning`, `fontStretch`, `fontVariantCaps`, `textRendering` | Not yet | Text is shaped with the font's default kerning and stretch. |
| 2D `lang` | Not yet | |
| 2D `isContextLost()` | Not yet | Listen for `contextlost` where the host fires it (see [Context loss](#context-loss)). |
| `contextlost` / `webglcontextlost` events on iOS and Android | Not yet | They fire on Windows only. WebGL's `isContextLost()` works on every platform. |
| `ImageData` `colorSpace` and `getImageData()` settings | Not yet | Pixel data is always `srgb`. |
| `DOMMatrix`: `inverse()`, `invertSelf()`, `transformPoint()`, `flipX()`, `flipY()`, `isIdentity`, instance `multiply()`, `rotateAxisAngle()`, `rotateFromVector()`, `fromMatrix()`, `fromFloat32Array()`, `fromFloat64Array()`, `toFloat32Array()`, `toFloat64Array()` | Not yet | Use the static `DOMMatrix.multiply(a, b)`, or do the matrix maths in JavaScript. |
| `DOMPoint`, `DOMMatrixReadOnly`, `DOMRect` | Not yet | |
| `canvas.captureStream()` | Not planned | NativeScript has no `MediaStream`. |

## Canvas element

| Member | Status |
| --- | --- |
| `width`, `height` | Supported. These are pixels. CSS `width` / `height` set on the view are in dip. |
| `getContext()` with `'2d'`, `'bitmaprenderer'`, `'webgl'`, `'experimental-webgl'`, `'webgl2'`, `'webgpu'` | Supported |
| `toDataURL(type?, quality?)` | Supported |
| `transferControlToOffscreen()` | Supported |
| `getBoundingClientRect()`, `clientWidth`, `clientHeight` | Supported |
| `addEventListener()`, `removeEventListener()`, `dispatchEvent()` | Supported. See [Events and Input](/canvas/events). |
| `setPointerCapture()`, `releasePointerCapture()` | Supported |
| `requestPointerLock()` | Windows and Linux. See [Pointer lock](/canvas/events#pointer-lock). |
| CSS `cursor` (`canvas.style.cursor`) | Windows and Linux. See [Cursor](/canvas/events#cursor). |
| `content="drawable"`, `drawElementImage()`, `requestPaint()`, `captureElementImage()` and the rest of HTML-in-Canvas | iOS, Android, Windows and Linux. See [Drawing Views into a Canvas](/canvas/guides/html-in-canvas). |
| `toBlob()` | Not yet |
| `captureStream()` | Not planned |

## Events

| Feature | Status |
| --- | --- |
| Pointer, touch, mouse and `wheel` events | Supported. See [Events and Input](/canvas/events). |
| `pointerType` `'mouse'` and `'pen'`, hover moves, `pointerover` / `pointerenter` | Windows and Linux. iOS and Android report every pointer as `'touch'`. |
| `keydown` / `keyup` reaching `document` and `window` | Windows and Linux. tvOS delivers remote presses to the canvas. |
| `document.pointerLockElement`, `document.exitPointerLock()`, `pointerlockchange`, `pointerlockerror` | Windows and Linux, with the polyfill |
| `MouseEvent` `shiftKey`, `altKey`, `metaKey` | Supported. Before 3.0.25, a constructed `MouseEvent` copied `ctrlKey` into all three. |

## CanvasRenderingContext2D

### State, styles and compositing

All supported:

- `save()`, `restore()` and `reset()`
- `fillStyle`, `strokeStyle`
- `globalAlpha`, `globalCompositeOperation`
- `filter`
- `imageSmoothingEnabled`, `imageSmoothingQuality`
- `shadowBlur`, `shadowColor`, `shadowOffsetX`, `shadowOffsetY`
- `lineWidth`, `lineCap`, `lineJoin`, `miterLimit`
- `setLineDash()`, `getLineDash()`, `lineDashOffset`
- `getContextAttributes()`, `canvas`

Colours accept every CSS colour syntax, including `hsl()`, `hwb()`, `lab()`, `lch()`, `oklab()`, `oklch()` and `color()`.

### Context attributes

`alpha`, `colorSpace`, `willReadFrequently` and `desynchronized` are supported. `threaded` is a NativeScript extra. See [Rendering Contexts](/canvas/rendering-contexts) and [Threaded rendering](/canvas/performance#threaded-rendering).

### Paths and drawing

All supported:

- `beginPath()`, `closePath()`, `moveTo()`, `lineTo()`
- `bezierCurveTo()`, `quadraticCurveTo()`
- `arc()`, `arcTo()`, `ellipse()`
- `rect()`, `roundRect()`
- `fill()`, `stroke()` and `clip()`, each with or without a `Path2D` and with a fill rule
- `isPointInPath()`, `isPointInStroke()`
- `fillRect()`, `strokeRect()`, `clearRect()`
- `drawImage()`, in all three forms
- `drawElementImage()`, in all four forms (see [Drawing Views into a Canvas](/canvas/guides/html-in-canvas))

### Text

| Member | Status |
| --- | --- |
| `fillText()`, `strokeText()`, `measureText()` | Supported |
| `font`, `textAlign`, `textBaseline`, `direction` | Supported |
| `letterSpacing`, `wordSpacing` | Supported |
| `fontKerning`, `fontStretch`, `fontVariantCaps`, `textRendering` | Not yet |
| `lang` | Not yet |

`TextMetrics` returns every field: `width`, the `actualBoundingBox*` and `fontBoundingBox*` values, `emHeightAscent`, `emHeightDescent`, `hangingBaseline`, `alphabeticBaseline` and `ideographicBaseline`.

### Gradients, patterns and transforms

All supported:

- `createLinearGradient()`, `createRadialGradient()`, `createConicGradient()` and `CanvasGradient.addColorStop()`
- `createPattern()` and `CanvasPattern.setTransform()`
- `translate()`, `rotate()`, `scale()`, `transform()`
- `setTransform()`, `getTransform()`, `resetTransform()`

### Pixels

| Member | Status |
| --- | --- |
| `createImageData()`, `getImageData()`, `putImageData()` (including the dirty rect) | Supported |
| `new ImageData(width, height)`, `new ImageData(data, width, height?)` | Supported |
| `ImageData.colorSpace` and the `settings` argument | Not yet. Data is always `srgb`. |

### No-ops

| Member | Why |
| --- | --- |
| `drawFocusIfNeeded()`, `scrollPathIntoView()` | There is no DOM focus or scroll model. |
| `addHitRegion()`, `removeHitRegion()`, `clearHitRegions()` | Removed from the specification. They exist only so older code doesn't throw. |

### Context loss

| Member | Status |
| --- | --- |
| `isContextLost()` | Not yet |
| `contextlost` / `contextrestored` events | Windows only |

## Path2D

| Member | Status |
| --- | --- |
| `new Path2D()`, `new Path2D(path)`, `new Path2D(svgPathData)` | Supported |
| `addPath()`, `moveTo()`, `lineTo()`, `closePath()`, `bezierCurveTo()`, `quadraticCurveTo()`, `arc()`, `arcTo()`, `ellipse()`, `rect()`, `roundRect()` | Supported |

## DOMMatrix

| Member | Status |
| --- | --- |
| `a`–`f`, `m11`–`m44`, `is2D` | Supported |
| `translate()`, `scale()`, `scaleNonUniform()`, `rotate()`, `skewX()`, `skewY()` and their `*Self()` forms | Supported |
| `multiplySelf()`, `preMultiplySelf()`, `setIdentity()`, `clone()` | Supported |
| `toJSON()`, `toString()` | Supported |
| Static `multiply()`, `translation()`, `scaling()`, `rotationX()`, `rotationY()`, `rotationZ()` | Supported. These are NativeScript extras. |
| `inverse()`, `invertSelf()`, `transformPoint()`, `flipX()`, `flipY()`, `isIdentity`, `multiply()`, `rotateAxisAngle()`, `rotateFromVector()` | Not yet |
| `fromMatrix()`, `fromFloat32Array()`, `fromFloat64Array()`, `toFloat32Array()`, `toFloat64Array()` | Not yet |

## ImageBitmap

| Member | Status |
| --- | --- |
| `createImageBitmap()` with every `ImageBitmapOptions` field (`imageOrientation`, `premultiplyAlpha`, `colorSpaceConversion`, `resizeWidth`, `resizeHeight`, `resizeQuality`) | Supported. The global `createImageBitmap` comes from [`@nativescript/canvas-polyfill`](/plugins/canvas-polyfill). |
| `width`, `height`, `close()` | Supported |
| `ImageBitmapRenderingContext.transferFromImageBitmap()` | Supported. Only the `alpha` attribute applies. |

See [Images and ImageBitmap](/canvas/guides/images-and-bitmaps) for the sources you can create a bitmap from.

## OffscreenCanvas

| Member | Status |
| --- | --- |
| `new OffscreenCanvas(width, height)`, `width`, `height` | Supported |
| `getContext()` with `'2d'`, `'bitmaprenderer'`, `'webgl'`, `'webgl2'`, `'webgpu'` | Supported |
| `transferToImageBitmap()`, `convertToBlob()` | Supported |
| `updateElementGeometry()`, `clearElementGeometry()`, `getElementImageDefaultSize()` with an `ElementImage` | Supported. See [Keeping a snapshot](/canvas/guides/html-in-canvas#keeping-a-snapshot). |
| `contextlost` / `contextrestored` events | Supported where the host fires them |
| As an image source for `drawImage()`, `createPattern()`, `createImageBitmap()`, `texImage2D()`, `texSubImage2D()` and `copyExternalImageToTexture()` | Supported, with every context type |
| Moving to a Worker | Supported, with every context type. On Android and iOS, send a handle from `OffscreenCanvas._toHandle()`; Windows also takes a `postMessage` transfer list. See [OffscreenCanvas and Workers](/canvas/guides/offscreen-canvas). |

## WebGL and WebGL 2

The full WebGL 1 and WebGL 2 APIs are supported, including `isContextLost()`. iOS, tvOS, Android, Windows and Linux all provide them. visionOS and Mac Catalyst don't.

`getSupportedExtensions()` reports what the device offers. Since 3.0.27 it returns WebGL extension names on every platform, not the driver's GL extension strings. `getExtension()` returns an object for these, when the device supports them:

`ANGLE_instanced_arrays`, `EXT_blend_minmax`, `EXT_color_buffer_float`, `EXT_color_buffer_half_float`, `EXT_disjoint_timer_query`, `EXT_disjoint_timer_query_webgl2`, `EXT_sRGB`, `EXT_shader_texture_lod`, `EXT_texture_compression_bptc`, `EXT_texture_filter_anisotropic`, `KHR_parallel_shader_compile`, `OES_element_index_uint`, `OES_fbo_render_mipmap`, `OES_standard_derivatives`, `OES_texture_float`, `OES_texture_float_linear`, `OES_texture_half_float`, `OES_texture_half_float_linear`, `OES_vertex_array_object`, `WEBGL_color_buffer_float`, `WEBGL_compressed_texture_atc`, `WEBGL_compressed_texture_etc`, `WEBGL_compressed_texture_etc1`, `WEBGL_compressed_texture_pvrtc`, `WEBGL_compressed_texture_s3tc`, `WEBGL_compressed_texture_s3tc_srgb`, `WEBGL_depth_texture`, `WEBGL_draw_buffers`, `WEBGL_lose_context`, `WEBGL_multi_draw`

Added in 3.0.27:

- `WEBGL_multi_draw`, on WebGL 1 and WebGL 2.
- `EXT_texture_compression_bptc`, `WEBGL_compressed_texture_s3tc_srgb` and `OES_fbo_render_mipmap`, where the driver has them.
- `EXT_disjoint_timer_query_webgl2` for WebGL 2 timer queries. Before 3.0.27 it returned `null`. Query results are 64-bit, `getParameter` reads `TIMESTAMP_EXT` and `GPU_DISJOINT_EXT`, and `getQuery` reads `QUERY_COUNTER_BITS_EXT`.
- `EXT_disjoint_timer_query` (WebGL 1) now has working `queryCounterEXT`, `isQueryEXT` and `TIMESTAMP_EXT`.

Other behaviour that matches browsers:

- Since 3.0.12, `null` is accepted where browsers accept it. Uniform setters ignore a `null` location, which is what `getUniformLocation` returns for a uniform the shader compiler removed. `delete*()` does nothing with `null`, and `is*()` returns `false`.
- Since 3.0.11, a WebGL 1 context rejects WebGL 2's sized internal formats (such as `RGBA8`) and an `internalformat` that differs from `format`, with `INVALID_ENUM` or `INVALID_OPERATION`, as the WebGL 1 spec requires.
- Since 3.0.25, Android honours the `antialias` attribute. `antialias: false` gets a drawing buffer without samples, and `antialias: true` asks for at least 2 samples and takes the count closest to 4. Before, every Android WebGL canvas got the device's maximum sample count.
- Since 3.0.27, a WebGPU canvas works as a `texImage2D` / `texSubImage2D` source on every platform. Before, only Windows and Linux accepted one.

## WebGPU

The WebGPU API is supported through `navigator.gpu`, which comes from the polyfill: adapters, devices, buffers, textures, samplers, shader modules, render and compute pipelines, bind groups, command encoders, render bundles, query sets, `importExternalTexture()` and `copyExternalImageToTexture()`. It uses Metal on Apple platforms, Vulkan on Android (API 27+) and Linux, and Direct3D 12 on Windows. See [WebGPU Recipes](/canvas/guides/webgpu-recipes).

| Member | Status |
| --- | --- |
| `adapter.info` | Supported since 3.0.11. `info.vendor` is the lowercase vendor name, as browsers report it. |
| `adapter.limits` | Supported. Since 3.0.16, binding limits are capped as browsers cap them: `maxBindingsPerBindGroup` at 1000 and each per-stage binding count at 64, so bind groups sized from them are valid. `requestAdapter({ nativeLimits: true })` (a NativeScript extra) reports the backend's own limits instead. |
| `context.configure()` | Supported. Since 3.0.26, any canvas format is presented, including `bgra8unorm` on Android and `rgba8unorm` on Metal, and the context no longer substitutes another format or `alphaMode` with a warning. |
| `context.getCurrentTexture()` | Returns the same `GPUTexture` object until the frame is presented (since 3.0.11). |
| `GPUColorWrite` | Global since 3.0.11 |
| `GPUTextureUsage.TRANSIENT_ATTACHMENT` | Supported since 3.0.26 |
| `device.queue.drawElementImageToTexture()` | iOS, Android, Windows and Linux. See [Drawing Views into a Canvas](/canvas/guides/html-in-canvas#webgl-and-webgpu). |

## Related docs

- [API Overview](/canvas/api)
- [Rendering Contexts](/canvas/rendering-contexts)
- [Images and ImageBitmap](/canvas/guides/images-and-bitmaps)
- [Events and Input](/canvas/events)
- [Drawing Views into a Canvas](/canvas/guides/html-in-canvas)
- [Upgrading to 3.0](/canvas/upgrading)
