<div align="center">

# HUMN

### A cinematic interface for an imagined next chapter in human intelligence

A scroll-led product story combining art direction, custom rendering, responsive motion and performance-conscious frontend engineering.

[Experience HUMN](https://humn.digitalprodigy.dev) · [Explore the source](artifacts/humn/src) · [Performance & verification](artifacts/humn/PERFORMANCE.md)

</div>

![HUMN desktop hero](screenshots/humn-hero-final.jpg)

---

## The experience

HUMN presents a concept for a non-invasive neural interface through an immersive editorial website. Its opening sequence gives way to a six-chapter visual narrative, then to product storytelling, specifications and a request-access call to action.

The focus of this repository is the **website and its presentation**. Product specifications and device capabilities appearing in the experience are narrative copy; the code here is not evidence that such a device, its performance, or its shipping schedule exists.

| Creative direction | Engineering execution |
| :--- | :--- |
| A restrained ink, light and warm-metal palette; editorial typography and carefully timed reveals. | A React and TypeScript application built with Vite, GSAP ScrollTrigger, Lenis and Three.js. |
| A scroll-controlled opening moves into a continuous, chapter-based visual world. | Canvas image sequencing, a deferred shader-driven WebGL scene, and a 2D fallback. |
| Designed across desktop and mobile, with an alternate mobile opening. | Reduced-motion handling, native touch scrolling, keyboard navigation and visible focus treatments. |

## Selected views

| The narrative | Details and atmosphere |
| :--- | :--- |
| ![HUMN narrative view](screenshots/humn-content.jpg) | ![HUMN visual detail](screenshots/humn-trust.jpg) |
| ![HUMN surface detail](screenshots/humn-surface.jpg) | ![HUMN tone](screenshots/humn-tone.jpg) |

<details>
<summary>Mobile views</summary>

| Opening | Further into the experience |
| :---: | :---: |
| ![HUMN mobile hero](screenshots/humn-mobile-hero.jpg) | ![HUMN mobile narrative](screenshots/humn-mobile-mid.jpg) |

</details>

## How it works

```mermaid
flowchart TD
    A["Scroll and input"] --> B["GSAP ScrollTrigger"]
    B --> C["Opening canvas sequence"]
    B --> D["Six-chapter film"]
    C --> E["Bounded frame loader"]
    D --> F["Deferred Three.js world"]
    F --> G["Canvas fallback"]
    D --> H["Progress bus and interface"]
    H --> I["Editorial sections"]
```

The [application entry](artifacts/humn/src/App.tsx) composes the header, opening film, main film, subsequent editorial sections and footer. A skip link lets keyboard users bypass the cinematic introduction.

### Opening sequence

[AwakeningFilm](artifacts/humn/src/film/AwakeningFilm.tsx) maps scroll progress onto a 479-frame image sequence drawn to canvas. Adjacent frames can be blended on desktop; the mobile experience starts later in the sequence with its own framing and pacing. A poster remains visible until a frame is ready.

The [frame loader](artifacts/humn/src/film/frameSequence.ts) loads around the playhead instead of eagerly decoding the entire sequence. Its bounded cache, limited concurrency, request cancellation and bitmap disposal are particularly relevant to a media-heavy page. A lower-resolution preview path helps with fast seeks.

### The chapter world

[Film](artifacts/humn/src/film/Film.tsx) keeps the scroll geometry and chapter markup mounted while loading the renderer near the transition. The [Three.js world](artifacts/humn/src/film/gl/world.ts) uses shader-driven visuals and particles; a [canvas painter](artifacts/humn/src/film/render.ts) is available if WebGL cannot be used. The small [progress bus](artifacts/humn/src/film/progressBus.ts) shares film progress with interface elements without a React render on every animation tick.

Lenis is used for desktop smooth scrolling, while touch and reduced-motion paths retain different behaviour. Off-screen and hidden-page activity is curtailed. The experience also includes locally served fonts and responsive presentation.

### Content and interaction

The [post-film sections](artifacts/humn/src/sections/AfterFilm.tsx) use intersection observers and scroll triggers for reveals, counters and decorative motion. Reduced-motion visitors receive final counter values without animated counting. The access CTA is a `mailto:` link, not an implemented reservation backend.

## Performance and verification

The repository includes detailed [performance notes](artifacts/humn/PERFORMANCE.md), including test setup, baseline comparisons and limitations. The recorded local production-build comparison reports:

| Measurement | Original | Optimized |
| :--- | ---: | ---: |
| Initial JavaScript, minified | 895.85 KB | 357.04 KB |
| Initial JavaScript, gzip | 262.47 KB | 124.39 KB |
| Opening frame policy | Eagerly load the 479-frame sequence | Poster and one frame on arrival |

The Three.js chunk remains deferred rather than eliminated. These numbers come from the repository's recorded local comparison; they are not a guarantee of transfer size, device frame rate or real-world Lighthouse performance.

The [decoder tests](artifacts/humn/tests/frameSequence.test.ts) exercise frame-window bounds, idle behaviour, rapid seeks, suspension, failed requests and disposal. The performance notes also record Chromium, Firefox and Linux WebKit checks, while explicitly identifying physical iOS Safari and Android testing as follow-up work.

## Repository map

| Path | Purpose |
| :--- | :--- |
| [`artifacts/humn/src/film`](artifacts/humn/src/film) | Opening sequence, chapter film, renderers and scroll coordination |
| [`artifacts/humn/src/sections`](artifacts/humn/src/sections) | Post-film content and footer |
| [`artifacts/humn/src/chrome`](artifacts/humn/src/chrome) | Header and cursor |
| [`artifacts/humn/public`](artifacts/humn/public) | Website media and fonts |
| [`artifacts/humn/tests`](artifacts/humn/tests) | Frame-sequence tests |
| [`artifacts/api-server`](artifacts/api-server) | Shared API service in the workspace |
| [`lib`](lib) · [`scripts`](scripts) | Shared workspace libraries and scripts |

## Run locally

The workspace uses pnpm; the performance notes specify Node 24. The Vite configuration requires `PORT` and `BASE_PATH`, including for builds.

```sh
pnpm install
PORT=5174 BASE_PATH=/ pnpm --filter @workspace/humn run dev
```

```sh
# Tests for the image sequence
pnpm --filter @workspace/humn test

# Website typecheck and production build
pnpm --filter @workspace/humn run typecheck
PORT=5174 BASE_PATH=/ pnpm --filter @workspace/humn run build

# Preview the production build
PORT=5174 BASE_PATH=/ pnpm --filter @workspace/humn run serve
```

For the complete workspace, `pnpm run typecheck` and `pnpm run build` are defined at the repository root. See [performance notes](artifacts/humn/PERFORMANCE.md) for the recorded browser scenarios and recommended device checks.

---

<div align="center">
Built as an exploration of cinematic storytelling, interaction design and frontend engineering.
</div>
