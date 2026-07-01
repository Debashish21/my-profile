# Research — trends & references (2026)

Captured during brainstorm (2026-07-01). Informs "The Voyage."

## Scrollytelling is a peak-2026 trend — and our stack is the proven way

- Award-winning scroll stories (e.g. *The Monolith Project*) are multi-scene,
  scroll-driven, built on **Three.js + React Three Fiber + GSAP** — exactly our stack.
- Core technique = **progressive revelation**: the story unfolds as you scroll; the
  visitor becomes a participant, not an observer.
- Awwwards WebGL winners lean on **atmosphere and pacing** over raw spectacle
  (Equinox, Solar Journey) — restraint wins.
- Sources:
  - https://www.awwwards.com/awwwards/collections/storytelling/
  - https://www.utsubo.com/blog/immersive-storytelling-websites-guide
  - https://www.creativedevjobs.com/blog/best-threejs-portfolio-examples-2025

## Japanese aesthetic: it's about *ma* (間)

- *Ma* = space as an **intentional, active** element (the charged interval), not
  leftover whitespace. It gives surrounding elements weight and rhythm.
- Ukiyo-e prints deliberately use **less detail** so the composition breathes.
- The premium / global-facing Japanese web is minimal and built on *ma* (note:
  domestic commercial JP web is often dense — not our reference).
- Sources:
  - https://fireart.studio/blog/japanese-minimalism-in-ui-design-for-digital-products/
  - https://www.utsubo.com/blog/japanese-web-design-style-guide
  - https://www.artshelp.com/ukiyo-e/

## Silky scroll = Lenis + GSAP ScrollTrigger

- Lenis (~3kb) handles momentum/easing; GSAP ScrollTrigger handles positional math.
- Sync Lenis rAF to GSAP ticker; disable GSAP lag smoothing → jank-free, better INP
  (a Core Web Vital since Mar 2024).
- `@studio-freight/react-lenis` + `hamo` retired (Apr 2026); use `lenis` (`lenis/react`),
  drop deprecated `smoothTouch`.
- `prefers-reduced-motion` is mandatory (~25% of macOS/iOS users).
- Sources:
  - https://github.com/darkroomengineering/lenis
  - https://devdreaming.com/blogs/nextjs-smooth-scrolling-with-lenis-gsap
  - https://tympanus.net/codrops/2026/05/28/the-never-ending-story-building-a-seamless-infinite-scroll-experience-with-gsap-lenis/

## North-star reference

- https://pacomepertant.com/about — minimalist, self-assured, fragmented/poetic bio,
  portfolio-first, "clean at times, experimental at others" duality. Our lodestar for
  tone and restraint.
