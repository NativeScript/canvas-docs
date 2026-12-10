<script setup lang="ts">
import PackageHome from './PackageHome.vue';

const facts = [
  { term: '2d', text: 'Drawn by Skia on the GPU: paths, text, images, filters and compositing.' },
  { term: 'webgl / webgl2', text: 'WebGL 1 and 2, the contexts Three.js and Pixi.js render through. Not on visionOS or Mac Catalyst.' },
  { term: 'webgpu', text: 'Render and compute pipelines in WGSL. navigator.gpu comes from @nativescript/canvas-polyfill.' },
  { term: 'bitmaprenderer', text: 'Show an ImageBitmap in a view with transferFromImageBitmap().' },
];

const code = `let canvas;
let ctx;

export function canvasReady(args) {
  canvas = args.object;
  ctx = canvas.getContext('2d');

  ctx.fillStyle = '#22c55e';
  ctx.fillRect(10, 10, 150, 100);
}`;

const groups = [
  {
    title: 'Start',
    links: [
      { href: '/canvas/installation', label: 'Installation', text: 'Platform minimums, contexts per platform, and setup for each framework.' },
      { href: '/canvas/quick-start', label: 'Quick start', text: 'A first frame in 2D, WebGL and WebGPU.' },
      { href: '/canvas/upgrading', label: 'Upgrading to 3.0', text: 'What changed from 2.x, and in each 3.0.x release.' },
    ],
  },
  {
    title: 'Guides',
    links: [
      { href: '/canvas/guides/web-api-samples', label: 'Web API samples', text: 'Browser canvas examples, adapted to NativeScript.' },
      { href: '/canvas/guides/canvas-2d-recipes', label: 'Canvas 2D recipes', text: 'Paths, gradients, text, clipping, pixel access and export.' },
      { href: '/canvas/guides/webgl-recipes', label: 'WebGL recipes', text: 'From a clear color to shaders, buffers, uniforms and blending.' },
      { href: '/canvas/guides/webgpu-recipes', label: 'WebGPU recipes', text: 'A clear pass, WGSL shaders, pipelines and uniform buffers.' },
      { href: '/canvas/guides/images-and-bitmaps', label: 'Images and ImageBitmap', text: 'Load images, create bitmaps from any source, and composite canvases.' },
      { href: '/canvas/guides/offscreen-canvas', label: 'OffscreenCanvas and workers', text: 'Draw off screen, or move rendering to a worker.' },
      { href: '/canvas/guides/html-in-canvas', label: 'Drawing views into a canvas', text: 'Draw NativeScript views with any transform; touches still reach them.' },
      { href: '/canvas/guides/fonts', label: 'Fonts', text: 'Load fonts with FontFace and use them in 2D text.' },
    ],
  },
  {
    title: 'Reference',
    links: [
      { href: '/canvas/rendering-contexts', label: 'Rendering contexts', text: 'Context attributes and the backend each platform uses.' },
      { href: '/canvas/events', label: 'Events and input', text: 'Lifecycle, pointer, touch, keyboard and pointer lock.' },
      { href: '/canvas/compatibility', label: 'Web API compatibility', text: 'What is implemented, API by API, and what is not yet.' },
      { href: '/canvas/api', label: 'API overview', text: 'Globals, non-standard extras and type imports.' },
      { href: '/canvas/performance', label: 'Performance', text: 'Measured costs per operation, and the practices that keep frames fast.' },
      { href: '/canvas/ecosystem', label: 'Ecosystem packages', text: 'SVG, polyfill, media, gamepad and audio packages, and framework adapters.' },
    ],
  },
];
</script>

<template>
  <PackageHome
    name="@nativescript/canvas"
    install="npm install @nativescript/canvas"
    :primary="{ href: '/canvas/quick-start', label: 'Quick start' }"
    :secondary="{ href: '/canvas-playground/', label: 'Open the playground' }"
    :platforms="{ label: 'Runs on iOS 12+, Mac Catalyst 14+, tvOS 13+, visionOS, Android API 21+, Windows, Xbox and Linux', href: '/canvas/installation#platform-support' }"
    facts-title="Contexts"
    :facts="facts"
    :code="code"
    code-file="main-page.ts"
    :groups="groups"
  >
    <template #lede>
      The browser's canvas for NativeScript apps. Add a <code>Canvas</code> view, wait for <code>ready</code>, and call
      <code>getContext()</code>. Code written for a browser canvas, and libraries built on one, carry over.
    </template>
  </PackageHome>
</template>
