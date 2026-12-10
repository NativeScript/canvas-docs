---
title: Drawing Views into a Canvas
description: Draw NativeScript views into a 2D, WebGL or WebGPU canvas with the HTML-in-Canvas API, and keep them interactive where they were drawn.
---

# Drawing Views into a Canvas

Since 3.0.11, `@nativescript/canvas` implements the [HTML-in-Canvas](https://github.com/WICG/html-in-canvas) API, with NativeScript views as the elements. You can draw a form, a list or a `WebView` into a canvas with any transform or effect, and touches still reach the real view where it was drawn.

It works on iOS, Android, Windows and Linux.

## Marking views as drawable

Set `content="drawable"` on the canvas, and `drawable="true"` on each child you want to draw:

```xml
<canvas:Canvas id="canvas" content="drawable" loaded="onLoaded">
  <StackLayout id="form" drawable="true" width="280">
    <TextField hint="Name" />
    <Button text="Send" tap="send" />
  </StackLayout>
</canvas:Canvas>
```

With `content="drawable"`, the canvas lays its children out, stacked and at its own width, but never shows them. A context can draw a snapshot of any descendant marked `drawable`. Children of a drawable canvas ignore the window's safe area.

## Drawing with 2D

```ts
export function onLoaded(args) {
  const canvas = args.object;
  const ctx = canvas.getContext('2d');
  const form = canvas.getViewById('form');

  canvas.on('paint', () => {
    ctx.reset();
    ctx.rotate(0.1);
    ctx.drawElementImage(form, 40, 40);
  });
}
```

`drawElementImage` takes the same four forms as `drawImage`, with an optional options object at the end:

```ts
ctx.drawElementImage(view, dx, dy);
ctx.drawElementImage(view, dx, dy, dWidth, dHeight);
ctx.drawElementImage(view, sx, sy, sWidth, sHeight, dx, dy);
ctx.drawElementImage(view, sx, sy, sWidth, sHeight, dx, dy, dWidth, dHeight);
```

Each call also records where the view was drawn, using the context's current transform, so touches on that area reach the view. Pass `{ preserveElementGeometry: true }` as the last argument to draw without changing where the view receives input.

## The paint event

Snapshots are taken after a frame's `requestAnimationFrame` callbacks. When a drawable view has changed, the canvas fires `paint`, and `event.changedElements` lists the views that got a new snapshot. Call `canvas.requestPaint()` to get a `paint` event on the next frame even when nothing changed.

A view can only be drawn once it has its first snapshot. Before that, `drawElementImage` throws `InvalidStateError`. Draw from a `paint` event, or wait for the first one before your `requestAnimationFrame` loop starts drawing views:

```ts
let ready = false;
canvas.on('paint', () => (ready = true));

function frame() {
  requestAnimationFrame(frame);
  if (!ready) return;
  // ...
  ctx.drawElementImage(form, 0, 0);
}
requestAnimationFrame(frame);
```

## Sizes

Positions and sizes are in canvas pixels (the drawing buffer), not in dip. `canvas.getElementImageDefaultSize(view)` returns the size the view is drawn at by default, which is its layout size scaled to the drawing buffer:

```ts
const { width, height } = canvas.getElementImageDefaultSize(form);
ctx.drawElementImage(form, (canvas.width - width) / 2, (canvas.height - height) / 2);
```

## WebGL and WebGPU

WebGL copies a snapshot into a texture with `texElementSubImage2D`. Allocate the texture at the view's size first:

```ts
const { width, height } = canvas.getElementImageDefaultSize(view);
gl.bindTexture(gl.TEXTURE_2D, texture);
gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, Math.ceil(width), Math.ceil(height), 0, gl.RGBA, gl.UNSIGNED_BYTE, null);
gl.texElementSubImage2D(gl.TEXTURE_2D, 0, 0, 0, view);
```

A last argument of `{ sx, sy, swidth, sheight, width, height }` crops and scales the snapshot.

WebGPU copies a snapshot into a texture with `drawElementImageToTexture` on the device's queue:

```ts
device.queue.drawElementImageToTexture({ source: view }, { texture });
```

The source also takes `sourceX`, `sourceY`, `sourceWidth` and `sourceHeight`, and the destination takes a `size`.

Neither call records where the view was drawn, because the canvas can't know where your shaders put it. Set it yourself with `updateElementGeometry` (see below), or the view won't receive touches.

Upload a new snapshot only when `paint` lists the view in `changedElements`. Uploading every frame repeats the copy for nothing.

## Hit testing

| Method | What it does |
| --- | --- |
| `canvas.updateElementGeometry(view, { canvasTransform, canvasClip, preserveHitTestOrder })` | Sets where the view appears. `canvasTransform` maps the view's own box (in dip) to canvas pixels. It takes a `DOMMatrix`, an object with `a`–`f` or `m11`–`m44`, or a 16-value `Float64Array` in `DOMMatrix` order. `canvasClip` is a `{ x, y, width, height }` rectangle in the view's own coordinates. The view moves to the top of the hit-test order unless `preserveHitTestOrder` is `true`. |
| `canvas.clearElementGeometry(view)` | Stops the view from receiving input. |
| `canvas.getElementTransform(view)` | Returns the current transform as a `DOMMatrix`. |

```ts
canvas.updateElementGeometry(web, { canvasTransform: matrix });
```

## Keeping a snapshot

`canvas.captureElementImage(view)` returns an `ElementImage`, a copy of the current snapshot that outlives the frame. Every method on this page that takes a view also takes an `ElementImage`. Call `close()` on it when you no longer need it.

An `OffscreenCanvas` can only draw `ElementImage`s, not views. Its `updateElementGeometry`, `clearElementGeometry` and `getElementImageDefaultSize` also take an `ElementImage`. When the OffscreenCanvas came from `transferControlToOffscreen()`, its geometry updates are applied to the original canvas, which fires `elementgeometryupdate` with the affected views in `event.elements`.

## Errors

| Error | When |
| --- | --- |
| `InvalidStateError` | The canvas isn't `content="drawable"`, the view isn't marked `drawable`, the view isn't a descendant of this canvas, or it has no snapshot yet. Also thrown for a closed `ElementImage`. |
| `NotSupportedError` | The platform has no drawable host. |
| `TypeError` | The argument isn't a view or an `ElementImage`, or `drawElementImage` got the wrong number of arguments. |

A view inside another canvas is not a descendant of the outer canvas.

## Platform notes

- **iOS:** snapshots are rendered into an IOSurface that 2D and WebGPU read on the GPU. Since 3.0.12, a `WebView` is captured from WebKit's own snapshots, because the layer rendering used for other views can't see WebKit's content.
- **Android:** on API 29 and later, changed views are rendered on the GPU. 2D draws the snapshot directly, and WebGPU imports it as a texture.
- **WebGL** reads the snapshot back on the CPU on every platform.
- **Linux:** GTK renders the snapshots, so GL content such as other canvases appears in them. Hit testing follows the geometry of the canvas's direct children: a drawable view nested deeper gets input through its top-level ancestor's geometry.
- **Windows:** snapshots come from XAML's `RenderTargetBitmap`, which is asynchronous, so a `paint` event follows a change by a frame or more. Other canvases are not included in the snapshots. Hit testing follows the geometry of the canvas's direct children, as on Linux.

## Related docs

- [Events and Input](/canvas/events)
- [OffscreenCanvas and Workers](/canvas/guides/offscreen-canvas)
- [WebGL Recipes](/canvas/guides/webgl-recipes)
- [WebGPU Recipes](/canvas/guides/webgpu-recipes)
