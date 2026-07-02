# Anik — Web Developer Portfolio

A 3D-creator-style portfolio landing page built with React, TypeScript, Tailwind CSS, and Framer Motion.

## Stack

- React 18 + TypeScript
- Vite
- Tailwind CSS
- Framer Motion (`motion.create()` API — needs `framer-motion@^12`)
- lucide-react

## Setup

```bash
npm install
npm run dev
```

Then open the local URL Vite prints (usually `http://localhost:5173`).

## Build for production

```bash
npm run build
npm run preview
```

## Project structure

```
src/
  components/
    FadeIn.tsx           # whileInView fade/slide wrapper
    Magnet.tsx            # mouse-following magnetic hover effect
    ContactButton.tsx     # gradient pill CTA
    LiveProjectButton.tsx # outline pill CTA
    AnimatedText.tsx      # scroll-driven character reveal
  sections/
    HeroSection.tsx
    MarqueeSection.tsx
    AboutSection.tsx
    ServicesSection.tsx
    ProjectsSection.tsx
  data/
    siteData.ts           # marquee images, services, project data
  App.tsx
  main.tsx
  index.css
```

## Notes

- All images (hero portrait, decorative 3D icons, marquee GIFs, project screenshots)
  are loaded from the external URLs specified in the design brief. Swap any of them
  out in `src/data/siteData.ts` or directly in the section components.
- The Projects section uses a sticky-stacking scroll effect (cards scale down slightly
  as later cards stack on top), driven by Framer Motion's `useScroll` / `useTransform`.
- The Marquee section listens to `window.scroll` (passive) to translate two rows of
  tripled images in opposite directions.
- Colors, fonts, and spacing follow the brief exactly: background `#0C0C0C`, Kanit
  font (300–900), and the `.hero-heading` gradient-text utility class in `index.css`.
