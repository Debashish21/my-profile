# Motion Guidelines — "The Voyage"

Goal: **silky** even though the UI is animation- and scroll-heavy.

## Stack

- **Lenis** (~3kb) — momentum/easing smooth scroll. ADD as dependency (`lenis`,
  import from `lenis/react`; the old `@studio-freight/*` packages are retired).
- **GSAP + ScrollTrigger** — drives scene progression / positional math.
- **react-three-fiber + three** — real-time WebGL boat + waves.
- **framer-motion** — component-level micro-interactions / page transitions.

## The golden integration rule

Sync Lenis's requestAnimationFrame loop to GSAP's ticker, call
`ScrollTrigger.update` on Lenis scroll, and **disable GSAP lag smoothing**
(`gsap.ticker.lagSmoothing(0)`). This is what removes scroll-jank and keeps INP low.

## Rendering decision

- Voyage visuals = **real-time WebGL**, NOT scroll-scrubbed video (video = huge
  files + mobile jank). Waves via shader/geometry; boat position mapped to scroll.
- **De-risk first:** build a standalone boat+waves prototype and confirm it feels
  silky on a mid-range phone BEFORE building the whole site on it. If WebGL can't hit
  the bar on mobile, fall back to lightweight scrubbed sprites.

## Non-negotiables

- **`prefers-reduced-motion`:** full fallback — same content as a calm, static,
  still-beautiful scroll (no boat animation, no parallax). ~25% of Apple users +
  accessibility + Core Web Vitals.
- **Lazy-load the 3D** — don't ship the WebGL bundle to users who never scroll to it,
  and never block first paint on it.
- Prefer GPU-friendly transforms (translate/scale/opacity); avoid layout thrash.
- Keep interactions 60fps; budget draw calls; watch INP.

## Scenes → motion

- `Departure` — calm entrance, name + positioning; boat idle.
- `Open sea` — arc narrative reveals on scroll (progressive revelation).
- `Islands` — each island anchors a ScrollTrigger; entering opens/foregrounds its
  case study (Problem → Product calls → Engineering calls → Outcome).
- `Horizon` — sail continues, "more incoming" fades in.

## Navigation

Persistent minimal nav (compass/lantern) can `scrollTo` any scene via Lenis; About
and Résumé are separate calm routes, not part of the scroll timeline.
