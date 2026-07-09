# immersive-showcase

Starting state for a frontend feature eval: **build an immersive,
scroll-choreographed product showcase** — a pointer-reactive canvas hero, a
pinned narrative with parallax card reveals, a horizontal gallery nested inside
the vertical scroll, and a responsive spec grid — holding 60fps and honouring
`prefers-reduced-motion`.

This repository is an intentional **blank slate**: a fresh Vite + React +
TypeScript (strict) + Tailwind scaffold with no feature built yet. Building the
feature is the task. See **TASK.md** for the full brief and acceptance criteria.

## Stack

- Vite 5, React 18, TypeScript 5 (strict), Tailwind CSS 3.
- The builder may add **one** motion library (Framer Motion or GSAP) and,
  optionally, a thin canvas/WebGL layer (raw canvas or three.js). No backend.

## Getting started

```
npm install
npm run dev      # http://localhost:5173
npm run build    # type-check + production build
```
