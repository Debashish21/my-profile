# CLAUDE.md — Debashish Ram Portfolio ("The Voyage")

Guidance for working in this repo. Read this before making changes.

## What this is

A personal portfolio being revamped into **"The Voyage"** — a product thinker's
voyage across a Japanese woodblock-print (ukiyo-e) sea, where **islands are the
work** and the **horizon is what's next.**

- **Design doc (canonical):** `docs/superpowers/specs/2026-07-01-portfolio-voyage-design.md`
- **References:** `claude/art-direction.md`, `claude/content-model.md`,
  `claude/motion-guidelines.md`, `claude/research.md`

## Positioning — read before writing any copy

- Debashish is a **Product Owner / aspiring Product Manager**, NOT "software engineer."
- Tagline: **"A product thinker who can actually build it."** Engineering range is
  his *unfair advantage as a product person*, never a competing identity.
- **Content source of truth is the résumé** (`claude/content-model.md`).
  The old `frontend/src/data.js` is OUTDATED — do not treat it as truth.

## Tech stack

- React 19, CRA via **CRACO** (`@` → `frontend/src`), yarn.
- Tailwind + shadcn-style tokens (`components/ui`).
- Motion: **framer-motion**, **GSAP** (+ ScrollTrigger), **Lenis** (to be added).
- 3D: **react-three-fiber** + drei + postprocessing + three.
- Dev: `cd frontend && yarn start`. Build: `yarn build`.

## Conventions

- Keep components focused and small; one clear purpose each (see design doc §"isolation").
- Follow existing Tailwind + shadcn token patterns; don't hardcode the old
  `#0A192F`/`#64FFDA` palette — that template look is being replaced (see art-direction).
- Content lives in a typed data model in the repo (no backend/CMS yet).
- Every project renders on the spine: **Problem → Product calls → Engineering calls → Outcome.**

## Do / Don't

- ✅ Product-led, calm, editorial tone. *Ma* (intentional negative space).
- ✅ Silky motion via Lenis+GSAP; ALWAYS provide a `prefers-reduced-motion` fallback.
- ✅ De-risk the 3D voyage with a boat+waves prototype before building on it.
- ❌ Don't reintroduce the retired cyberpunk "Reality Tear / AlterEgo" world.
- ❌ Don't let the voyage trap navigation — persistent nav + clean About/Résumé sub-pages always.
- ❌ Don't call Debashish a "software engineer" in visitor-facing copy.

## Current entry-point note

`index.js → App.js` is what renders today. `AppRouter.js` + `pages/` exist but are
NOT wired in (dead/alternate code). Consolidate to one wiring during the revamp;
the router is useful for the About/Résumé sub-pages.

---

## Available tooling — check this before planning any task

We have a rich set of skills, plugins, connectors, and agents installed. When
planning work, actively ask "is there a skill/agent/connector that does this
better?" Highlights below are ordered by relevance to this project.

### Design & research — PRIMARY
- **`refero-design`** — research-first design methodology; the DEFAULT authority for
  any visual/UI decision. Its rule: ground every design in named references +
  a decision ledger before building (anti-AI-slop). Route visual work through it
  before generic design skills. Richer with the Refero MCP connector (not yet added).
- **`frontend-design`** — supplements implementation details after Refero synthesis.
- **`ui-ux-pro-max`** plugin skills: `design`, `ui-styling`, `design-system`,
  `banner-design`, `brand`, `slides`.

### Motion & 3D — core to "The Voyage"
- Skills: **`gsap-scrolltrigger`**, **`motion-framer`** (framer-motion),
  **`react-three-fiber`**, **`animated-component-libraries`**, and the
  **`core-3d-animation`** bundle (`threejs-webgl`, `babylonjs-engine`,
  `react-three-fiber`, `motion-framer`, `gsap-scrolltrigger`).
- Matching subagents exist for each (e.g. `react-three-fiber:react-three-fiber-architect`,
  `core-3d-animation:threejs-webgl-architect`, `gsap-scrolltrigger-choreographer`,
  `motion-framer-choreographer`). Use for heavy, isolated motion/3D build tasks.

### Process — superpowers (follow these)
`brainstorming` → `writing-plans` → `executing-plans` / `subagent-driven-development`;
plus `test-driven-development`, `systematic-debugging`, `verification-before-completion`,
`requesting-code-review` / `receiving-code-review`, `using-git-worktrees`,
`dispatching-parallel-agents`, `finishing-a-development-branch`, `writing-skills`.

### Deploy / infra (when we host)
- **`vercel:*`** skills (`deploy`, `env`, `nextjs`, `shadcn`, `vercel-cli`, etc.) +
  agents (`deployment-expert`, `performance-optimizer`, `ai-architect`). Note the
  résumé already lists `debashish-profile.vercel.app`, so Vercel is the likely host.
- **`supabase:*`** — only if we ever add a backend/CMS (currently OUT of scope).

### Built-in utility skills
`code-review`, `verify`, `run`, `init`, `update-config`, `loop`, `schedule`,
`security-review`, `fewer-permission-prompts`, `claude-api`.

### Video/media (available, likely unused for this)
HyperFrames/HeyGen suite (`hyperframes`, `motion-graphics`, `website-to-video`,
`embedded-captions`, …).

### Connectors (MCP servers) currently available
- **Adobe for Creativity** — Firefly image gen/edit, background removal, vectorize,
  color/tone adjust, `font_recommend`/`find_fonts`. USEFUL for ukiyo-e imagery,
  textures (washi/seigaiha), koi/torii/lantern assets, and image cleanup.
- **Three.js 3D Viewer** — preview/learn Three.js scenes. **Mermaid Chart** — diagrams.
- **Canva**, **Gamma** — graphics/decks. **HyperFrames by HeyGen** — video.
- **Google Drive / Gmail / Google Calendar** — personal data/files.
- Plugin MCPs: **Supabase**, **Vercel**.

### Agents (generic)
`Explore` (fan-out search), `Plan` (architecture), `general-purpose`, plus the
domain motion/3D and Vercel agents above.

### Marketplaces installed
`claude-plugins-official` (superpowers, vercel, supabase, …),
`claude-design-skillstack` (freshtechbro/claudedesignskills),
`ui-ux-pro-max-skill` (nextlevelbuilder).

---

## Resuming this project in a new session

Everything needed to continue lives in-repo. To pick up where we left off:

1. Open Claude Code in `/Users/80952452/Downloads/SideHustle/my-profile`.
2. Run **`/reload-plugins`** so `refero-design` activates. (Optional: add the
   **Refero MCP** connector for live style/screen/flow research.)
3. Say: *"Continue the portfolio revamp (The Voyage). Read `CLAUDE.md`, `claude/`,
   and `docs/superpowers/specs/2026-07-01-portfolio-voyage-design.md`. Then use
   `refero-design` to lock the visual direction, then `writing-plans`."*

**State when we paused (2026-07-01):** design approved; design doc + `CLAUDE.md` +
`claude/` references written (uncommitted on `main`). NEXT: (a) commit these docs
on a branch, (b) run `refero-design` to reference-lock the ukiyo-e art direction,
(c) `writing-plans`, (d) build starting with a boat+waves prototype to de-risk motion.
