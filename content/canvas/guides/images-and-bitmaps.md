---
title: Images and ImageBitmap
description: Load images with ImageAsset, create ImageBitmaps from any source, and use canvases as image sources.
---

# Images and ImageBitmap

## Loading images with ImageAsset

`ImageAsset` is the canvas image type. Every loader comes in a synchronous version and a Promise version:

| Source | Sync | Async |
| --- | --- | --- |
| URL | `fromUrlSync(url)` | `fromUrl(url)` |
| File (`~/` for the app folder) | `fromFileSync(path)` | `fromFile(path)` |
| Encoded bytes (PNG, JPEG, ...) | `loadFromEncodedBytesSync(bytes)` | `loadFromEncodedBytes(bytes)` |
| Raw RGBA pixels | `loadFromBytesSync(w, h, bytes)` | `loadFromBytes(w, h, bytes)` |
| `UIImage` / `android.graphics.Bitmap` | `loadFromNativeSync(image)` | `loadFromNative(image)` |
| SVG (needs [`@nativescript/canvas-svg`](/canvas-svg/)) | `loadSvgSync(src, opts?)` | `loadSvg(src, opts?)` |

```ts
import { ImageAsset } from '@nativescript/canvas';

const asset = new ImageAsset();
await asset.fromFile('~/assets/sprite.png');
ctx.drawImage(asset, 0, 0);
```

To save an asset, use `save(path, ImageAssetSaveFormat.PNG)` or `saveSync`. The supported formats are `JPG`, `PNG`, `ICO`, `BMP` and `TIFF`.

An asset loaded from a file, URL or encoded bytes keeps its compressed bytes and decodes them when needed, so it takes far less memory than its pixels would. It is still decoded once while loading, so a broken image fails at load time. See [Memory](/canvas/performance#memory).

### Showing an asset in an `Image`

`toImageSource()` returns a `@nativescript/core` `ImageSource`, which you can show in an `<Image>`:

```ts
const asset = new ImageAsset();
await asset.fromUrl('https://example.com/photo.jpg');

image.imageSource = await asset.toImageSource();
```

To get the platform's own image type instead, use `toNativeImage()`:

| Platform | Returns |
| --- | --- |
| Android | `android.graphics.Bitmap` (ARGB_8888) |
| iOS, tvOS, visionOS | `UIImage` |
| Windows | `WriteableBitmap` |
| Linux | `GdkTexture` |

Both have sync versions, `toImageSourceSync()` and `toNativeImageSync()`. The async versions decode off the main thread. They return `null` if the asset has no pixels.

## createImageBitmap

With [`@nativescript/canvas-polyfill`](/plugins/canvas-polyfill) installed, the global `createImageBitmap` works as it does on the web:

```ts
const bitmap = await createImageBitmap(asset);
const cropped = await createImageBitmap(asset, 0, 0, 64, 64);
const thumb = await createImageBitmap(asset, { resizeWidth: 128, resizeQuality: 'high' });
```

Without the polyfill, use the equivalent static methods:

```ts
import { ImageBitmap } from '@nativescript/canvas';

const bitmap = await ImageBitmap.createFrom(asset);
const cropped = await ImageBitmap.createFromRect(asset, 0, 0, 64, 64);
```

### Accepted sources

- `Canvas` and `OffscreenCanvas` (any context type)
- `ImageBitmap`, `ImageAsset` and `ImageData`
- `Blob`, `ArrayBuffer` or a typed array holding encoded image bytes
- The polyfill's `<img>` and `<canvas>` elements
- `Svg` views and SVG elements, when [`@nativescript/canvas-svg`](/canvas-svg/guides/canvas-integration) is installed
- Since 3.0.27, a [`@nativescript/canvas-media`](/plugins/canvas-media) `Video` view or the polyfill's `<video>` element (its current frame), and a `VideoFrame`. A video with no frame yet rejects with `InvalidStateError`.

### Options

| Option | Values |
| --- | --- |
| `imageOrientation` | `'flipY'` |
| `premultiplyAlpha` | `'premultiply'`, `'none'` |
| `colorSpaceConversion` | `'none'` |
| `resizeWidth`, `resizeHeight` | number |
| `resizeQuality` | `'pixelated'`, `'low'` (default), `'medium'`, `'high'` |

The promise rejects if the source isn't recognised or its bytes can't be decoded, so you can catch the error and retry.

On Android, since 3.0.7, bytes that Skia can't decode, such as WebP and HEIF images, are decoded by the system decoder instead, and every option still applies.

Call `bitmap.close()` to release a bitmap early. After that, its `width` and `height` are `0`, and using it throws `InvalidStateError`.

To show a bitmap without copying it, present it with a [`bitmaprenderer`](/canvas/rendering-contexts#bitmaprenderer) context.

## Canvas as an image source

You can pass a canvas, an [`OffscreenCanvas`](/canvas/guides/offscreen-canvas), or a context, anywhere an image is accepted: `drawImage`, `createPattern`, `drawAtlas`, `createImageBitmap`, WebGL `texImage2D` / `texSubImage2D` (and `texImage3D` / `texSubImage3D`), and WebGPU `copyExternalImageToTexture`. This holds for every context type. For example, you can render in WebGL and composite the result in 2D:

```ts
ctx2d.drawImage(glCanvas, 0, 0, 200, 200);
```

Since 3.0.27:

- A WebGPU canvas works as a WebGL `texImage2D` / `texSubImage2D` source on every platform. Before, only Windows and Linux accepted one.
- WebGL canvases come out upright. Before, `drawImage` and `createPattern` drew them upside down.
- `drawImage` with a WebGL canvas copies on the GPU on iOS, Android and Linux. See [Canvases as image sources](/canvas/performance#canvases-as-image-sources).
- `copyExternalImageToTexture` with a WebGPU canvas copies on the GPU, so the source and destination formats don't need to match, and `flipY` and the alpha options apply.

`drawImage` and `createPattern` also accept `@nativescript/core` `ImageSource` and `ImageAsset`, as well as a native `UIImage` or `android.graphics.Bitmap`.

## Exporting pixels

```ts
const png = canvas.toDataURL();                   // 'image/png'
const jpg = canvas.toDataURL('image/jpeg', 0.8);
const image = canvas.snapshot();                  // @nativescript/core ImageSource
```

For a canvas with zero width or height, `toDataURL` returns `'data:,'`, as it does on the web.
