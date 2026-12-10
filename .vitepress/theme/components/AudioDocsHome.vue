<script setup lang="ts">
import PackageHome from './PackageHome.vue';

const facts = [
  { term: 'AudioContext', text: 'A real-time graph. Call resume() before playback and close() when done.' },
  { term: 'OfflineAudioContext', text: 'Render a graph faster than real time into an AudioBuffer, with suspend() and resume().' },
  { term: 'sources', text: 'Oscillator, AudioBufferSource, ConstantSource and MediaElementAudioSource nodes.' },
  { term: 'effects', text: 'Gain, BiquadFilter, IIRFilter, Delay, Convolver, WaveShaper and DynamicsCompressor.' },
  { term: 'space + analysis', text: 'Panner, StereoPanner, AudioListener, channel splitter and merger, Analyser.' },
  { term: 'AudioWorkletNode', text: 'Your own processor, written in JavaScript and run inside the graph.' },
];

const code = `import { AudioContext } from '@nativescript/audio-context';

const ctx = new AudioContext({ latencyHint: 'interactive' });

const osc = ctx.createOscillator({ type: 'sine', frequency: 440 });
const gain = ctx.createGain({ gain: 0.12 });

osc.connect(gain);
gain.connect(ctx.destination);

await ctx.resume();
osc.start();`;

const groups = [
  {
    title: 'Start',
    links: [
      { href: '/audio-context/installation', label: 'Installation', text: 'Supported platforms, the engine on each, and the iOS audio session.' },
      { href: '/audio-context/quick-start', label: 'Quick start', text: 'An oscillator through a gain node to the speakers.' },
    ],
  },
  {
    title: 'Guides',
    links: [
      { href: '/audio-context/guides/web-api-samples', label: 'Web API samples', text: 'Envelopes, filter sweeps, panning, delay and more, with a live preview.' },
      { href: '/audio-context/guides/decode-and-play', label: 'Decode and play audio', text: 'Load files or base64 data, then schedule playback.' },
      { href: '/audio-context/guides/routing-and-mixing', label: 'Routing and mixing', text: 'Fan out, merge channels, modulate params and build feedback loops.' },
      { href: '/audio-context/guides/dynamics-compression', label: 'Dynamics compression', text: 'Compressor chains, parallel compression and EQ.' },
      { href: '/audio-context/guides/media-element-source', label: 'Media element source', text: 'Run a playing media element through the graph.' },
      { href: '/audio-context/guides/offline-rendering', label: 'Offline rendering', text: 'Render to a buffer, with suspend and resume.' },
      { href: '/audio-context/guides/audio-worklet', label: 'AudioWorklet', text: 'Write a processor, ship the module file, and run it on each platform.' },
    ],
  },
  {
    title: 'Reference',
    links: [
      { href: '/audio-context/api-surface', label: 'Supported API surface', text: 'Every node and method, with support per platform.' },
    ],
  },
];
</script>

<template>
  <PackageHome
    name="@nativescript/audio-context"
    install="npm install @nativescript/audio-context"
    :primary="{ href: '/audio-context/quick-start', label: 'Quick start' }"
    :secondary="{ href: '/audio-context/guides/web-api-samples', label: 'Samples' }"
    :platforms="{ label: 'Runs on iOS, tvOS, visionOS, Android, Windows, Xbox and Linux', href: '/audio-context/installation' }"
    facts-title="What you can build with"
    :facts="facts"
    :code="code"
    code-file="tone.ts"
    :groups="groups"
  >
    <template #lede>
      The Web Audio API for NativeScript apps. Build a graph of nodes on an <code>AudioContext</code> the way you
      would in a browser, rendered natively on each platform.
    </template>
  </PackageHome>
</template>
