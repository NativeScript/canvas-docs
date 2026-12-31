<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue';
import { createHighlighter } from 'shiki';

const particleCanvas = ref<HTMLCanvasElement | null>(null);

let frameId = 0;
let resizeObserver: ResizeObserver | null = null;
let disposePreview: (() => void) | null = null;
const pointer = { x: 0, y: 0 };

async function startParticlePreview() {
  const canvas = particleCanvas.value;
  if (!canvas || typeof window === 'undefined') {
    return;
  }

  try {
    const THREE = await import(/* @vite-ignore */ 'https://esm.sh/three@0.160.0');
    const renderer = new THREE.WebGLRenderer({
      canvas,
      antialias: true,
      alpha: false,
      preserveDrawingBuffer: true,
      powerPreference: 'high-performance',
    });

    renderer.setClearColor(0x020617, 1);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));

    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(54, 1, 0.1, 100);
    camera.position.set(0, 0, 4.1);

    const count = 6200;
    const positions = new Float32Array(count * 3);
    const colors = new Float32Array(count * 3);

    for (let i = 0; i < count; i += 1) {
      const phi = Math.acos(2 * Math.random() - 1);
      const theta = Math.random() * Math.PI * 2;
      const radius = 1.08 + Math.random() * 0.38;
      const index = i * 3;
      positions[index] = Math.sin(phi) * Math.cos(theta) * radius;
      positions[index + 1] = Math.sin(phi) * Math.sin(theta) * radius;
      positions[index + 2] = Math.cos(phi) * radius;

      const color = new THREE.Color().setHSL(phi / Math.PI, 0.72, 0.58);
      colors[index] = color.r;
      colors[index + 1] = color.g;
      colors[index + 2] = color.b;
    }

    const geometry = new THREE.BufferGeometry();
    geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
    geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

    const material = new THREE.PointsMaterial({
      size: 0.024,
      vertexColors: true,
      transparent: true,
      opacity: 0.94,
      depthWrite: false,
    });

    const points = new THREE.Points(geometry, material);
    scene.add(points);

    const onPointerMove = (event: PointerEvent) => {
      const rect = canvas.getBoundingClientRect();
      pointer.x = ((event.clientX - rect.left) / rect.width - 0.5) * 2;
      pointer.y = ((event.clientY - rect.top) / rect.height - 0.5) * 2;
    };

    const resize = () => {
      const width = Math.max(1, canvas.clientWidth);
      const height = Math.max(1, canvas.clientHeight);
      renderer.setSize(width, height, false);
      camera.aspect = width / height;
      camera.updateProjectionMatrix();
      material.size = width < 720 ? 0.03 : 0.024;
    };

    const render = (time: number) => {
      const drift = time * 0.00014;
      points.rotation.x += (pointer.y * 0.38 - points.rotation.x) * 0.03;
      points.rotation.y = drift + pointer.x * 0.28;
      points.rotation.z = Math.sin(time * 0.0002) * 0.08;
      renderer.render(scene, camera);
      frameId = window.requestAnimationFrame(render);
    };

    canvas.addEventListener('pointermove', onPointerMove, { passive: true });
    resizeObserver = new ResizeObserver(resize);
    resizeObserver.observe(canvas);
    resize();
    frameId = window.requestAnimationFrame(render);

    disposePreview = () => {
      window.cancelAnimationFrame(frameId);
      canvas.removeEventListener('pointermove', onPointerMove);
      resizeObserver?.disconnect();
      geometry.dispose();
      material.dispose();
      renderer.dispose();
    };
  } catch (error) {
    console.error('Canvas homepage particle preview failed:', error);
  }
}

const pageXml = `<Page xmlns:canvas="@nativescript/canvas">
  <canvas:Canvas width="100%" height="100%" ready="onReady" />
</Page>`;

const pageTs = `export function onReady(args) {
  const canvas = args.object;
  const ctx = canvas.getContext('2d');

  const g = ctx.createLinearGradient(0, 0, 300, 0);
  g.addColorStop(0, '#f75930');
  g.addColorStop(1, '#38bdf8');

  ctx.fillStyle = g;
  ctx.beginPath();
  ctx.roundRect(20, 20, 300, 160, 16);
  ctx.fill();
}`;

const codeTabs = [
  { id: 'ts', label: 'main-page.ts', lang: 'typescript', code: pageTs },
  { id: 'xml', label: 'main-page.xml', lang: 'xml', code: pageXml },
];
const activeTab = ref('ts');
const highlighted = ref<Record<string, string>>({});

async function highlightCode() {
  const highlighter = await createHighlighter({ themes: ['github-dark'], langs: ['typescript', 'xml'] });
  const out: Record<string, string> = {};
  for (const tab of codeTabs) {
    out[tab.id] = highlighter.codeToHtml(tab.code, { lang: tab.lang, theme: 'github-dark' });
  }
  highlighted.value = out;
}

const installCommand = 'npm install @nativescript/canvas';
const copied = ref(false);
async function copyInstall() {
  try {
    await navigator.clipboard.writeText(installCommand);
    copied.value = true;
    window.setTimeout(() => (copied.value = false), 1600);
  } catch {
    /* clipboard unavailable */
  }
}

const contexts = [
  { name: '2d', text: 'Canvas 2D drawn by Skia on the GPU: paths, text, images, filters and compositing.' },
  { name: 'webgl / webgl2', text: 'WebGL 1 and WebGL 2, the contexts Three.js and Pixi.js render through.' },
  { name: 'webgpu', text: 'Render and compute pipelines through navigator.gpu, written in WGSL.' },
  { name: 'bitmaprenderer', text: 'Show an ImageBitmap in a view with transferFromImageBitmap().' },
];

const platforms = [
  { name: 'iOS', min: '12.0+', backend: 'Metal' },
  { name: 'Android', min: 'API 21+', backend: 'Vulkan or GL' },
  { name: 'tvOS', min: '13.0+', backend: 'Metal' },
  { name: 'visionOS', min: '1.0+', backend: 'Metal' },
  { name: 'Windows', min: 'x64, arm64', backend: 'Direct3D 12' },
  { name: 'Linux', min: 'x64, arm64', backend: 'GL and Vulkan' },
];

type Sample = { id: string; title: string; teaches: string; api: string };
const samplePath: { title: string; blurb: string; link?: { href: string; label: string }; samples: Sample[] }[] = [
  {
    title: 'Drawing',
    blurb: 'The 2D context: shapes, text and transforms.',
    samples: [
      { id: 'hello-world', title: 'Hello World', teaches: 'fillRect, gradients and fillText', api: '2D' },
      { id: 'shapes-paths', title: 'Shapes and paths', teaches: 'arc, bezierCurveTo, lineJoin and fill rules', api: '2D' },
      { id: 'analog-clock', title: 'Analog clock', teaches: 'translate, rotate, save/restore and a frame loop', api: '2D' },
    ],
  },
  {
    title: 'Motion and input',
    blurb: 'Animation state, touch handling and simple physics.',
    samples: [
      { id: 'bouncing', title: 'Bouncing balls', teaches: 'requestAnimationFrame, per-object state, motion trails', api: '2D' },
      { id: 'verlet-cloth', title: 'Verlet cloth', teaches: 'Pointer input, distance constraints, iterative solving', api: '2D' },
      { id: 'collisions', title: 'Ball pit', teaches: '900 bodies with a spatial hash, typed arrays and batched paths', api: '2D' },
    ],
  },
  {
    title: 'Shaders',
    blurb: 'Programming the GPU directly with GLSL.',
    samples: [
      { id: 'webgl-triangle', title: 'WebGL triangle', teaches: 'Compiling shaders, vertex buffers and uniforms', api: 'WebGL' },
      { id: 'webgl2-instanced', title: 'Instanced galaxy', teaches: '40,000 sprites in one instanced draw call', api: 'WebGL2' },
      { id: 'webgl-raymarch', title: 'Raymarched spheres', teaches: 'Signed distance fields and lighting in a fragment shader', api: 'WebGL' },
    ],
  },
  {
    title: 'Three.js and WebGPU',
    blurb: 'Libraries on top of the canvas, then the newest GPU API.',
    samples: [
      { id: 'three-canvas-texture', title: '2D canvas on a cube', teaches: 'An OffscreenCanvas as a live Three.js texture', api: 'Three.js' },
      { id: 'webgpu-triangle', title: 'WebGPU triangle', teaches: 'Adapters, devices, WGSL and a render pipeline', api: 'WebGPU' },
      { id: 'webgpu-boids', title: 'Compute boids', teaches: 'Flocking in a compute shader with storage buffers', api: 'WebGPU' },
    ],
  },
  {
    title: 'Ray tracing',
    blurb: 'In plain shaders, then with hardware ray queries. Drag to orbit.',
    link: { href: '/canvas/guides/webgpu-ray-queries', label: 'Ray queries on native GPUs' },
    samples: [
      { id: 'webgl2-path-tracer', title: 'Path-traced spheres', teaches: 'Glass, metal and soft shadows in one fragment shader, averaged over frames', api: 'WebGL2' },
      { id: 'webgpu-path-tracer', title: 'Path-traced mesh', teaches: 'A compute shader walking a BVH of 9,600 triangles', api: 'WebGPU' },
      { id: 'webgpu-ray-query-path-tracer', title: 'Ray queries', teaches: '1.2 million triangles, with the BVH built and searched by the GPU', api: 'WebGPU, native only' },
      { id: 'webgpu-ray-query-boxes', title: 'Ray-traced boxes', teaches: 'Shadows and reflections of 1,500 moving boxes, in a scene rebuilt every frame', api: 'WebGPU, native only' },
    ],
  },
];

const docGroups = [
  {
    title: 'Get started',
    links: [
      { href: '/canvas/installation', label: 'Installation' },
      { href: '/canvas/quick-start', label: 'Quick start' },
      { href: '/canvas/upgrading', label: 'Upgrading to 3.0' },
      { href: '/canvas-playground/', label: 'Playground' },
    ],
  },
  {
    title: 'Guides',
    links: [
      { href: '/canvas/guides/canvas-2d-recipes', label: 'Canvas 2D recipes' },
      { href: '/canvas/guides/webgl-recipes', label: 'WebGL recipes' },
      { href: '/canvas/guides/webgpu-recipes', label: 'WebGPU recipes' },
      { href: '/canvas/guides/images-and-bitmaps', label: 'Images and ImageBitmap' },
      { href: '/canvas/guides/offscreen-canvas', label: 'OffscreenCanvas and Workers' },
      { href: '/canvas/guides/fonts', label: 'Fonts' },
    ],
  },
  {
    title: 'Reference',
    links: [
      { href: '/canvas/rendering-contexts', label: 'Rendering contexts' },
      { href: '/canvas/events', label: 'Events and input' },
      { href: '/canvas/performance', label: 'Performance' },
      { href: '/canvas/api', label: 'API overview' },
      { href: '/canvas/compatibility', label: 'Web API compatibility' },
    ],
  },
  {
    title: 'Related packages',
    links: [
      { href: '/plugins/canvas-polyfill', label: '@nativescript/canvas-polyfill' },
      { href: '/canvas-svg/', label: '@nativescript/canvas-svg' },
      { href: '/audio-context/', label: '@nativescript/audio-context' },
      { href: '/plugins/canvas-gamepad', label: '@nativescript/canvas-gamepad' },
      { href: '/plugins/', label: 'All packages' },
    ],
  },
];

let stepNumber = 0;
const numbered = samplePath.map((group) => ({
  ...group,
  samples: group.samples.map((sample) => ({ ...sample, n: String(++stepNumber).padStart(2, '0') })),
}));

onMounted(() => {
  startParticlePreview();
  highlightCode();
});

onBeforeUnmount(() => {
  disposePreview?.();
  disposePreview = null;
});
</script>

<template>
  <main class="canvas-home">
    <section class="hero" aria-labelledby="canvas-home-title">
      <canvas ref="particleCanvas" class="hero__canvas" aria-hidden="true" />
      <div class="hero__shade" aria-hidden="true"></div>

      <div class="hero__inner">
        <h1 id="canvas-home-title">Canvas APIs for native apps</h1>
        <p class="hero__lede">
          <code>@nativescript/canvas</code> gives NativeScript apps the browser's 2D, WebGL, WebGL2 and WebGPU
          contexts, drawn natively on iOS, Android, tvOS, visionOS, Windows and Linux.
        </p>

        <div class="hero__actions">
          <a class="btn btn--primary" href="/canvas/quick-start">Get started</a>
          <a class="btn btn--ghost" href="/canvas-playground/">Open the playground</a>
        </div>

        <div class="install">
          <span class="install__prompt" aria-hidden="true">$</span>
          <code>{{ installCommand }}</code>
          <button type="button" class="install__copy" @click="copyInstall">
            {{ copied ? 'Copied' : 'Copy' }}
          </button>
        </div>
      </div>

      <a class="hero__credit" href="/canvas-playground/?example=three-particles">
        Background: a Three.js particle sphere running on this page. Edit it in the playground.
      </a>
    </section>

    <section class="band">
      <div class="wrap intro">
        <div class="intro__copy">
          <h2>The canvas API you already know</h2>
          <p>
            Add a <code>Canvas</code> view, wait for <code>ready</code>, and call <code>getContext()</code>.
            Code written for a browser canvas, and libraries built on one, carry over.
          </p>
          <dl class="contexts">
            <div v-for="c in contexts" :key="c.name">
              <dt><code>{{ c.name }}</code></dt>
              <dd>{{ c.text }}</dd>
            </div>
          </dl>
        </div>

        <div class="code-card">
          <div class="code-card__tabs" role="tablist" aria-label="Example files">
            <button
              v-for="tab in codeTabs"
              :key="tab.id"
              type="button"
              role="tab"
              :aria-selected="activeTab === tab.id"
              :class="{ active: activeTab === tab.id }"
              @click="activeTab = tab.id"
            >
              {{ tab.label }}
            </button>
          </div>
          <template v-for="tab in codeTabs" :key="tab.id">
            <div v-show="activeTab === tab.id" class="code-card__body">
              <div v-if="highlighted[tab.id]" v-html="highlighted[tab.id]"></div>
              <pre v-else><code>{{ tab.code }}</code></pre>
            </div>
          </template>
        </div>
      </div>

      <div class="wrap">
        <ul class="platforms" aria-label="Supported platforms">
          <li v-for="p in platforms" :key="p.name">
            <strong>{{ p.name }}</strong>
            <span>{{ p.min }}</span>
            <span class="platforms__backend">{{ p.backend }}</span>
          </li>
        </ul>
        <p class="platforms__more">
          Per-context support and backends are listed in <a href="/canvas/installation#platform-support">Platform support</a>.
        </p>
      </div>
    </section>

    <section class="band band--alt" aria-labelledby="samples-title">
      <div class="wrap">
        <header class="section-head">
          <h2 id="samples-title">Samples, simplest first</h2>
          <p>
            Sixteen playground samples, each adding one idea to the last. Open one, change the code, and export it
            as an Angular, React, Vue, Svelte or Solid component.
          </p>
        </header>

        <div v-for="group in numbered" :key="group.title" class="tier">
          <div class="tier__label">
            <h3>{{ group.title }}</h3>
            <p>{{ group.blurb }}</p>
            <a v-if="group.link" :href="group.link.href">{{ group.link.label }}</a>
          </div>
          <ol class="tier__grid" :class="{ 'tier__grid--pair': group.samples.length % 2 === 0 }">
            <li v-for="s in group.samples" :key="s.id">
              <a class="sample" :href="`/canvas-playground/?example=${s.id}`">
                <img :src="`/samples/${s.id}.webp`" :alt="`${s.title} sample output`" loading="lazy" width="720" height="401" />
                <div class="sample__meta">
                  <span class="sample__n">{{ s.n }}</span>
                  <span class="sample__api">{{ s.api }}</span>
                </div>
                <strong>{{ s.title }}</strong>
                <span class="sample__teaches">{{ s.teaches }}</span>
              </a>
            </li>
          </ol>
        </div>

        <p class="samples-more">
          <a href="/canvas-playground/">Browse all playground samples</a>, including Pixi.js, more Three.js scenes and WebGPU compute.
        </p>
      </div>
    </section>

    <section class="band" aria-labelledby="docs-title">
      <div class="wrap">
        <h2 id="docs-title" class="docs-title">Documentation</h2>
        <div class="docs">
          <nav v-for="group in docGroups" :key="group.title" :aria-label="group.title">
            <h3>{{ group.title }}</h3>
            <ul>
              <li v-for="link in group.links" :key="link.href">
                <a :href="link.href">{{ link.label }}</a>
              </li>
            </ul>
          </nav>
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
:global(.canvas-home-page .VPDoc),
:global(.canvas-home-page .VPDoc > .container),
:global(.canvas-home-page .VPDoc > .container > .content),
:global(.canvas-home-page .VPDoc .content-container),
:global(.canvas-home-page .VPDoc .vp-doc),
:global(.canvas-home-page .VPDoc .vp-doc > div) {
  margin: 0 !important;
  padding: 0 !important;
  width: 100% !important;
  max-width: none !important;
}

:global(.canvas-home-page .VPDocFooter),
:global(.canvas-home-page .VPDocAside) {
  display: none !important;
}

.canvas-home {
  --bg: #ffffff;
  --bg-alt: #f6f7f9;
  --fg: #0f172a;
  --muted: #526071;
  --line: #e3e7ed;
  --card: #ffffff;
  --accent: #e5532d;
  width: 100%;
  overflow-x: hidden;
  background: var(--bg);
  color: var(--fg);
}

:global(.dark .canvas-home) {
  --bg: #0b0f17;
  --bg-alt: #0f141e;
  --fg: #e8ecf2;
  --muted: #98a3b3;
  --line: #1f2735;
  --card: #121925;
  --accent: #ff7a52;
}

.canvas-home :deep(code) {
  font-family: var(--vp-font-family-mono);
}

.wrap {
  width: min(100%, 1180px);
  margin: 0 auto;
  padding: 0 1.5rem;
}

h2 {
  margin: 0;
  border: 0;
  padding: 0;
  color: var(--fg);
  font-size: clamp(1.6rem, 2.6vw, 2.1rem);
  font-weight: 700;
  letter-spacing: -0.015em;
  line-height: 1.2;
}

h3 {
  margin: 0;
  color: var(--fg);
  font-size: 1rem;
  font-weight: 650;
  line-height: 1.4;
}

/* Hero */

.hero {
  position: relative;
  isolation: isolate;
  display: flex;
  min-height: min(680px, calc(100svh - var(--vp-nav-height)));
  overflow: hidden;
  background: #020617;
}

.hero__canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  touch-action: none;
}

.hero__shade {
  position: absolute;
  inset: 0;
  z-index: 1;
  pointer-events: none;
  background: linear-gradient(90deg, rgba(2, 6, 23, 0.94) 0%, rgba(2, 6, 23, 0.8) 38%, rgba(2, 6, 23, 0.15) 75%);
}

.hero__inner {
  position: relative;
  z-index: 2;
  display: flex;
  width: min(100%, 1180px);
  flex-direction: column;
  justify-content: center;
  margin: 0 auto;
  padding: 4rem 1.5rem 5rem;
  pointer-events: none;
}

.hero__inner > * {
  pointer-events: auto;
}

.hero h1 {
  max-width: 13ch;
  margin: 0;
  color: #fff;
  font-size: clamp(2.6rem, 5.6vw, 4.6rem);
  font-weight: 750;
  letter-spacing: -0.03em;
  line-height: 1.02;
}

.hero__lede {
  max-width: 36rem;
  margin: 1.4rem 0 0;
  color: #c3ccd9;
  font-size: clamp(1rem, 1.5vw, 1.15rem);
  line-height: 1.65;
}

.hero__lede code {
  color: #fff;
  font-size: 0.92em;
}

.hero__actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-top: 2rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  border-radius: 6px;
  padding: 0.7rem 1.1rem;
  font-size: 0.95rem;
  font-weight: 600;
  text-decoration: none;
  transition: background-color 120ms ease, border-color 120ms ease;
}

.btn--primary {
  background: #e5532d;
  color: #fff;
}

.btn--primary:hover {
  background: #cf4523;
}

.btn--ghost {
  border: 1px solid rgba(226, 232, 240, 0.3);
  color: #f1f5f9;
}

.btn--ghost:hover {
  border-color: rgba(226, 232, 240, 0.6);
}

.install {
  display: flex;
  width: fit-content;
  max-width: 100%;
  align-items: center;
  gap: 0.6rem;
  margin-top: 1.5rem;
  border: 1px solid rgba(148, 163, 184, 0.22);
  border-radius: 6px;
  background: rgba(2, 6, 23, 0.6);
  padding: 0.45rem 0.45rem 0.45rem 0.85rem;
  color: #e2e8f0;
  font-size: 0.875rem;
}

.install__prompt {
  color: #64748b;
  font-family: var(--vp-font-family-mono);
}

.install code {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.install__copy {
  border-radius: 4px;
  background: rgba(148, 163, 184, 0.14);
  padding: 0.25rem 0.6rem;
  color: #cbd5e1;
  font-size: 0.78rem;
  font-weight: 600;
}

.install__copy:hover {
  background: rgba(148, 163, 184, 0.26);
}

.hero__credit {
  position: absolute;
  right: 1.5rem;
  bottom: 1.1rem;
  z-index: 2;
  max-width: 24rem;
  color: rgba(203, 213, 225, 0.55);
  font-size: 0.78rem;
  line-height: 1.45;
  text-align: right;
  text-decoration: none;
}

.hero__credit:hover {
  color: #e2e8f0;
}

/* Bands */

.band {
  padding: clamp(3rem, 7vw, 5.5rem) 0;
  background: var(--bg);
}

.band--alt {
  border-top: 1px solid var(--line);
  border-bottom: 1px solid var(--line);
  background: var(--bg-alt);
}

/* Intro + code */

.intro {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1.05fr);
  gap: clamp(2rem, 5vw, 4.5rem);
  align-items: start;
}

.intro__copy > p {
  margin: 1rem 0 0;
  color: var(--muted);
  font-size: 1.02rem;
  line-height: 1.7;
}

.intro__copy > p code {
  color: var(--fg);
  font-size: 0.9em;
}

.contexts {
  display: grid;
  gap: 0;
  margin: 1.75rem 0 0;
  border-top: 1px solid var(--line);
}

.contexts > div {
  display: grid;
  grid-template-columns: 9.5rem minmax(0, 1fr);
  gap: 1rem;
  border-bottom: 1px solid var(--line);
  padding: 0.8rem 0;
}

.contexts dt code {
  color: var(--accent);
  font-size: 0.86rem;
  font-weight: 600;
}

.contexts dd {
  margin: 0;
  color: var(--muted);
  font-size: 0.93rem;
  line-height: 1.55;
}

.code-card {
  overflow: hidden;
  border: 1px solid #1e293b;
  border-radius: 8px;
  background: #0d1117;
}

.code-card__tabs {
  display: flex;
  border-bottom: 1px solid #1e293b;
  background: #0a0e14;
}

.code-card__tabs button {
  border-right: 1px solid #1e293b;
  padding: 0.6rem 1rem;
  color: #7d8a9c;
  font-family: var(--vp-font-family-mono);
  font-size: 0.8rem;
}

.code-card__tabs button.active {
  background: #0d1117;
  color: #e6edf3;
  box-shadow: inset 0 -2px 0 #e5532d;
}

.code-card__body {
  overflow-x: auto;
  padding: 1.1rem 1.25rem 1.25rem;
  font-size: 0.85rem;
  line-height: 1.7;
}

.code-card__body :deep(pre) {
  margin: 0;
  background: transparent !important;
}

.code-card__body pre code {
  color: #e6edf3;
}

/* Platforms */

.platforms {
  display: grid;
  grid-template-columns: repeat(6, minmax(0, 1fr));
  margin: clamp(2.5rem, 5vw, 4rem) 0 0;
  border: 1px solid var(--line);
  border-radius: 8px;
  padding: 0;
  list-style: none;
}

.platforms li {
  display: grid;
  gap: 0.15rem;
  margin: 0;
  border-left: 1px solid var(--line);
  padding: 1rem 1.1rem;
}

.platforms li:first-child {
  border-left: 0;
}

.platforms strong {
  color: var(--fg);
  font-size: 0.98rem;
  font-weight: 650;
}

.platforms span {
  color: var(--muted);
  font-size: 0.84rem;
}

.platforms__backend {
  font-family: var(--vp-font-family-mono);
  font-size: 0.78rem !important;
}

.platforms__more {
  margin: 0.85rem 0 0;
  color: var(--muted);
  font-size: 0.88rem;
}

.platforms__more a,
.samples-more a {
  color: var(--accent);
  font-weight: 600;
  text-decoration: none;
}

.platforms__more a:hover,
.samples-more a:hover {
  text-decoration: underline;
}

/* Samples */

.section-head {
  max-width: 44rem;
  margin-bottom: 2.75rem;
}

.section-head p {
  margin: 0.85rem 0 0;
  color: var(--muted);
  font-size: 1.02rem;
  line-height: 1.7;
}

.tier {
  display: grid;
  grid-template-columns: 13rem minmax(0, 1fr);
  gap: 2rem;
  border-top: 1px solid var(--line);
  padding: 1.75rem 0;
}

.tier__label p {
  margin: 0.35rem 0 0;
  color: var(--muted);
  font-size: 0.9rem;
  line-height: 1.55;
}

.tier__label a {
  display: inline-block;
  margin-top: 0.6rem;
  color: var(--accent);
  font-size: 0.9rem;
  font-weight: 600;
  text-decoration: none;
}

.tier__label a:hover {
  text-decoration: underline;
}

.tier__grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.25rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.tier__grid--pair {
  grid-template-columns: repeat(2, minmax(0, 1fr));
}

.tier__grid li {
  margin: 0;
}

.sample {
  display: flex;
  height: 100%;
  flex-direction: column;
  color: inherit;
  text-decoration: none;
}

.sample img {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 720 / 401;
  border: 1px solid var(--line);
  border-radius: 6px;
  background: #050914;
  object-fit: cover;
  transition: border-color 120ms ease;
}

.sample:hover img {
  border-color: var(--accent);
}

.sample__meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 0.75rem;
  font-family: var(--vp-font-family-mono);
  font-size: 0.75rem;
}

.sample__n {
  color: var(--muted);
}

.sample__api {
  color: var(--muted);
}

.sample strong {
  margin-top: 0.3rem;
  color: var(--fg);
  font-size: 0.98rem;
  font-weight: 650;
}

.sample:hover strong {
  color: var(--accent);
}

.sample__teaches {
  margin-top: 0.2rem;
  color: var(--muted);
  font-size: 0.88rem;
  line-height: 1.5;
}

.samples-more {
  margin: 0;
  border-top: 1px solid var(--line);
  padding-top: 1.5rem;
  color: var(--muted);
  font-size: 0.93rem;
}

/* Docs */

.docs-title {
  margin-bottom: 2rem;
}

.docs {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 2rem;
}

.docs h3 {
  margin-bottom: 0.75rem;
  color: var(--muted);
  font-size: 0.85rem;
  font-weight: 600;
}

.docs ul {
  display: grid;
  gap: 0.5rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.docs li {
  margin: 0;
}

.docs a {
  color: var(--fg);
  font-size: 0.95rem;
  text-decoration: none;
}

.docs a:hover {
  color: var(--accent);
}

/* Responsive */

@media (max-width: 1024px) {
  .platforms {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .platforms li:nth-child(4) {
    border-left: 0;
  }

  .platforms li:nth-child(n + 4) {
    border-top: 1px solid var(--line);
  }

  .tier {
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .docs {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 820px) {
  .hero {
    min-height: calc(100svh - var(--vp-nav-height));
  }

  .hero__shade {
    background: linear-gradient(0deg, rgba(2, 6, 23, 0.95) 0%, rgba(2, 6, 23, 0.8) 50%, rgba(2, 6, 23, 0.3) 100%);
  }

  .hero__inner {
    justify-content: flex-end;
    padding: 3rem 1.1rem 4.5rem;
  }

  .hero__credit {
    right: 1.1rem;
    left: 1.1rem;
    max-width: none;
    text-align: left;
  }

  .intro {
    grid-template-columns: 1fr;
  }

  .contexts > div {
    grid-template-columns: 1fr;
    gap: 0.25rem;
  }

  .tier__grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 560px) {
  .wrap {
    padding: 0 1.1rem;
  }

  .platforms {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .platforms li:nth-child(n) {
    border-left: 1px solid var(--line);
    border-top: 1px solid var(--line);
  }

  .platforms li:nth-child(odd) {
    border-left: 0;
  }

  .platforms li:nth-child(-n + 2) {
    border-top: 0;
  }

  .tier__grid,
  .docs {
    grid-template-columns: 1fr;
  }
}
</style>
