---
title: Routing and Mixing
description: Web-style bus routing, split/merge, send/return, param modulation, and channel mixing.
---

# Routing and Mixing

This guide shows bus-style routing patterns similar to web-based DAW or game audio graphs.

## 1. Multi-source mix bus

```ts
import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext();
await ctx.resume();

const music = ctx.createBufferSource();
music.buffer = await ctx.decodeAudioData('~/assets/audio/music.wav');

const fx = ctx.createBufferSource();
fx.buffer = await ctx.decodeAudioData('~/assets/audio/fx.wav');

const musicGain = ctx.createGain({ gain: 0.6 });
const fxGain = ctx.createGain({ gain: 0.9 });
const master = ctx.createGain({ gain: 0.8 });

music.connect(musicGain);
fx.connect(fxGain);
musicGain.connect(master);
fxGain.connect(master);
master.connect(ctx.destination);

music.start();
fx.start();
```

## 2. Send/return reverb bus

```ts
import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext();
await ctx.resume();

const source = ctx.createBufferSource();
source.buffer = await ctx.decodeAudioData('~/assets/audio/snare.wav');

const dry = ctx.createGain({ gain: 0.9 });
const send = ctx.createGain({ gain: 0.25 });
const reverb = ctx.createConvolver();
reverb.buffer = await ctx.decodeAudioData('~/assets/audio/impulse.wav');

source.connect(dry);
source.connect(send);
send.connect(reverb);

dry.connect(ctx.destination);
reverb.connect(ctx.destination);

source.start();
```

## 3. Left/right independent processing

```ts
import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext();
await ctx.resume();

const source = ctx.createBufferSource();
source.buffer = await ctx.decodeAudioData('~/assets/audio/stereo-loop.wav');

const split = ctx.createChannelSplitter({ numberOfOutputs: 2 });
const merge = ctx.createChannelMerger({ numberOfInputs: 2 });

const leftFilter = ctx.createBiquadFilter({ type: 'lowpass', frequency: 800 });
const rightFilter = ctx.createBiquadFilter({ type: 'highpass', frequency: 1200 });

source.connect(split);
split.connect(leftFilter, 0);
split.connect(rightFilter, 1);

leftFilter.connect(merge, 0, 0);
rightFilter.connect(merge, 0, 1);

merge.connect(ctx.destination);
source.start();
```

## 4. Shared compressor bus for multiple sources

```ts
import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext();
await ctx.resume();

const a = ctx.createBufferSource();
const b = ctx.createBufferSource();
a.buffer = await ctx.decodeAudioData('~/assets/audio/drums.wav');
b.buffer = await ctx.decodeAudioData('~/assets/audio/bass.wav');

const bus = ctx.createGain({ gain: 1 });
const comp = ctx.createDynamicsCompressor({ threshold: -24, ratio: 4 });

const aGain = ctx.createGain({ gain: 0.8 });
const bGain = ctx.createGain({ gain: 0.8 });

a.connect(aGain);
b.connect(bGain);
aGain.connect(bus);
bGain.connect(bus);

bus.connect(comp);
comp.connect(ctx.destination);

a.start();
b.start();
```

## 5. Media element plus synth in one graph

```ts
import { AudioContext } from '@nativescript/audio-context';
import { Audio } from '@nativescript/canvas-media';

const ctx = new AudioContext();
await ctx.resume();

const media = new Audio();
media.src = '~/assets/audio/music.wav';

const mediaSource = ctx.createMediaElementSource(media);
const synth = ctx.createOscillator({ type: 'sine', frequency: 440 });
const synthGain = ctx.createGain({ gain: 0.05 });

const master = ctx.createGain({ gain: 0.85 });

mediaSource.connect(master);
synth.connect(synthGain);
synthGain.connect(master);
master.connect(ctx.destination);

await media.play();
synth.start();
```

## 6. Modulate a parameter with audio

`node.connect(param)` adds the node's output, mixed down to mono, to the param's value every frame. The param's own value and automation still apply; the connected audio is added on top. This works on iOS, Android, Windows and Linux from `@nativescript/audio-context` 2.0.6.

A tremolo, with a low-frequency oscillator driving a gain:

```ts
import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext();
await ctx.resume();

const tone = ctx.createOscillator({ type: 'triangle', frequency: 330 });
const amp = ctx.createGain({ gain: 0.5 });

// The LFO swings between -0.3 and 0.3, so the gain moves between 0.2 and 0.8.
const lfo = ctx.createOscillator({ type: 'sine', frequency: 5 });
const depth = ctx.createGain({ gain: 0.3 });

lfo.connect(depth);
depth.connect(amp.gain);

tone.connect(amp);
amp.connect(ctx.destination);

tone.start();
lfo.start();
```

The same pattern drives a filter cutoff (`filter.frequency`), a delay time (`delay.delayTime`), an oscillator's `frequency`, a `ConstantSourceNode`'s `offset`, a panner, or an `AudioWorkletNode` parameter.

## 7. Remove one connection

`disconnect()` with no arguments removes every connection from a node. The other forms remove only the connections that match and leave the rest playing:

```ts
source.disconnect(nodeOrParam);             // every connection to that node or param
splitter.disconnect(1);                     // every connection from output 1
splitter.disconnect(merger, 0);             // output 0 to merger, any input
splitter.disconnect(merger, 0, 1);          // output 0 to merger input 1 only
depth.disconnect(amp.gain, 0);              // output 0 to that param
```

For example, to move a source from a dry path to a wet one while its other connections keep playing:

```ts
source.connect(dry);
source.connect(analyser);

// Later: analyser keeps receiving the source.
source.disconnect(dry);
source.connect(wet);
```

Before `@nativescript/audio-context` 2.0.6, a targeted `disconnect(...)` on Android removed all of the node's connections, and on iOS connecting a node could drop its other connections.

## 8. Channel count and mixing

Every input sums all of the connections into it, then mixes up or down to a channel count set by the node's `channelCount`, `channelCountMode` and `channelInterpretation`, as in the Web Audio spec:

- `channelCountMode: 'max'` uses the largest channel count among the connections, `'clamped-max'` caps that at `channelCount`, and `'explicit'` always uses `channelCount`.
- `channelInterpretation: 'speakers'` applies the speaker mixing rules for mono, stereo, quad and 5.1; `'discrete'` fills or drops channels in order.

```ts
import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext();

// Force a mono bus: stereo sources are mixed down to (L + R) / 2.
const monoBus = ctx.createGain();
monoBus.channelCount = 1;
monoBus.channelCountMode = 'explicit';
monoBus.channelInterpretation = 'speakers';
```

Node limits follow the spec. Setting a value a node doesn't allow throws:

| Node | Limits |
| --- | --- |
| `PannerNode`, `StereoPannerNode`, `ConvolverNode`, `DynamicsCompressorNode` | `channelCount` at most 2, `channelCountMode` never `'max'` (`NotSupportedError`). |
| `ChannelSplitterNode` | `channelCountMode` is `'explicit'`, `channelInterpretation` is `'discrete'` and `channelCount` can't change (`InvalidStateError`). |
| `ChannelMergerNode` | `channelCount` is 1 and `channelCountMode` is `'explicit'` (`InvalidStateError`). |
| Any node | `channelCount` from 1 to 32 (`NotSupportedError`). |

Android mixes every input this way from `@nativescript/audio-context` 2.0.6. iOS mixes each connection and routes splitter and merger channels correctly from 2.0.6, and applies these rules on every node from 2.0.7, where each node's output also keeps its own channel count (a mono source stays mono into a panner).

## 9. Feedback loops

A cycle in the graph plays only if it passes through a `DelayNode`. Inside a cycle the delay is at least one 128-frame quantum. A feedback echo:

```ts
import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext();
await ctx.resume();

const source = ctx.createBufferSource();
source.buffer = await ctx.decodeAudioData('~/assets/audio/snare.wav');

const delay = ctx.createDelay({ maxDelayTime: 1, delayTime: 0.25 });
const feedback = ctx.createGain({ gain: 0.4 });

source.connect(ctx.destination);
source.connect(delay);
delay.connect(feedback);
feedback.connect(delay);
delay.connect(ctx.destination);

source.start();
```

A cycle without a `DelayNode` is silent on Android; on iOS the connection that would close it is not made.

## Routing checklist

- Build small reusable buses with gain nodes.
- Use splitter/merger for channel-specific logic.
- Keep dry/wet and send levels explicit with gain controls.
- Add analysis and compression at bus boundaries for predictable metering and loudness.
- Use `disconnect(destination)` or `disconnect(destination, output, input)` to remove one route without tearing down the rest.
- Put a `DelayNode` in any feedback loop.
