---
title: Offline Rendering
description: Render audio buffers without real-time playback.
---

# Offline Rendering

`OfflineAudioContext` lets you render audio output as a buffer without sending it to speakers in real time.

## Example

```ts
import { OfflineAudioContext } from '@nativescript/audio-context';

const sampleRate = 44100;
const seconds = 2;
const off = new OfflineAudioContext(1, sampleRate * seconds, sampleRate);

const osc = off.createOscillator({ type: 'sine', frequency: 440 });
const gain = off.createGain({ gain: 0.2 });

osc.connect(gain);
gain.connect(off.destination);
osc.start();

const rendered = await off.startRendering();
console.log(rendered.length, rendered.sampleRate, rendered.numberOfChannels);
```

The constructor also takes an options object, as on the web:

```ts
const off = new OfflineAudioContext({ numberOfChannels: 2, length: 44100 * 2, sampleRate: 44100 });
```

`OfflineAudioContext` renders on iOS, Android, Windows and Linux. Each context renders on its own engine and nothing reaches the device; on iOS it also leaves the app's audio session alone. iOS support arrived in `@nativescript/audio-context` 2.0.6 (released with canvas 3.0.21); earlier 2.0.x releases could not render offline on iOS.

The context's `state` is `'running'` while it renders and `'closed'` once rendering finishes. Calling `startRendering()` a second time rejects with `InvalidStateError`.

## Offline render with compressor and filter

```ts
import { OfflineAudioContext } from '@nativescript/audio-context';

const sampleRate = 48000;
const off = new OfflineAudioContext(2, sampleRate * 3, sampleRate);

const osc = off.createOscillator({ type: 'sawtooth', frequency: 140 });
const filter = off.createBiquadFilter({ type: 'lowpass', frequency: 2200, Q: 0.9 });
const comp = off.createDynamicsCompressor({ threshold: -26, ratio: 4 });

osc.connect(filter);
filter.connect(comp);
comp.connect(off.destination);

osc.start();
const rendered = await off.startRendering();

console.log('offline duration', rendered.duration);
```

## Render from decoded source

```ts
import { OfflineAudioContext } from '@nativescript/audio-context';

const sampleRate = 44100;
const off = new OfflineAudioContext(2, sampleRate * 4, sampleRate);

const buffer = await off.decodeAudioData('~/assets/file-assets/audio/song.mp3');
const source = off.createBufferSource({ buffer });

const gain = off.createGain({ gain: 0.85 });
source.connect(gain);
gain.connect(off.destination);

source.start(0);
const rendered = await off.startRendering();

console.log('rendered frames', rendered.length);
```

## Suspend and resume

`suspend(when)` holds rendering at `when` seconds, rounded up to the next 128-frame quantum, and resolves once rendering is held there. Changes you make before calling `resume()` (new nodes, new connections, param automation, starting or stopping sources) apply from that frame. This is available on every platform from `@nativescript/audio-context` 2.0.6.

```ts
import { OfflineAudioContext } from '@nativescript/audio-context';

const sampleRate = 48000;
const off = new OfflineAudioContext(1, sampleRate * 2, sampleRate);

const osc = off.createOscillator({ type: 'sine', frequency: 440 });
osc.connect(off.destination);
osc.start(0);

off.suspend(0.5).then(() => {
  // off.currentTime is the suspend frame here.
  osc.frequency.setValueAtTime(880, off.currentTime);

  // A second suspend can be scheduled while held.
  off.suspend(1.5).then(() => {
    osc.stop(off.currentTime);
    off.resume();
  });

  off.resume();
});

const rendered = await off.startRendering();
```

Rules:

- Schedule suspends before `startRendering()` or while rendering is held at an earlier suspend.
- `suspend()` rejects with `InvalidStateError` for a negative time, a time at or past the end of the render, a time rendering has already reached (including the frame it is held at), a quantum that already has a suspend, or a context that has finished rendering.
- `resume()` rejects with `InvalidStateError` before `startRendering()` and after rendering finishes.
- While held, `state` is `'suspended'`; `resume()` sets it back to `'running'`.
- Suspends that rendering never reaches reject when rendering finishes.

On iOS, connecting a node once rendering has started clears effect state such as filter memory and reverb tails. A `DelayNode` keeps its delay line.

## AudioWorklet in an offline context

`OfflineAudioContext` has its own `audioWorklet`. Rendering waits for the worklet's Worker each quantum, so the output is sample-exact. A param you change while the render is held at a suspend reaches the processor from the suspend frame. See [AudioWorklet](/audio-context/guides/audio-worklet#offline-rendering).

## When to use offline rendering

- Precomputing waveforms and effects.
- Export and bounce workflows.
- Audio analysis pipelines that do not need immediate playback.
