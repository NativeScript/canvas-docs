---
title: '@nativescript/canvas-polyfill'
description: Browser globals (window, document, Image, createImageBitmap, navigator.gpu and more) for running web graphics code on NativeScript.
---

# @nativescript/<wbr>canvas-polyfill

Web graphics libraries expect a browser: `window`, `document`, `Image`, `navigator.gpu`, `XMLHttpRequest` and so on. This package installs those globals, backed by `@nativescript/canvas`, `@nativescript/canvas-media` and `@nativescript/canvas-svg`.

```bash
npm install @nativescript/canvas-polyfill
```

Import it once, before anything that needs it:

```ts
// app.ts
import '@nativescript/canvas-polyfill';
```

The [framework adapters](/plugins/adapters) (Three.js, Pixi, Phaser, Babylon) import it for you.

## What it installs

| Area | Globals |
| --- | --- |
| Window | `window`, `self`, `devicePixelRatio`, `innerWidth`/`innerHeight` (see [Window size](#window-size)), `screen.orientation`, `addEventListener`, `dispatchEvent`, `matchMedia`, `getComputedStyle`, `location`, `localStorage`, `sessionStorage` |
| Timers | `setTimeout`, `setInterval` and `requestAnimationFrame`, with their cancel functions, on `window` |
| Document | `document`, `document.fonts`, `document.createElement` (`canvas`, `img`, `video`, `audio`, `div`), `document.createElementNS` for SVG, `document.pointerLockElement` and `document.exitPointerLock()` (see [Pointer lock](/canvas/events#pointer-lock)), `DOMParser`, `MutationObserver` |
| Elements | `HTMLCanvasElement`, `HTMLImageElement`/`Image`, `HTMLVideoElement`, `HTMLAudioElement`, and the `SVG*` element classes |
| Graphics | `navigator.gpu`, `createImageBitmap`, `ImageBitmap`, `ImageData`, `OffscreenCanvas`, `DOMPoint` |
| Data | `XMLHttpRequest` (supports `file://`, `~/`, `blob:` and `data:` URLs), `Blob`, `FileReader`, `URL.createObjectURL`, `TextEncoder`, `TextDecoder`, `AbortController` |
| Media | `VideoFrame`, `VideoColorSpace` |
| Audio | If [`@nativescript/audio-context`](/audio-context/) is installed: `AudioContext`, `OfflineAudioContext` and every node type |
| Gamepad | If [`@nativescript/canvas-gamepad`](/plugins/canvas-gamepad) is installed: `navigator.getGamepads()` and the `gamepadconnected` / `gamepaddisconnected` window events |

`fetch` is not polyfilled here. It comes from `@nativescript/core`. On Linux, the polyfill adds support for local files (`~/`, `file://` and absolute paths) to it, and since 3.0.7 for `blob:` URLs from `URL.createObjectURL` and `data:` URLs, which glTF loaders use for embedded textures and buffers.

Since 3.0.7, a `Worker` can be created from a `blob:` URL on every platform, as the Draco and KTX2 decoders in three.js do.

## Window size

On iOS and Android, `innerWidth` and `innerHeight` are the screen size in dip, swapped when the device rotates.

On Windows and Linux they are read from the app window each time you access them, so they follow resizing, maximizing and full screen (fixed in 3.0.17). `devicePixelRatio` is read the same way. On Linux it reports the window's device pixels per dip, including fractional scales, since 3.0.27. If you assign any of these, your value is kept.

## Keyboard events on `window` and `document`

On Windows and Linux, keys the window receives are dispatched to `document` and `window` listeners, after the focused canvas. See [Keyboard](/canvas/events#keyboard).

## Linux without ICU data

The Linux runtime's V8 has no ICU data. Since 3.0.7, the polyfill removes an `Intl.Segmenter` that supports no locale, so libraries that feature-detect it (PixiJS does) fall back instead of crashing, and replaces `Number.prototype.toLocaleString` with an en-US formatter when the built-in one throws.

## Images

```ts
const img = new Image();
img.onload = () => ctx.drawImage(img, 0, 0);
img.src = '~/assets/photo.jpg';
```

An `<img>` whose `src` is an SVG is rasterized through [`@nativescript/canvas-svg`](/canvas-svg/guides/canvas-integration).

## Element sizes

Elements that are not backed by a real view report the window size, so libraries that measure `document.body` or `window` lay out full screen.

## Debugging

```ts
global.__debug_browser_polyfill_image = true; // log Image loading
```
