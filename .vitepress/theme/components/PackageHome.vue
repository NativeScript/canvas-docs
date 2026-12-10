<script setup lang="ts">
import { onMounted, ref } from 'vue';
import { createHighlighter } from 'shiki';

export interface PackageLink {
  href: string;
  label: string;
  text: string;
}

const props = defineProps<{
  name: string;
  install: string;
  primary: { href: string; label: string };
  secondary?: { href: string; label: string };
  platforms: { label: string; href: string };
  factsTitle: string;
  facts: { term: string; text: string }[];
  code: string;
  codeFile: string;
  groups: { title: string; links: PackageLink[] }[];
}>();

const highlighted = ref('');
onMounted(async () => {
  const highlighter = await createHighlighter({ themes: ['github-dark'], langs: ['typescript'] });
  highlighted.value = highlighter.codeToHtml(props.code, { lang: 'typescript', theme: 'github-dark' });
});

const copied = ref(false);
async function copyInstall() {
  try {
    await navigator.clipboard.writeText(props.install);
    copied.value = true;
    window.setTimeout(() => (copied.value = false), 1600);
  } catch {
    // Clipboard blocked: the command is still selectable on the page.
  }
}
</script>

<template>
  <div class="pkg vp-raw">
    <header class="pkg__head">
      <!-- Break only after the scope, never inside a word. -->
      <h1 class="pkg__name">
        <template v-if="name.includes('/')">{{ name.slice(0, name.indexOf('/') + 1) }}<wbr />{{ name.slice(name.indexOf('/') + 1) }}</template>
        <template v-else>{{ name }}</template>
      </h1>
      <p class="pkg__lede"><slot name="lede" /></p>

      <div class="pkg__actions">
        <a class="pkg__btn pkg__btn--primary" :href="primary.href">{{ primary.label }}</a>
        <a v-if="secondary" class="pkg__btn" :href="secondary.href">{{ secondary.label }}</a>
      </div>

      <div class="pkg__install">
        <span class="pkg__prompt" aria-hidden="true">$</span>
        <code>{{ install }}</code>
        <button type="button" class="pkg__copy" @click="copyInstall">{{ copied ? 'Copied' : 'Copy' }}</button>
      </div>

      <p class="pkg__platforms">
        <a :href="platforms.href">{{ platforms.label }}</a>
      </p>
    </header>

    <section class="pkg__intro" :aria-label="factsTitle">
      <div>
        <h2 class="pkg__h2">{{ factsTitle }}</h2>
        <dl class="pkg__facts">
          <div v-for="f in facts" :key="f.term">
            <dt><code>{{ f.term }}</code></dt>
            <dd>{{ f.text }}</dd>
          </div>
        </dl>
      </div>

      <figure class="pkg__code">
        <figcaption>{{ codeFile }}</figcaption>
        <div v-if="highlighted" v-html="highlighted"></div>
        <pre v-else><code>{{ code }}</code></pre>
      </figure>
    </section>

    <nav class="pkg__docs" aria-label="Documentation">
      <section v-for="g in groups" :key="g.title">
        <h2 class="pkg__h2">{{ g.title }}</h2>
        <ul>
          <li v-for="l in g.links" :key="l.href">
            <a :href="l.href">{{ l.label }}</a>
            <span>{{ l.text }}</span>
          </li>
        </ul>
      </section>
    </nav>
  </div>
</template>

<style scoped>
.pkg {
  --pkg-line: var(--vp-c-divider);
  --pkg-muted: var(--vp-c-text-2);
  --pkg-accent: var(--vp-c-brand-1);
  max-width: 1100px;
  margin: 0 auto;
  padding: 0.5rem 0 3rem;
  color: var(--vp-c-text-1);
}

/* Head */

.pkg__name {
  margin: 0;
  font-size: clamp(2rem, 4.2vw, 3rem);
  line-height: 1.05;
  font-weight: 800;
  letter-spacing: -0.03em;
  text-wrap: balance;
}

.pkg__lede {
  max-width: 44rem;
  margin: 1rem 0 0;
  color: var(--pkg-muted);
  font-size: 1.06rem;
  line-height: 1.65;
}

/* VitePress styles inline code inside .vp-doc as pills; here code is plain text in mono. */
.pkg__lede :deep(code),
.pkg__install code,
.pkg__facts dt code {
  border: 0;
  border-radius: 0;
  background: none;
  padding: 0;
}

.pkg__lede :deep(code) {
  font-family: var(--vp-font-family-mono);
  font-size: 0.9em;
  color: var(--vp-c-text-1);
}

.pkg__actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-top: 1.75rem;
}

.pkg__btn {
  display: inline-flex;
  align-items: center;
  min-height: 2.75rem;
  border: 1px solid var(--pkg-line);
  border-radius: 6px;
  padding: 0 1.1rem;
  color: var(--vp-c-text-1);
  font-size: 0.95rem;
  font-weight: 600;
  text-decoration: none;
  transition: background-color 120ms ease, border-color 120ms ease;
}

.pkg__btn:hover {
  border-color: var(--vp-c-text-3);
}

.pkg__btn--primary {
  border-color: transparent;
  background: #e5532d;
  color: #fff;
}

.pkg__btn--primary:hover {
  border-color: transparent;
  background: #cf4523;
}

.pkg__install {
  display: flex;
  width: fit-content;
  max-width: 100%;
  align-items: center;
  gap: 0.6rem;
  margin-top: 1.25rem;
  border: 1px solid var(--pkg-line);
  border-radius: 6px;
  background: var(--vp-c-bg-soft);
  padding: 0.4rem 0.4rem 0.4rem 0.85rem;
  font-size: 0.875rem;
}

/* Wrap rather than truncate: the whole command stays readable on a phone. */
.pkg__install code {
  min-width: 0;
  color: var(--vp-c-text-1);
  font-family: var(--vp-font-family-mono);
  overflow-wrap: anywhere;
}

.pkg__prompt {
  color: var(--vp-c-text-3);
  font-family: var(--vp-font-family-mono);
}

.pkg__copy {
  min-height: 1.75rem;
  border-radius: 4px;
  background: var(--vp-c-default-soft);
  padding: 0 0.65rem;
  color: var(--vp-c-text-1);
  font-size: 0.78rem;
  font-weight: 600;
}

.pkg__copy:hover {
  background: var(--vp-c-default-2);
}

.pkg__platforms {
  margin: 1rem 0 0;
  font-size: 0.875rem;
}

.pkg__platforms a {
  color: var(--pkg-muted);
  text-decoration: underline;
  text-decoration-color: var(--pkg-line);
  text-underline-offset: 3px;
}

.pkg__platforms a:hover {
  color: var(--vp-c-text-1);
}

/* Facts + code: the same pairing as the site home page */

.pkg__intro {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: clamp(2rem, 4vw, 3.5rem);
  align-items: start;
  margin-top: 3.5rem;
  border-top: 1px solid var(--pkg-line);
  padding-top: 2.5rem;
}

.pkg__h2 {
  margin: 0;
  border-top: 0;
  padding-top: 0;
  line-height: 1.3;
  font-size: 1.15rem;
  font-weight: 700;
  letter-spacing: -0.01em;
}

.pkg__facts {
  margin: 1rem 0 0;
  border-top: 1px solid var(--pkg-line);
}

.pkg__facts > div {
  display: grid;
  grid-template-columns: 11.5rem minmax(0, 1fr);
  gap: 1rem;
  border-bottom: 1px solid var(--pkg-line);
  padding: 0.75rem 0;
}

.pkg__facts dt code {
  color: var(--pkg-accent);
  font-family: var(--vp-font-family-mono);
  font-size: 0.84rem;
  font-weight: 600;
  overflow-wrap: anywhere;
}

.pkg__facts dd {
  margin: 0;
  color: var(--pkg-muted);
  font-size: 0.93rem;
  line-height: 1.55;
}

.pkg__code {
  margin: 0;
  overflow: hidden;
  border: 1px solid #1e293b;
  border-radius: 8px;
  background: #0d1117;
}

.pkg__code figcaption {
  border-bottom: 1px solid #1e293b;
  padding: 0.55rem 1rem;
  color: #94a3b8;
  font-family: var(--vp-font-family-mono);
  font-size: 0.78rem;
}

.pkg__code :deep(pre) {
  margin: 0;
  overflow-x: auto;
  padding: 1rem 1.1rem;
  background: transparent !important;
  color: #e6edf3;
  font-family: var(--vp-font-family-mono);
  font-size: 0.84rem;
  line-height: 1.65;
}

/* Docs index */

.pkg__docs {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 2.5rem clamp(1.5rem, 3vw, 2.5rem);
  margin-top: 3.5rem;
  border-top: 1px solid var(--pkg-line);
  padding-top: 2.5rem;
}

.pkg__docs ul {
  margin: 1rem 0 0;
  padding: 0;
  list-style: none;
  border-top: 1px solid var(--pkg-line);
}

.pkg__docs li {
  display: grid;
  gap: 0.2rem;
  border-bottom: 1px solid var(--pkg-line);
  padding: 0.7rem 0;
}

.pkg__docs a {
  width: fit-content;
  color: var(--vp-c-text-1);
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}

.pkg__docs a:hover {
  color: var(--pkg-accent);
}

.pkg__docs li span {
  color: var(--pkg-muted);
  font-size: 0.875rem;
  line-height: 1.5;
}

/* Side by side only when the code column can hold a 70-character line. */
@media (min-width: 1440px) {
  .pkg__intro {
    grid-template-columns: minmax(0, 1fr) minmax(0, 1.15fr);
  }
}

@media (max-width: 960px) {
  .pkg__docs {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .pkg__docs {
    grid-template-columns: minmax(0, 1fr);
  }

  .pkg__facts > div {
    grid-template-columns: minmax(0, 1fr);
    gap: 0.25rem;
  }
}
</style>
