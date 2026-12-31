---
title: Installation
description: Install and set up @nativescript/canvas in your NativeScript project.
---

# Installation

Install the package with either the NativeScript CLI or npm:

```bash
ns plugin add @nativescript/canvas
```

```bash
npm install @nativescript/canvas
```

## Requirements

`@nativescript/canvas` 3.x requires **NativeScript 9.1 or later** (`@nativescript/core`, `@nativescript/ios` and `@nativescript/android`). 3.x is built directly against the V8 engine in those runtimes, so older runtimes cannot load it. If you are on an older version, see [Upgrading to 3.0](/canvas/upgrading).

Windows, Xbox and Linux use the NativeScript runtime for that platform instead. See [Platform support](#platform-support).

On iOS, tvOS and visionOS the native code is delivered through Swift Package Manager, and the plugin's own `nativescript.config.ts` sets this up. You don't need a Podfile, and your app doesn't need any extra configuration. Since 3.0.6 the npm package doesn't contain the `CanvasNative` framework itself: Swift Package Manager downloads it from the GitHub release for your version on the app's first build, so that build needs network access to GitHub.

On Windows and Linux the native code is a Node-API module (`canvasnative.node`) that ships inside the package, for x64 and arm64. Xbox has its own x64 build of the module. There is nothing to configure here either.

## Platform support

| Platform | Minimum | Notes |
| --- | --- | --- |
| iOS | 12.0 | |
| Mac Catalyst | 14.0 | Since 3.0.5. Metal only, as on visionOS: `webgl` and `webgl2` are not available. |
| tvOS | 13.0 | New in 3.0 |
| visionOS | 1.0 | Metal only. `webgl` and `webgl2` are not available. |
| Android | API 21 | The Vulkan 2D backend needs API 24. |
| Windows | x64, arm64 | New in 3.0. Runs on the NativeScript Windows runtime (`@nativescript/windows`). |
| Xbox | x64 | Since 3.0.24. Runs on the NativeScript Xbox runtime (`@nativescript/xbox`). See [Xbox](#xbox). |
| Linux | GTK 4.6, x64, arm64 | New in 3.0. Runs on the NativeScript Linux runtime (`@nativescript/linux`). Fractional display scales need GTK 4.12. |

### Context support per platform

| Context | iOS / tvOS | visionOS | Android | Windows | Linux |
| --- | --- | --- | --- | --- | --- |
| `2d` | Metal (GL with `Canvas.forceGL`) | Metal | Vulkan, or GL when Vulkan is unavailable | Direct3D 12, or CPU if that fails | GL (EGL) |
| `webgl`, `webgl2` | Yes | No | Yes | Yes (ANGLE) | Yes (EGL) |
| `webgpu` | Yes (Metal) | Yes (Metal) | Yes (Vulkan, API 27+) | Yes (Direct3D 12) | Yes (Vulkan) |
| `bitmaprenderer` | Yes | Yes | Yes | Yes | Yes |

Mac Catalyst has the same contexts as visionOS.

### Xbox

`@nativescript/canvas`, `canvas-svg`, `canvas-media`, `canvas-gamepad`, `canvas-rapier3d`, `canvas-rapier2d`, `canvas-jolt`, `canvas-draco` and `@nativescript/audio-context` ship an Xbox build of their native modules (`platforms/xbox/x64`). Add the Xbox platform to your app through the NativeScript Xbox runtime, `@nativescript/xbox`, which deploys to a console in Developer Mode with `ns run xbox`. There is nothing to configure in the canvas packages.

The Xbox runtime is in alpha. Install it from the `alpha` tag to get the newest build:

```bash
npm install @nativescript/xbox@alpha
```

The Xbox build is the Windows implementation, compiled for UWP and its system XAML (`Windows.UI.Xaml`) instead of WinUI 3. Differences from Windows:

- There is no mouse cursor, so `canvas.style.cursor` has no effect.
- A transparent canvas keeps drawing into its swapchain, which XAML blends with what is behind it.

Use 3.0.26 or later on Xbox. From that release, the Xbox modules are built by the release pipeline from the same sources as every other platform.

## Core (XML)

For NativeScript Core XML pages, add the Canvas namespace to the `Page` element:

```xml
<Page xmlns:canvas="@nativescript/canvas">
  <GridLayout>
    <canvas:Canvas id="canvas" width="100%" height="100%" ready="canvasReady" />
  </GridLayout>
</Page>
```

The `ready` callback gives you the Canvas view:

```ts
let canvas;

export function canvasReady(args) {
  canvas = args.object;
  const ctx = canvas.getContext('2d');
  ctx.fillStyle = '#16a34a';
  ctx.fillRect(10, 10, 150, 100);
}
```

## Angular

```ts
import { NgModule, NO_ERRORS_SCHEMA } from '@angular/core';
import { NativeScriptModule } from '@nativescript/angular';
import { CanvasModule } from '@nativescript/canvas/angular';

@NgModule({
  imports: [NativeScriptModule, CanvasModule],
  schemas: [NO_ERRORS_SCHEMA],
})
export class AppModule {}
```

```html
<Canvas width="100%" height="100%" (ready)="onReady($event)"></Canvas>
```

## Vue

```ts
import CanvasPlugin from '@nativescript/canvas/vue';

Vue.use(CanvasPlugin);
```

```html
<Canvas width="100%" height="100%" @ready="onReady" />
```

## React

Importing the React entry point registers the element:

```tsx
import '@nativescript/canvas/react';

<tnsCanvas width="100%" height="100%" onReady={onReady} />
```

## Svelte

```ts
import '@nativescript/canvas/svelte';
```

```html
<canvas width="100%" height="100%" on:ready={onReady} />
```

## Web globals

Some web APIs, including `navigator.gpu` for WebGPU, the global `createImageBitmap`, `document.fonts` and `document.createElement`, come from [`@nativescript/canvas-polyfill`](/plugins/canvas-polyfill). Import it once at app startup if you need them:

```ts
// app.ts
import '@nativescript/canvas-polyfill';
```

## Continue

- [Quick Start](/canvas/quick-start)
- [Rendering Contexts](/canvas/rendering-contexts)
- [Upgrading to 3.0](/canvas/upgrading)
