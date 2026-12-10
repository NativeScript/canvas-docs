---
title: Decode and Play Audio
description: Load audio into an AudioBuffer and play it through the graph.
---

# Decode and Play Audio

`decodeAudioData` supports:

- App-relative file paths (for example `~/...`)
- `file://` paths
- Base64 strings and `data:` URLs
- `ArrayBuffer` and `ArrayBufferView`

A string is read as base64 when it is a `data:` URL, when it is at least 16 characters of the base64 alphabet (`A-Z`, `a-z`, `0-9`, `+`, `/` and whitespace, with optional `=` padding), or when it doesn't look like a path (no `/`, and not starting with `~` or `file:`). Anything else is read as a file path, so give paths a file extension or a `~/` or `file://` prefix; a bare path such as `assets/audio/intro` matches the base64 pattern. Before `@nativescript/audio-context` 2.0.4 (released with canvas 3.0.13), iOS and Android treated any string containing `/` as a path, so most base64 audio failed to decode. 2.0.4 also fixed iOS decodes that dropped the audio after the last full 4096-frame block.

## Example

```ts
import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext({ latencyHint: 'playback' });
await ctx.resume();

const buffer = await ctx.decodeAudioData('~/assets/file-assets/audio/sine441stereo.mp3');

const source = ctx.createBufferSource();
source.buffer = buffer;
source.connect(ctx.destination);
source.start();

source.onended = async () => {
  await ctx.close();
};
```

## Example with ArrayBuffer input

```ts
import { AudioContext } from '@nativescript/audio-context';

async function decodeFromBytes(bytes: Uint8Array) {
  const ctx = new AudioContext();
  await ctx.resume();

  const buffer = await ctx.decodeAudioData(bytes.buffer);
  const source = ctx.createBufferSource();
  source.buffer = buffer;
  source.connect(ctx.destination);
  source.start();

  source.onended = async () => {
    await ctx.close();
  };
}
```

## Example with a data: URL

```ts
import { AudioContext } from '@nativescript/audio-context';

async function playBase64Wav(base64: string) {
  const ctx = new AudioContext();
  await ctx.resume();

  const buffer = await ctx.decodeAudioData(`data:audio/wav;base64,${base64}`);
  const source = ctx.createBufferSource();
  source.buffer = buffer;
  source.connect(ctx.destination);
  source.start();
}
```

## Schedule playback

`start(when, offset, duration)` and `stop(when)` take times on the context's clock (`ctx.currentTime`). On iOS and Android they apply at the exact sample from `@nativescript/audio-context` 2.0.4:

```ts
import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext();
await ctx.resume();

const buffer = await ctx.decodeAudioData('~/assets/audio/music.wav');
const source = ctx.createBufferSource();
source.buffer = buffer;
source.connect(ctx.destination);

const t = ctx.currentTime + 0.1;

// Start 100 ms from now, 1.5 s into the buffer, and play for 2 s.
source.start(t, 1.5, 2);

// Or stop it at an explicit time instead of passing a duration.
// source.stop(t + 2);

source.onended = () => console.log('ended');
```

- On iOS and Android a source can be started once: a second `start()`, or `stop()` before `start()`, throws `InvalidStateError`.
- On Android, `ended` fires when a buffer plays to its end as well as on `stop()` from 2.0.4.

## Callback-style decode (web-like pattern)

```ts
import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext();
await ctx.resume();

ctx.decodeAudioData(
  '~/assets/file-assets/audio/sine441stereo.mp3',
  (buffer) => {
    const source = ctx.createBufferSource();
    source.buffer = buffer;
    source.connect(ctx.destination);
    source.start();
  },
  (error) => {
    console.error('decode failed', error);
  }
);
```

## Tips

- Reuse decoded buffers when replaying the same sound.
- Use separate gain nodes for per-track volume control.
