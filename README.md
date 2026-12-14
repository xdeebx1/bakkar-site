# بكار: حكاية ولد نوبي (Bakkar tribute site)

A one-page Arabic (RTL) scroll story about the cartoon Bakkar. React 19 + Vite, animated with [GSAP](https://gsap.com) (ScrollTrigger) and smooth scrolling from [Lenis](https://lenis.darkroom.engineering).

## Run it

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # static site in dist/
npm run preview    # serve dist/ locally
```

Needs Node 20 or newer.

## Deploy on Vercel (from GitHub)

Import the repository in Vercel. Vercel detects Vite by itself. Settings:

| Setting | Value |
| --- | --- |
| Framework Preset | Vite |
| Install Command | `npm install` |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Node.js | 20.x or newer |

No environment variables or tokens are needed.

## Structure

```
index.html                 head, fonts and hero image preloads, #root
public/                    served as-is: fonts/, img/ (hero, cast, place, logo), audio/theme.mp3, favicon
src/
  main.jsx                 entry: registers GSAP, loads styles, renders <Root/>
  App.jsx                  page order: nav, hero, story, cast, places, game, credits, footer
  styles/global.css        all styles. Design tokens are the CSS variables at the top
  data/                    text and lists: sections, story lines, cast, places, credits, footer
  lib/                     gsap.js (plugin setup), smoothScroll.js (Lenis), hooks.js (scroll progress,
                           GSAP scope), motion.js (reduced motion, scroll helpers), format.js (Arabic digits),
                           variants.jsx (per-section variant picker, see below)
  components/              Navbar + menu overlay, SoundPill (theme song button), FigureCard, CardViewer,
                           decor (triangle patterns, dividers), icons
  sections/                Hero, Story, Cast, Places, Game, Credits, Footer
  game/physics.js          slingshot game: constants, level builder, physics, drawing
```

## Things worth knowing

- **Variants:** each section is wrapped in `<Variant id="..." of={[...]}>` (`lib/variants.jsx`). Today every section has one design, so it just renders that. The list is where an alternative design for a section would go. A visitor can pick one with `?v=cast.2` in the URL; the choice is remembered in localStorage.
- **Sound:** `SoundPill` loads `public/audio/theme.mp3` (loop, volume 0.42). The button appears after the first scroll and the song starts on the first click, tap or key press, because browsers block autoplay.
- **Reduced motion:** with `prefers-reduced-motion`, smooth scrolling and most scroll animations are off.
- **Game:** `sections/Game.jsx` is the canvas slingshot. Level layout comes from `buildLevel` in `game/physics.js` and is deterministic per level number. Best level is saved in localStorage (`bk-sling-levels`).
- **Edit text or characters:** `src/data/cast.js`, `places.js`, `story.js`, `credits.js`. Images go in `public/img/` and are referenced by path.

## Notes

Rebuilt in readable form from the published site. It renders the same page as the original.
