# Portfolio Revamp — "The Voyage" Design Doc

**Date:** 2026-07-01
**Owner:** Debashish Ram
**Status:** Approved (brainstorm), pending implementation plan

---

## 1. Purpose & positioning

Revamp the existing portfolio (`frontend/`) from a recognizable templated dev
site into a distinctive, product-led personal brand.

**Positioning (one line):** *A product thinker who can actually build it.*
Debashish is a **Product Owner / aspiring Product Manager** whose unfair advantage
is real engineering range + AI-accelerated delivery. The site must read as
**product/design-led**, not "software engineer."

- **Audience blend:** multi-disciplinary operator + personal brand. Memorable and
  inspiring, but skimmable for recruiters/hiring managers.
- **Source of truth for content:** the June 2025 résumé (see `claude/content-model.md`).
  The current `frontend/src/data.js` is **outdated** and must be replaced.

## 2. The story

**Concept:** *The Voyage* — a product thinker's voyage across a woodblock-print sea.
You sail; **islands are the work**; the **horizon is what's next**.

**Arc** (woven through hero + about, not a heavy timeline):
> Curious in AI cohorts → engineer who shipped global markets (Turkey, Mexico) →
> the realization that deciding *what* to build is the real leverage →
> Product Owner → the PM I'm becoming.

**Every project is told as a journey**, proving Debashish played every role solo:
**Problem → Product calls I made → Engineering calls I made → Outcome/impact.**

The previous "Reality Tear / cyberpunk AlterEgo" duality is **retired**. Its
placeholder data (`alterEgoData.js`) and dead router/pages are removed. The desire
for "a bit of the experimental" is honored instead by a restrained easter-egg layer.

## 3. Art direction

- **Aesthetic:** ukiyo-e / sumi-e Japanese woodblock, governed by *ma* (間) —
  space as an intentional, active design element, not leftover whitespace.
- **Palette:** deep indigo (*ai-zome*) sea, washi-paper off-white, sumi-black
  linework, single restrained accent = **vermillion / torii red** (default; gold
  is the alternate).
- **Type:** elegant serif/display for headlines (calm, editorial confidence) +
  clean sans for UI. No typewriter effect, no `#0A192F`/`#64FFDA` template palette.
- **Texture:** subtle paper grain; *seigaiha* wave pattern used as a motif, not wallpaper.

Full detail: `claude/art-direction.md`.

## 4. Information architecture

Cinematic **and** skimmable.

- **Home = the voyage spine** (scroll-driven scenes).
- **Persistent minimal nav** (compass/lantern) always offers: Work · About ·
  Résumé · Contact. Recruiters reach the work in one click; the voyage never traps navigation.
- **About & Résumé are calm, clean sub-pages** — simple click-to-open, not part of
  the boat ride.

### Voyage scenes
`Departure` (hero: name + one-line positioning) →
`Open sea` (the arc narrative) →
**`Islands`** (projects) →
`Horizon` ("more incoming" = aspiration/growth).

## 5. Projects as journeys (core feature)

Each island opens a case study with the consistent spine:

1. **Problem** — the real problem/opportunity.
2. **Product calls** — scoping, prioritization, user/flow decisions, trade-offs.
3. **Engineering calls** — architecture/tech decisions and why.
4. **Outcome** — impact, metrics, what shipped.

Initial islands (from résumé): MagicApply AI, Lead Scraper (n8n), MCP design-system
server, Medical QA chatbot, PepsiCo schema-driven UI (Turkey/Mexico), PepsiCo D2C
Mexico analytics dashboard. See `claude/content-model.md`.

## 6. Motion & technical approach

- **Keep:** React 19, CRA/CRACO, Tailwind (+ shadcn tokens), framer-motion, GSAP,
  react-three-fiber / drei / postprocessing / three.
- **Add:** **Lenis** (~3kb) for silky momentum scroll, synced to GSAP's ticker
  (disable GSAP lag smoothing). GSAP ScrollTrigger drives scene progression.
- **Rendering:** real-time **WebGL (react-three-fiber)** for the boat + waves —
  NOT scroll-scrubbed video (lighter, silkier, responsive).
- **De-risk first:** build a **boat + waves prototype** and confirm it feels silky
  (incl. mobile) *before* committing the whole site to the approach.
- **Accessibility/perf:** full `prefers-reduced-motion` fallback — same content as a
  calm, static, still-beautiful scroll. Watch INP / Core Web Vitals. Lazy-load 3D.

Full detail: `claude/motion-guidelines.md`.

## 7. Cleanup / migration

- Replace `frontend/src/data.js` with the new content model.
- Delete `alterEgoData.js`, `futureData.js`, the `alterego/` components,
  `RealityTear.jsx`, `CyberBackground.jsx`, and the audio controller — unless a
  fragment is repurposed for an easter egg.
- Resolve the `App.js` vs `AppRouter.js`/`pages/` split: pick a single wiring.
  Router is useful for the About/Résumé sub-pages; consolidate accordingly.

## 8. Easter eggs (delight layer)

- **v1 (light):** cursor-following koi, a tappable torii, a hidden lantern that
  lights the scene.
- **Phase 2:** Konami-style moonlit "night mode," and other flourishes.

Never obstruct navigation or core content.

## 9. Deliverables

- This design doc (`docs/superpowers/specs/`).
- `CLAUDE.md` at repo root — conventions, stack, story canon, do/don'ts.
- `claude/` references: `art-direction.md`, `content-model.md`,
  `motion-guidelines.md`, `research.md`.

## 10. Open decisions (confirm at review)

- Accent color: **vermillion** (default) vs gold.
- Easter eggs: **light layer in v1** (default) vs defer all to phase 2.
- Serif/display typeface: TBD during art-direction pass.

## 11. Out of scope (YAGNI)

- The full parallel cyberpunk world / audio experience.
- A backend/CMS — content stays a typed data model in the repo for now.
- Blog/writing section (can be a later phase).

## References

- Awwwards Storytelling collection: https://www.awwwards.com/awwwards/collections/storytelling/
- Codrops (GSAP + Lenis): https://tympanus.net/codrops/2026/05/28/the-never-ending-story-building-a-seamless-infinite-scroll-experience-with-gsap-lenis/
- Lenis: https://github.com/darkroomengineering/lenis
- Japanese minimalism / *ma*: https://fireart.studio/blog/japanese-minimalism-in-ui-design-for-digital-products/
- Japanese web design guide: https://www.utsubo.com/blog/japanese-web-design-style-guide
- North-star reference: https://pacomepertant.com/about
