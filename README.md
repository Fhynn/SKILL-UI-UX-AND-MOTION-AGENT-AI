---
name: awwwards-motion
description: Create premium, award-worthy frontend interfaces with advanced animation, motion design, and parallax effects. Use this skill when the user asks to build websites, landing pages, or UI components with high-end animations, scroll-driven effects, parallax, smooth scrolling, or motion design that matches the quality of Awwwards-winning sites. Covers GSAP, Framer Motion, CSS Animation, Three.js/WebGL, Lenis, and Locomotive Scroll across HTML/CSS/JS, React, Next.js, and Vue/Nuxt.
---

This skill produces **Awwwards-level** frontend work: fluid motion, intentional choreography, and premium feel. Every animation should feel purposeful — not decorative noise, but a living extension of the UI's story.

## Core Motion Philosophy

Before writing a single line of animation code, answer:
- **Why does this move?** Motion must serve meaning — reveal, guide, delight, or orient.
- **What is the emotional tempo?** Fast & snappy (energy), slow & eased (luxury), springy (playful), linear (mechanical/digital).
- **What is the hierarchy of motion?** Establish which elements lead, follow, or echo each other.
- **Does it respect `prefers-reduced-motion`?** Always provide a reduced fallback.

**CRITICAL**: Avoid animation for animation's sake. One perfectly timed entrance or scroll sequence beats ten scattered micro-interactions.

---

## Library Selection Guide

| Use Case | Library | Stack |
|---|---|---|
| Scroll-driven animations, timelines, SVG | **GSAP + ScrollTrigger** | All |
| Component transitions, layout animation | **Framer Motion** | React / Next.js |
| Pure visual/hover/entrance | **CSS Animation** | All |
| 3D scenes, WebGL, particle systems | **Three.js** | All |
| Ultra-smooth scroll inertia | **Lenis** | All |
| Smooth scroll + parallax sections | **Locomotive Scroll** | All |

---

## GSAP (GreenSock)

**Trigger**: timelines, staggered reveals, scroll-driven sequences, SVG morphing, complex choreography.

**Principles**:
- Always use `gsap.context()` in React/Next.js for proper cleanup.
- Pair with **ScrollTrigger** for scroll-driven work; set `scrub: true` for parallax, `scrub: false` for snappy triggers.
- Use `stagger` for list/grid reveals — stagger between `0.05s–0.15s` feels premium.
- Prefer `ease: "power3.out"` for entrances, `"power2.inOut"` for transitions.

```js
// Staggered entrance with ScrollTrigger
gsap.from(".card", {
  y: 60, opacity: 0, duration: 0.9,
  ease: "power3.out", stagger: 0.1,
  scrollTrigger: { trigger: ".cards-section", start: "top 80%" }
});
```

---

## Framer Motion (React / Next.js)

**Trigger**: page transitions, layout animations, gesture-driven UI, presence animations.

**Principles**:
- Use `AnimatePresence` for mount/unmount transitions — essential for page routing.
- Use `layout` prop for smooth reflow animations (sorting, filtering).
- Use `useScroll` + `useTransform` for parallax without a library overhead.
- `whileHover` and `whileTap` for tactile micro-interactions.

```jsx
// Parallax with useScroll + useTransform
const { scrollY } = useScroll();
const y = useTransform(scrollY, [0, 500], [0, -150]);
<motion.div style={{ y }} className="hero-bg" />
```

---

## CSS Animation

**Trigger**: simple entrances, hover states, looping effects, performance-critical animations.

**Principles**:
- Animate only `transform` and `opacity` — never `top/left/width/height` (causes reflow).
- Use `animation-fill-mode: both` to prevent flash before/after.
- Use `@keyframes` with `cubic-bezier` for custom easing.
- CSS `@property` for animating custom properties (gradients, colors).

```css
/* Smooth reveal */
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(40px); }
  to   { opacity: 1; transform: translateY(0); }
}
.reveal { animation: fadeUp 0.8s cubic-bezier(0.16, 1, 0.3, 1) both; }
```

---

## Three.js / WebGL

**Trigger**: 3D hero sections, particle systems, distortion effects, immersive backgrounds.

**Principles**:
- Always dispose geometry, material, and renderer on unmount.
- Use `requestAnimationFrame` loop; pause when tab is not visible (`visibilitychange`).
- Limit draw calls — merge geometries, use instanced meshes for particles.
- Pair with **GSAP** for timeline-controlled 3D transitions.
- Use `postprocessing` or `drei` (React Three Fiber) for bloom, DOF, and chromatic aberration.

```js
// Basic scene setup pattern
const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // Cap at 2x
```

---

## Lenis (Smooth Scroll)

**Trigger**: any project needing buttery scroll inertia without heavy overhead.

**Principles**:
- Initialize once at root level; pass `lenis.raf` into `requestAnimationFrame`.
- Connect to **GSAP ScrollTrigger** via `ScrollTrigger.scrollerProxy` or the Lenis GSAP integration.
- Use `lerp: 0.1` for luxurious feel; `lerp: 0.08` for heavier/cinematic.

```js
const lenis = new Lenis({ lerp: 0.1, smoothWheel: true });
function raf(time) { lenis.raf(time); requestAnimationFrame(raf); }
requestAnimationFrame(raf);
```

---

## Locomotive Scroll

**Trigger**: parallax-heavy layouts, section-based storytelling, data-scroll attribute-driven animation.

**Principles**:
- Use `data-scroll`, `data-scroll-speed`, `data-scroll-direction` for declarative parallax.
- Recalculate `scroll.update()` after dynamic content loads or DOM changes.
- Wrap in `useEffect` cleanup in React; destroy instance on unmount.

```html
<!-- Parallax image behind text -->
<div data-scroll data-scroll-speed="-3" class="parallax-bg"></div>
<div data-scroll data-scroll-speed="1" class="content">Title</div>
```

---

## Parallax Patterns

Three main approaches — choose based on project scope:

1. **CSS `transform` on scroll** — Vanilla JS, lightest, best for simple depth.
2. **GSAP ScrollTrigger `scrub`** — Best for precise multi-element parallax timelines.
3. **Locomotive Scroll `data-scroll-speed`** — Best for declarative, section-level parallax.

**Depth rule**: Background elements move slower (`speed: -2` to `-4`), foreground faster (`speed: 1` to `2`). Middle layer stays near `0`.

---

## Motion Choreography Checklist

Before shipping any animated UI:

- [ ] **Entrance**: Does the page/section load with a clear reveal sequence?
- [ ] **Scroll**: Is scroll-driven motion smooth and not jumpy?
- [ ] **Hover**: Are micro-interactions tactile and responsive (`< 200ms`)?
- [ ] **Exit**: Do elements leave gracefully (not just disappear)?
- [ ] **Performance**: Only `transform` + `opacity` animated; GPU compositing confirmed.
- [ ] **Reduced motion**: `@media (prefers-reduced-motion: reduce)` fallback present.
- [ ] **Mobile**: Parallax intensity reduced or disabled on mobile (avoid jank).

---

## Awwwards-Level Standards

Sites that win awards share these traits — match them:

- **Typography in motion**: Headlines split into words/chars, revealed with stagger.
- **Magnetic cursor**: Custom cursor that warps toward interactive elements.
- **Smooth page transitions**: Shared element transitions or curtain wipes between routes.
- **Scroll storytelling**: Content reveals in sequence tied to scroll position.
- **Depth & dimensionality**: Parallax layers create perceived 3D space.
- **Restraint**: The best sites have one unforgettable motion moment, not twenty mediocre ones.
