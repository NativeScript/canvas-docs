---
title: Events and Input
description: Canvas lifecycle events, pointer, mouse and touch input, keyboard events, cursors, pointer lock, tvOS remote keys and game controllers.
---

# Events and Input

## Lifecycle

| Event | Platforms | Fires when |
| --- | --- | --- |
| `ready` | All | The native surface exists and `getContext` can be called. |
| `surfaceCreated` | Android | The surface was created. Only in SurfaceView mode (`Canvas.useSurface = true`). |
| `surfaceResize` | Android | The surface changed size. The event carries `width` and `height`. |
| `surfaceDestroyed` | Android | The surface was destroyed, for example when the app goes to the background. |
| `contextlost`, `webglcontextlost` | Windows | The GPU device was lost (driver reset or update, GPU removed). A 2D context comes back cleared and fires `contextrestored`, unless a listener calls `preventDefault()`. A WebGL context stays lost. |
| `paint` | iOS, Android, Windows, Linux | A drawable child view has a new snapshot, or `requestPaint()` was called. Only on a canvas with `content="drawable"`. See [Drawing Views into a Canvas](/canvas/guides/html-in-canvas). |
| `elementgeometryupdate` | iOS, Android, Windows, Linux | Geometry set through this canvas's `OffscreenCanvas` was applied. See [Keeping a snapshot](/canvas/guides/html-in-canvas#keeping-a-snapshot). |

```ts
canvas.on('ready', () => {
  const ctx = canvas.getContext('2d');
});

canvas.on('surfaceResize', (args) => {
  console.log(args.width, args.height);
});
```

## Pointer, touch and mouse

The canvas dispatches DOM-style events, and you listen for them with `addEventListener`:

- `pointerdown`, `pointermove`, `pointerup`, `pointercancel`, `pointerover`, `pointerenter`, `pointerout`, `pointerleave`
- `touchstart`, `touchmove`, `touchend`, `touchcancel`
- `mousedown`, `mousemove`, `mouseup`, `mouseout`, `mousecancel`
- `wheel`

```ts
canvas.addEventListener('pointermove', (e) => {
  ctx.fillRect(e.clientX - 2, e.clientY - 2, 4, 4);
});

canvas.addEventListener('touchmove', (e) => {
  e.preventDefault(); // stop the gesture from reaching parent views
});
```

To turn off input on a canvas, set `isUserInteractionEnabled="false"`.

### Mouse and pen on Windows and Linux

Since 3.0.14, Windows and Linux report the device behind each pointer, as a browser does:

- `pointerType` is `'mouse'`, `'pen'` or `'touch'`. On iOS and Android it is `'touch'`.
- `button` and `buttons` use web numbering: button `0` is the primary button (or a touch contact), `1` the middle button and `2` the secondary button.
- A mouse or pen that moves over the canvas without a button pressed raises `pointermove` and `mousemove`, but not `touchmove`. Check `e.buttons === 0` to tell hover from a drag.
- The first hover move raises `pointerover` and `pointerenter`. Leaving the canvas raises `pointerout` and `pointerleave`. Lifting a mouse button or a pen no longer raises `pointerout` and `pointerleave`; they wait until the pointer leaves.
- `mousemove` reports `movementX` and `movementY`, the same values as `pointermove`. Before 3.0.14 they were always `0`.

On Windows, touch input has no hover and only produces moves while in contact.

```ts
canvas.addEventListener('pointermove', (e) => {
  if (e.pointerType === 'mouse' && e.buttons === 0) {
    highlight(e.clientX, e.clientY); // hovering
  }
});
```

### Cursor

On Windows and Linux, `canvas.style.cursor` (or the CSS `cursor` property) sets the cursor shown over the canvas. It takes the CSS keywords, including `none`, `default`, `pointer`, `crosshair`, `grab`, `grabbing`, `text`, `move`, `wait`, `not-allowed` and the resize cursors. In a list with `url()` entries, only the final keyword is used.

```ts
canvas.style.cursor = 'crosshair';
```

```css
.board {
  cursor: grab;
}
```

Xbox has no mouse cursor, so this has no effect there.

### Pointer lock

Since 3.0.14, Windows and Linux support pointer lock, for games and 3D views that turn the camera with the mouse:

```ts
canvas.addEventListener('pointerdown', () => canvas.requestPointerLock());

document.addEventListener('pointerlockchange', () => {
  const locked = document.pointerLockElement != null;
});

canvas.addEventListener('pointermove', (e) => camera.turn(e.movementX, e.movementY));
```

`requestPointerLock()` returns a Promise. While the pointer is locked, the cursor is hidden, `clientX` and `clientY` stay where the lock began, and moves report their travel in `movementX` and `movementY`. Pressing Esc (which isn't delivered as a key event), calling `document.exitPointerLock()`, the window losing focus or the canvas unloading all release the lock. `document.pointerLockElement`, `document.exitPointerLock()`, `pointerlockchange` and `pointerlockerror` come from [`@nativescript/canvas-polyfill`](/plugins/canvas-polyfill), and the polyfill's `<canvas>` element forwards `requestPointerLock()` to the view.

| Platform | How the lock works |
| --- | --- |
| Windows | The cursor is clipped to the canvas and put back in its center after each move. When the lock ends while the window is still in the foreground, the cursor returns to where it was. |
| Linux (X11) | The pointer is grabbed in the window and put back in the canvas's center after each move. When the lock ends, the pointer returns to where it was, unless the window lost focus. If the grab fails, the request rejects and `pointerlockerror` fires. |
| Linux (Wayland) | Since 3.0.15, the compositor holds the pointer in place and reports relative motion, so moves don't stop at the screen edge. `requestPointerLock({ unadjustedMovement: true })` reports the motion without pointer acceleration. A compositor without the pointer-constraints and relative-pointer protocols rejects the request and fires `pointerlockerror`. |

On platforms without pointer lock, the polyfill's `requestPointerLock()` rejects with `NotSupportedError`.

## Keyboard

### Windows and Linux

Since 3.0.14, while a canvas is loaded, the keys its window receives are delivered as `keydown` and `keyup` events, whatever view has focus. Each event goes to the focused canvas first, if there is one, then to `document`, then to `window`, as it bubbles in a browser. `document` and `window` listeners need [`@nativescript/canvas-polyfill`](/plugins/canvas-polyfill).

Events carry `key`, `code`, `repeat`, and the `shiftKey`, `ctrlKey`, `altKey` and `metaKey` flags.

- `stopPropagation()` stops the event at the current target.
- `preventDefault()` keeps the key from the focused view, such as a text field or a button.

```ts
window.addEventListener('keydown', (e) => {
  if (e.code === 'Space') {
    e.preventDefault();
    player.jump();
  }
});
```

On Linux, since 3.0.27, a focused canvas only keeps a key from the rest of the window when a listener calls `preventDefault()`, as on the web, so app shortcuts such as Ctrl+Q still work. The canvas still keeps Tab and the arrow keys from moving focus away from it.

### tvOS remote

On tvOS, presses from the Siri Remote and from game controllers arrive as `keydown` and `keyup` events, using standard DOM key names:

| Press | `key` |
| --- | --- |
| D-pad or swipe | `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight` |
| Select | `Enter` |
| Menu | `Escape` |
| Play/Pause | `MediaPlayPause` |

```ts
canvas.addEventListener('keydown', (e) => {
  if (e.key === 'ArrowLeft') player.x -= 10;
  if (e.key === 'Enter') player.jump();
});
```

When the canvas is attached, it takes focus. Presses still continue up the responder chain afterwards, so the system behaviour stays intact: for example, Menu still returns to the home screen.

## Game controllers

For full controller state (both sticks, analog triggers and every button) on iOS, tvOS, Android, Windows, Xbox and Linux, use the web Gamepad API through [`@nativescript/canvas-gamepad`](/plugins/canvas-gamepad).
