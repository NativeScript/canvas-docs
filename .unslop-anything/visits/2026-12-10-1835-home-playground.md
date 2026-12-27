Dr. Unslopovich's diagnosis
Verdict: The home page knows what it is selling; the playground locks keyboard users inside its editor and turns into a 70px sliver on a phone.
Stack: VitePress 1.x (Vue 3, Tailwind 3), docs website. Judged as a site (home) and as an app (playground).
Reviewed: / and /canvas-playground/, from the running dev server (Playwright + system Chrome) at 375 and 1280, light and dark for home. Top tasks: find install/get-started from home; open a sample, edit, run, export from the playground.
Score: 15/24 Admitted  Task path 2 · Truth 4 · Native fit 2 · States ~3 · Access 1 · Specificity 3
Performance: Not profiled. Static lead: CanvasPlayground.vue is ~5,100 lines in one SFC loaded on the playground route.

Critical
- .vitepress/theme/components/CanvasPlayground.vue:89 Code editor textarea captures Tab (`@keydown.tab.prevent`) with no escape hatch. Verified: focus stays in the textarea after 3x Tab and after Esc then Tab. Keyboard users cannot leave the editor. -> Let Esc release the trap (next Tab moves focus on), as CodeMirror/Monaco do, and say so in a visually-hidden hint tied to the textarea via aria-describedby.
- .vitepress/theme/components/CanvasPlayground.vue:4856 Editor textarea has `outline: none`, and neither it nor `.code-area` gets a focus style (computed outline/box-shadow: none). -> `.code-area:focus-within { box-shadow: inset 0 0 0 2px var(--vp-c-brand-1) }`.
- .vitepress/theme/components/CanvasPlayground.vue (mobile layout) At 375 wide, the 280px sample sidebar stays beside the stage, leaving the preview and editor ~70px wide. The only @media block (line 5069) styles the export modal. Pre-existing on main. -> Below 760px, stack the layout: the sample list becomes a `<select>` (or a collapsible `<details>`) above the stage; stage and editor take the full width.

Noticeable
- .vitepress/theme/components/CanvasPlayground.vue:96 Export modal is a `div` with no role, focus is not moved into it, and Escape does not close it (verified). The backdrop click (`@click.self`) is fine. -> Use `<dialog>` with `showModal()`: it gives role, focus, Esc, and inert background for free.
- Hover-only button styles with no :focus-visible counterpart (8 places): CanvasHome.vue:573 `.btn--primary`, FrameworkTabs.vue:111, Canvas2DRecipeDemo.vue:490, CanvasWebGLRecipeDemo.vue:517, CanvasWebGPURecipeDemo.vue:426, GamepadLiveDemo.vue:136, AudioWebApiLiveDemo.vue:1190, style.css:84. -> One shared rule in style.css: `:where(button, a, select, [tabindex]):focus-visible { outline: 2px solid var(--vp-c-brand-1); outline-offset: 2px }`.
- style.css:605 `chartDraw` and other keyframes run without a `prefers-reduced-motion` fallback. -> Wrap in `@media (prefers-reduced-motion: no-preference)`.

Minor
- CanvasPlayground.vue sidebar: a cyan dot beside the "2D" group and beside the file name carries no status. -> Drop the dots.
- /canvas-playground/ at 1280: stage and editor stop at ~1000px, leaving an empty band on the right. -> Let the main column fill, capped by the editor's line length.
- style.css:1107, 1157 fuchsia-to-rose and cyan-to-fuchsia gradients in theme accents, off the NativeScript orange brand. -> Use the brand orange, or drop them.
- 4 `transition-all`, 5 hover-scale hits across theme files. -> Name the transitioned properties.

Ask first
- .vitepress/theme/PluginsHome.vue (27 of the 77 detector hits: emoji icons, sparkle, gradient headline, pulsing "TypeScript First" trust dots, glowing gradient "Learn More") is registered in theme/index.ts:31 but used by no page; /plugins/ renders the plain Packages list. -> Delete the component and its registration. Nothing user-visible changes.

Worth keeping
- Home: the headline says what it is, the body names the real contexts and platforms, the main actions sit above the fold at 1280x800 and 375x812, and the install command has a working Copy.
- Home: "Samples, simplest first" uses real playground output as thumbnails, grouped by what each adds. That is specific to this product.
- The platform strip names real minimums and backends, not invented numbers.
- No horizontal overflow at 375 on either page (scrollWidth == clientWidth).

Waived
- slop-gradient / welcome-back hits in CanvasPlayground.vue:174, 180, 3322 and Canvas2DRecipeDemo.vue:198: these are Canvas 2D API calls inside demo code, not page styling.

Not checked
- Performance (not profiled).
- 200% zoom, screen reader pass, 768 and 1920 widths.
- Dark mode on the playground; contrast measured by eye only, not with a tool.
- The Three.js hero background did not render in headless Chrome, so the hero was judged without it.
- Other pages (canvas, svg, audio docs homes) are out of scope for this visit.

---

Treatment (same day, floor fixes only; look unchanged by agreement)
Score: 15 -> 20/24 Outpatient  Task path 2 -> 4 · Truth 4 · Native fit 2 -> 4 · States ~3 · Access 1 -> 3 · Specificity 3
Scope widened on request to every page (42) via an automated sweep at 375 and 1280 plus a visual pass of each page type.

Changed
- CanvasPlayground.vue: Escape releases the editor's Tab capture (hint wired via aria-describedby, aria-label "Sample code"); .code-area:focus-within ring; export modal is a <dialog> opened with showModal() (Esc, backdrop click, focus in and back verified); below 760px the playground stacks and a "Sample" <select> with optgroups replaces the list (URL updates verified); Filter select keeps the shared focus ring.
- style.css: one :focus-visible ring for a, button, select, summary, input, [tabindex]; prefers-reduced-motion fallback; Canvas and Audio landing heroes stack below 768px (were forced to two columns at every width).
- content: <wbr> after "@nativescript/" in 4 package-page titles (were breaking mid-word at 1280 and 375).
- AudioDocsHome.vue: links the new AudioWorklet guide.
- PluginsHome.vue and its registration deleted (unused).

Verified
- npm run build passes. All 42 pages: no overflow at 375/1280, no unnamed controls, no images without alt, no JS errors, sampled controls show focus.
- record.js --check: 1 handler reported missing; it is the same onTab handler without the .prevent modifier (preventDefault moved inside so Escape can release Tab). Nothing else lost.
- Detector on the whole theme: 77 -> 47 hits. The remaining focus-removed hit is the textarea outline, replaced by the .code-area ring. The rest are decorative (glow shadows, tracked caps, gradients) and sit under Ask first.

Ask first (open)
- /canvas/ and /audio-context/ landing heroes: tracked-caps eyebrow, pill chips ("Web API muscle memory", "GPU-ready workflows"), mock device art, gradient-tinted card with glow shadow. Proposal: drop the eyebrow and chips, keep one line on what the package does, lead with the install command and the first guide links, as the home page already does.
- Gradient underline bar under every page title and the orange-to-blue tint on lead paragraphs: off-brand blue; proposal is plain brand orange or none.

Not checked
- Performance (not profiled). 200% zoom, screen reader pass, 768 and 1920 widths, dark mode beyond the home page.
- Fresh-context reviewer look (step 11) not run: the treatment did not change the visual identity, so there was nothing new for it to judge.

---

Follow-on treatment: /canvas/ and /audio-context/ landing pages (approved)
- Replaced both heroes (tracked-caps kicker, four pill chips, decorative orbit/card/node art, glowing gradient card) and the 14-card link grids with one shared PackageHome.vue: package name, one accurate sentence, Quick start + secondary action, install command with Copy, a plain platform sentence, the home page's mono definition list, a real quick-start snippet, and the docs as three plain link lists (Start, Guides, Reference).
- Corrected stale copy: the old chips listed "iOS, tvOS, visionOS, Android + Windows" (no Linux, Xbox, Catalyst). Rewrote filler link blurbs ("Explore newer GPU workflows and rendering experiments") from each page's actual sections.
- Removed ~700 lines of dead landing CSS from style.css and the unused CanvasHeroMiniDemo component.
- Dropped the two cross-package cards (/canvas-svg/, /audio-context/) from the Canvas landing; both stay in the top nav and the Ecosystem page.
- Verified at 375 and 1280, light and dark: one h1 each, no overflow, title breaks after the scope only, install command wraps instead of truncating. Sweep of all 42 pages clean; build passes. Detector on the theme: 35 hits (77 at the first visit). PackageHome's hover-no-focus hit is covered by the shared :focus-visible rule in style.css.
