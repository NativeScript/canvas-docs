---
title: AudioWorklet
description: Run your own audio processing code with AudioWorkletNode on iOS, Android, Windows and Linux.
---

# AudioWorklet

`AudioWorklet` lets you write a processor in JavaScript and run it as a node in the audio graph. The API matches the web: load a module with `context.audioWorklet.addModule(url)`, register a processor in it with `registerProcessor`, then create nodes with `new AudioWorkletNode(context, name, options)`.

AudioWorklet is available on iOS, Android, Windows and Linux, in both `AudioContext` and `OfflineAudioContext`, from `@nativescript/audio-context` 2.0.6 (released with canvas 3.0.21).

## How it runs

- Each context gets one `Worker` that acts as its `AudioWorkletGlobalScope`. Processors run in that Worker, not on the app's JS thread.
- Every module you add to a context is evaluated in that context's Worker. Call `addModule` again for each new context.
- `context.audioWorklet` is `undefined` when the JavaScript runtime has no `Worker`. Check for it before calling `addModule`.
- On iOS the Worker needs `@nativescript/ios` 9.1 or later. Earlier runtimes give Workers no timers, so `addModule` rejects.

## 1. Write a processor

A processor module is a plain script. It runs with these globals: `AudioWorkletProcessor`, `registerProcessor`, `sampleRate`, `currentFrame` and `currentTime`.

```js
// src/worklets/bit-crusher.js
class BitCrusher extends AudioWorkletProcessor {
  static get parameterDescriptors() {
    return [{ name: 'bits', defaultValue: 8, minValue: 1, maxValue: 16, automationRate: 'k-rate' }];
  }

  constructor(options) {
    super();
    this.mix = options.processorOptions ? options.processorOptions.mix : 1;
    this.port.onmessage = (event) => {
      if (typeof event.data.mix === 'number') this.mix = event.data.mix;
    };
  }

  process(inputs, outputs, parameters) {
    const input = inputs[0];
    const output = outputs[0];
    const step = Math.pow(0.5, parameters.bits[0] - 1);

    for (let c = 0; c < output.length; c++) {
      const src = input[c];
      const dst = output[c];
      // An input with nothing playing into it has no channels.
      if (!src) continue;
      for (let i = 0; i < dst.length; i++) {
        const crushed = Math.round(src[i] / step) * step;
        dst[i] = this.mix * crushed + (1 - this.mix) * src[i];
      }
    }

    // Return false to stop processing; the node then outputs silence.
    return true;
  }
}

registerProcessor('bit-crusher', BitCrusher);
```

## 2. Ship the module with your app

`addModule` reads the module source and evaluates it in the Worker, so the file has to exist in the built app as a separate file. Do not `import` it from your app code: the bundler would put it in your app bundle and run it on the main thread, which has no `registerProcessor`.

With `@nativescript/webpack`, copy the file into the build with a copy rule. The glob is relative to the folder of your app's entry file, and the file keeps its relative path in the build:

```js
// webpack.config.js
const webpack = require('@nativescript/webpack');

module.exports = (env) => {
  webpack.init(env);

  webpack.Utils.addCopyRule('worklets/**');

  return webpack.resolveConfig();
};
```

`addModule(url)` accepts:

- `~/path`, which resolves against the app folder (for example `~/worklets/bit-crusher.js`).
- A relative path such as `worklets/bit-crusher.js`, also resolved against the app folder.
- An absolute path or a `file://` URL. An absolute path that doesn't exist is retried against the app folder, so bundler asset URLs such as `/assets/processor.js` work.
- A `data:` URL.
- An `http(s):` or `blob:` URL, loaded with the runtime's `fetch`.

The source is evaluated as a classic script. If it fails to parse because it uses `import` or `export`, a module loaded from a file is loaded again with dynamic `import()`. A module passed as a `data:` URL must be a classic script.

### Inline module

To skip the copy step, keep the processor source in a string and pass it as a `data:` URL:

```ts
const NOISE = `
class Noise extends AudioWorkletProcessor {
  process(inputs, outputs) {
    for (const channel of outputs[0]) {
      for (let i = 0; i < channel.length; i++) channel[i] = Math.random() * 2 - 1;
    }
    return true;
  }
}
registerProcessor('noise', Noise);
`;

await ctx.audioWorklet.addModule('data:text/javascript,' + encodeURIComponent(NOISE));
```

## 3. Create and connect the node

Wait for `addModule` to resolve before creating a node. Creating an `AudioWorkletNode` for a name that isn't registered yet throws `InvalidStateError`.

```ts
import { AudioContext, AudioWorkletNode } from '@nativescript/audio-context';

const ctx = new AudioContext();

if (!ctx.audioWorklet) {
  throw new Error('AudioWorklet needs a JavaScript runtime with Worker support');
}

await ctx.audioWorklet.addModule('~/worklets/bit-crusher.js');

const crusher = new AudioWorkletNode(ctx, 'bit-crusher', {
  parameterData: { bits: 6 },
  processorOptions: { mix: 0.8 },
});

crusher.onprocessorerror = (event) => {
  console.error('bit-crusher failed:', event.message);
};

const osc = ctx.createOscillator({ type: 'sawtooth', frequency: 110 });
osc.connect(crusher);
crusher.connect(ctx.destination);

await ctx.resume();
osc.start();

// Parameters are regular AudioParams: automate them or connect audio to them.
const bits = crusher.parameters.get('bits');
bits.setValueAtTime(6, ctx.currentTime);
bits.linearRampToValueAtTime(2, ctx.currentTime + 3);

// Messages reach the processor's port in the Worker.
crusher.port.postMessage({ mix: 0.5 });
```

If the processor's constructor or `process()` throws, the node fires `processorerror` with the error message and outputs silence from then on.

## Node options

`AudioWorkletNode` takes the web's options:

| Option | Default | Notes |
| --- | --- | --- |
| `numberOfInputs` | `1` | `0` makes the node a source. |
| `numberOfOutputs` | `1` | `numberOfInputs` and `numberOfOutputs` can't both be `0` (`NotSupportedError`). |
| `outputChannelCount` | see below | One entry per output, each from 1 to 32 (`NotSupportedError`). Its length must equal `numberOfOutputs` (`IndexSizeError`). |
| `parameterData` | `{}` | Initial values for the processor's `parameterDescriptors`. |
| `processorOptions` | `undefined` | Passed to the processor constructor as `options.processorOptions`. |
| `channelCount`, `channelCountMode`, `channelInterpretation` | `2`, `'max'`, `'speakers'` | How each input mixes the connections into it. |

On iOS and Android, without `outputChannelCount`, a node with one input and one output gives its output the same number of channels as the input's `channelCount`; otherwise each output has one channel.

## Offline rendering

Worklets work in an `OfflineAudioContext`. Rendering waits for the Worker each quantum, so the output is sample-exact:

```ts
import { AudioWorkletNode, OfflineAudioContext } from '@nativescript/audio-context';

const sampleRate = 48000;
const off = new OfflineAudioContext(1, sampleRate, sampleRate);

await off.audioWorklet.addModule('~/worklets/bit-crusher.js');

const crusher = new AudioWorkletNode(off, 'bit-crusher', { parameterData: { bits: 4 } });
const osc = off.createOscillator({ type: 'sine', frequency: 220 });

osc.connect(crusher);
crusher.connect(off.destination);
osc.start();

const rendered = await off.startRendering();
```

A param change made while the render is held at an `OfflineAudioContext.suspend(when)` reaches the processor from that frame. See [Offline Rendering](/audio-context/guides/offline-rendering#suspend-and-resume).

## Platform notes

| | iOS | Android | Windows and Linux |
| --- | --- | --- | --- |
| Realtime and offline contexts | Yes | Yes | Yes |
| Channels per input | Up to 8 | Up to 8 | Up to 8 |
| Channels per output | Up to 8 | Up to 8 | Up to 8, or up to 32 when set with `outputChannelCount` |

A channel count above the limit throws `NotSupportedError` on iOS and Android. Android also allows at most 16 inputs and 16 outputs per node.

- In a realtime context a worklet's output plays about one device buffer late, and its params and inputs reach `process()` that much early. Offline rendering has no such offset.
- Each input sums every connection into it and mixes it up or down by its `channelCount`, `channelCountMode` and `channelInterpretation`, with the speaker rules for mono, stereo, quad and 5.1.
- On iOS and Android a connected node keeps playing without a JavaScript reference, as in browsers, until you call `disconnect()` or the context closes.
- On Android the node shares its sample buffer with native code through a `SharedArrayBuffer`. If the runtime copies that buffer instead of sharing it, the constructor throws `NotSupportedError` rather than playing silence.
- `addModule` rejects with `InvalidStateError` on a closed context, with `AbortError` when the module throws while it is evaluated or a fetched URL fails, and with an error naming the path when a module file doesn't exist.

## Related docs

- [Offline Rendering](/audio-context/guides/offline-rendering)
- [Routing and Mixing](/audio-context/guides/routing-and-mixing)
- [Supported API Surface](/audio-context/api-surface)
