---
title: Supported API Surface
description: Main classes, nodes, and lifecycle APIs in @nativescript/audio-context.
---

# Supported API Surface

## Main contexts

- [AudioContext](https://developer.mozilla.org/docs/Web/API/AudioContext)
- [OfflineAudioContext](https://developer.mozilla.org/docs/Web/API/OfflineAudioContext)

## Core graph primitives

- [AudioNode](https://developer.mozilla.org/docs/Web/API/AudioNode)
- [AudioParam](https://developer.mozilla.org/docs/Web/API/AudioParam)
- [AudioBuffer](https://developer.mozilla.org/docs/Web/API/AudioBuffer)

## Source and processing nodes

- [AudioBufferSourceNode](https://developer.mozilla.org/docs/Web/API/AudioBufferSourceNode)
- [MediaElementAudioSourceNode](https://developer.mozilla.org/docs/Web/API/MediaElementAudioSourceNode)
- [GainNode](https://developer.mozilla.org/docs/Web/API/GainNode)
- [BiquadFilterNode](https://developer.mozilla.org/docs/Web/API/BiquadFilterNode)
- [PannerNode](https://developer.mozilla.org/docs/Web/API/PannerNode)
- [StereoPannerNode](https://developer.mozilla.org/docs/Web/API/StereoPannerNode)
- [DelayNode](https://developer.mozilla.org/docs/Web/API/DelayNode)
- [ConstantSourceNode](https://developer.mozilla.org/docs/Web/API/ConstantSourceNode)
- [OscillatorNode](https://developer.mozilla.org/docs/Web/API/OscillatorNode)
- [AnalyserNode](https://developer.mozilla.org/docs/Web/API/AnalyserNode)
- [WaveShaperNode](https://developer.mozilla.org/docs/Web/API/WaveShaperNode)
- [IIRFilterNode](https://developer.mozilla.org/docs/Web/API/IIRFilterNode)
- [ConvolverNode](https://developer.mozilla.org/docs/Web/API/ConvolverNode)
- [DynamicsCompressorNode](https://developer.mozilla.org/docs/Web/API/DynamicsCompressorNode)
- [ChannelSplitterNode](https://developer.mozilla.org/docs/Web/API/ChannelSplitterNode)
- [ChannelMergerNode](https://developer.mozilla.org/docs/Web/API/ChannelMergerNode)
- [PeriodicWave](https://developer.mozilla.org/docs/Web/API/PeriodicWave)
- [AudioListener](https://developer.mozilla.org/docs/Web/API/AudioListener)

## AudioWorklet

- [AudioWorklet](https://developer.mozilla.org/docs/Web/API/AudioWorklet), as `context.audioWorklet` on `AudioContext` and `OfflineAudioContext`
- [AudioWorkletNode](https://developer.mozilla.org/docs/Web/API/AudioWorkletNode), with `port`, `parameters` and `onprocessorerror`
- In the processor's scope: [`AudioWorkletProcessor`](https://developer.mozilla.org/docs/Web/API/AudioWorkletProcessor), [`registerProcessor`](https://developer.mozilla.org/docs/Web/API/AudioWorkletGlobalScope/registerProcessor), `sampleRate`, `currentFrame` and `currentTime`

`context.audioWorklet` is `undefined` when the JavaScript runtime has no `Worker`. See the [AudioWorklet guide](/audio-context/guides/audio-worklet).

Recent additions include [DynamicsCompressorNode](https://developer.mozilla.org/docs/Web/API/DynamicsCompressorNode) for compression workflows and channel routing helpers like [ChannelSplitterNode](https://developer.mozilla.org/docs/Web/API/ChannelSplitterNode) and [ChannelMergerNode](https://developer.mozilla.org/docs/Web/API/ChannelMergerNode).

## Lifecycle and routing

- [`resume()`](https://developer.mozilla.org/docs/Web/API/AudioContext/resume)
- [`suspend()`](https://developer.mozilla.org/docs/Web/API/AudioContext/suspend)
- [`close()`](https://developer.mozilla.org/docs/Web/API/AudioContext/close)
- [`state`](https://developer.mozilla.org/docs/Web/API/BaseAudioContext/state)
- [`onstatechange`](https://developer.mozilla.org/docs/Web/API/BaseAudioContext/statechange_event)
- [`sinkId`](https://developer.mozilla.org/docs/Web/API/AudioContext/sinkId)
- [`setSinkId(deviceId)`](https://developer.mozilla.org/docs/Web/API/AudioContext/setSinkId)
- [`startRendering()`](https://developer.mozilla.org/docs/Web/API/OfflineAudioContext/startRendering), [`suspend(when)`](https://developer.mozilla.org/docs/Web/API/OfflineAudioContext/suspend) and [`resume()`](https://developer.mozilla.org/docs/Web/API/OfflineAudioContext/resume) on `OfflineAudioContext`
- [`connect(destination, output, input)`](https://developer.mozilla.org/docs/Web/API/AudioNode/connect) to a node, or `connect(param, output)` to an `AudioParam`
- [`disconnect()`](https://developer.mozilla.org/docs/Web/API/AudioNode/disconnect) with no arguments, an output index, or a destination node or param with optional output and input indexes
- [`channelCount`](https://developer.mozilla.org/docs/Web/API/AudioNode/channelCount), [`channelCountMode`](https://developer.mozilla.org/docs/Web/API/AudioNode/channelCountMode) and [`channelInterpretation`](https://developer.mozilla.org/docs/Web/API/AudioNode/channelInterpretation)

`createMediaStreamSource`, `createMediaStreamTrackSource` and `createMediaStreamDestination` exist but throw `NotSupportedError`: NativeScript has no `MediaStream`.

## Platform support

Versions are `@nativescript/audio-context` releases. 2.0.4 shipped with canvas 3.0.13, 2.0.6 with canvas 3.0.21, 2.0.7 with canvas 3.0.22 and 2.0.9 with canvas 3.0.25.

| Feature | iOS | Android | Windows | Linux |
| --- | --- | --- | --- | --- |
| `OfflineAudioContext` | 2.0.6 | Yes | Yes | Yes |
| `OfflineAudioContext.suspend(when)` and `resume()` | 2.0.6 | 2.0.6 | 2.0.6 | 2.0.6 |
| `AudioWorklet` and `AudioWorkletNode`, realtime and offline | 2.0.6 | 2.0.6 | 2.0.6 | 2.0.6 |
| Sample-accurate `start(when, offset, duration)` and `stop(when)` | 2.0.4 | 2.0.4 | Yes | Yes |
| `connect(AudioParam)` | 2.0.6 | 2.0.6 | Yes | Yes |
| Targeted `disconnect(...)` | 2.0.6 | 2.0.6 | Yes | Yes |
| `channelCount`, `channelCountMode` and `channelInterpretation` mixing | 2.0.7 | 2.0.6 | Yes | Yes |

"Yes" means the feature has worked since 2.0.0. On Windows and Linux the graph is rendered by the [web-audio-api](https://github.com/orottier/web-audio-api-rs) engine.

Platform notes:

- AudioWorklet on iOS needs `@nativescript/ios` 9.1 or later.
- `PannerNode` with `panningModel: 'HRTF'` convolves with the MIT KEMAR head-related impulse responses on Android from 2.0.6 and on iOS from 2.0.7.
- On iOS a realtime `AudioContext` renders in 128-frame quanta from 2.0.7: it runs from construction at the requested `sampleRate` (otherwise the device's), `currentTime` counts its own frames from 0, and `AudioParam.value` reads the automated value.
- On iOS, setting `AudioParam.value` often (for example once per animation frame) no longer slows rendering the longer the app runs, from 2.0.9. Automation events that are already in the past are folded into a single value.
- See [Installation](/audio-context/installation#ios-audio-session) for how the plugin configures the iOS audio session.

## Web-style factory method parity

```ts
import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext();

// Same creation flow web audio developers expect.
const gain = ctx.createGain();
const filter = ctx.createBiquadFilter();
const panner = ctx.createPanner();
const stereo = ctx.createStereoPanner();
const delay = ctx.createDelay();
const analyser = ctx.createAnalyser();
const shaper = ctx.createWaveShaper();
const convolver = ctx.createConvolver();
const compressor = ctx.createDynamicsCompressor();
const split = ctx.createChannelSplitter({ numberOfOutputs: 2 });
const merge = ctx.createChannelMerger({ numberOfInputs: 2 });

const osc = ctx.createOscillator();
const source = ctx.createBufferSource();

osc.connect(filter);
filter.connect(compressor);
compressor.connect(gain);
gain.connect(ctx.destination);
```

## Optional global polyfill integration

If your app also uses `@nativescript/canvas-polyfill`, browser-like audio globals can be registered for compatibility with libraries that expect them:

- [AudioContext](https://developer.mozilla.org/docs/Web/API/AudioContext)
- [webkitAudioContext](https://developer.mozilla.org/docs/Web/API/AudioContext)
- [OfflineAudioContext](https://developer.mozilla.org/docs/Web/API/OfflineAudioContext)
- Node constructors such as [GainNode](https://developer.mozilla.org/docs/Web/API/GainNode) and [PannerNode](https://developer.mozilla.org/docs/Web/API/PannerNode)
- [AudioWorklet](https://developer.mozilla.org/docs/Web/API/AudioWorklet) and [AudioWorkletNode](https://developer.mozilla.org/docs/Web/API/AudioWorkletNode)

## Related docs

- [Quick Start](/audio-context/quick-start)
- [Web API Samples](/audio-context/guides/web-api-samples)
- [Dynamics Compression](/audio-context/guides/dynamics-compression)
- [Routing and Mixing](/audio-context/guides/routing-and-mixing)
- [Decode and Play Audio](/audio-context/guides/decode-and-play)
- [Offline Rendering](/audio-context/guides/offline-rendering)
- [AudioWorklet](/audio-context/guides/audio-worklet)
