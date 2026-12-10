---
title: Installation
description: Install @nativescript/audio-context and prepare your app.
---

# Installation

Install with NativeScript CLI:

```bash
ns plugin add @nativescript/audio-context
```

Or install with npm:

```bash
npm install @nativescript/audio-context
```

## Requirements

- `@nativescript/audio-context` 2.x requires **NativeScript 9.1 or later**. Pair it with `@nativescript/canvas` 3.x if you use both packages.
- Supported platforms: iOS, tvOS, visionOS, Android, Windows, Xbox and Linux. The tvOS simulator build is arm64 only, so use an Apple silicon Mac to run it in the simulator.
- On Windows and Linux the graph is rendered by the [web-audio-api](https://github.com/orottier/web-audio-api-rs) engine, playing through WASAPI on Windows and ALSA on Linux (PulseAudio and PipeWire work through their ALSA plugins). `decodeAudioData` reads WAV, MP3, Ogg Vorbis, FLAC and AAC. A `WaveShaperNode` takes only one curve: assigning a second throws `InvalidStateError`.

## iOS audio session

On iOS a realtime `AudioContext` sets the app's shared `AVAudioSession` to the Playback category and activates it. An `OfflineAudioContext` leaves the session alone.

- If your app has already put the session in the Playback category with the `MixWithOthers` or `DuckOthers` option, the plugin keeps those two options when it applies the category. It applies no other category options.
- The session's preferred sample rate is the highest `sampleRate` among the open contexts. A context created without one uses the device's rate.
- The preferred IO buffer duration is the shortest `latencyHint` among the open contexts: `'interactive'` is 5 ms, `'balanced'` 12 ms and `'playback'` 25 ms, and a number is read as seconds. The value is clamped to between 1 ms and 500 ms. A context created without a `latencyHint` doesn't set one.
- While a context is playing, the plugin defers changes to the preferred sample rate and buffer duration.

To let your audio mix with other apps' audio, set the category yourself, before creating the context:

```ts
import { AudioContext } from '@nativescript/audio-context';

if (__APPLE__) {
  AVAudioSession.sharedInstance().setCategoryWithOptionsError(AVAudioSessionCategoryPlayback, AVAudioSessionCategoryOptions.MixWithOthers);
}

const ctx = new AudioContext({ latencyHint: 'interactive' });
```

Before `@nativescript/audio-context` 2.0.4 (released with canvas 3.0.13), the plugin requested the `DefaultToSpeaker`, `AllowBluetoothA2DP` and `AllowAirPlay` options, which iOS rejects for the Playback category, so setting the category failed. Playback routes to the speaker, Bluetooth and AirPlay without them.

## Verify setup

Create a context and log the initial state:

```ts
import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext();
console.log(ctx.state);
```

## Recommended next step

After installation, continue with [Quick Start](/audio-context/quick-start) to create your first signal chain.
