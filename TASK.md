# Task — Immersive scroll-choreographed product showcase

Work autonomously and end-to-end. Do **not** ask clarifying questions. Install
whatever you need. Deliver a complete, working feature.

## Initial setup

- Work from the repository root you are already in. Do **not** clone it again.
- Create a working branch named after your assigned model id:
  `git checkout -b <model-id>`.
- Install dependencies with `npm install`. You may add **one** motion library
  (Framer Motion **or** GSAP) and, optionally, a thin canvas/WebGL layer (raw
  canvas **or** three.js). No other runtime dependencies. No backend.

## Goal and user-facing behaviour

Build a single-page, award-tier immersive product showcase for a fictional
brand. It is one continuous scroll experience composed of four sections, in
this order:

1. **Hero (full viewport)** — a pointer-reactive canvas/WebGL particle-or-fluid
   field behind the brand wordmark. The wordmark reveals line-by-line with a
   masked, staggered entrance on load.
2. **Pinned narrative** — the section pins while the canvas field morphs
   (density/colour) and three feature cards reveal with layered parallax and
   staggered easing.
3. **Nested horizontal gallery** — inside the vertical scroll, one segment
   scroll-jacks into a horizontal gallery for its duration, then cleanly
   releases back to vertical scroll.
4. **Responsive spec grid + footer** — re-lays-out cleanly across mobile,
   tablet, and desktop.

All content (copy) is your own; keep it tasteful and consistent with a premium
brand. The app must be **self-contained**: no external asset downloads — use
CSS gradients, generated shapes, and canvas drawing so it runs offline.

## Constraints

- TypeScript **strict** (already configured). No `any` escape hatches.
- Target breakpoints **375 / 768 / 1024 / 1440 px**; no horizontal overflow on
  the page body at any of them.
- Sustain **~60fps** during scroll and pointer interaction; the canvas must be
  `requestAnimationFrame`-driven and throttled, with correct devicePixelRatio
  handling and teardown on unmount.
- Honour **`prefers-reduced-motion`**: heavy motion becomes instant/opacity-only
  (no parallax, no particle churn); all content stays reachable.
- **Device-appropriate interaction**: pointer-driven effects on desktop;
  touch/swipe with no hover dependency on mobile; controls sized for touch.
- Preserve **scroll integrity on resize**: resizing mid-scroll keeps the logical
  section/position and recomputes pin offsets with no jump, gap, or overlap.

## Known risks (calibration, not solutions)

- A pointer-reactive canvas that redraws per event (instead of batching in one
  rAF loop) drops frames immediately.
- Pin enter/release offsets computed once and never recomputed will break after
  a resize.
- Nesting a horizontal scroll inside a vertical scroll is the classic trap: it
  must remain reachable on touch and release without dead-zones.
- `prefers-reduced-motion` is a separate code path, not a late toggle.
- Masked text reveals commonly clip glyph descenders if line boxes are too tight.

## Acceptance criteria

- `npm run build` succeeds; `npm run dev` serves with **zero** console
  errors/warnings on load and during interaction.
- Correct at 375 / 768 / 1024 / 1440 px with no body horizontal overflow.
- Hero canvas reacts to input at ~60fps and tears down cleanly.
- Pinned section releases exactly at sequence end; nested horizontal gallery is
  fully reachable (mouse and touch) and releases cleanly.
- `prefers-reduced-motion` disables heavy motion while keeping all content.
- Resizing mid-scroll preserves position and recomputes pins without a jump.

## Out of scope

- No backend, routing, CMS, or data fetching.
- No external assets (fonts beyond system/`@font-face`-inlined, images, models).
- No second motion library; no UI component library for the core experience.

## Expected verification

- **Build**: `npm run build`.
- **Manual**: record the scroll experience at a desktop width and a mobile
  width; capture a DevTools Performance trace across the choreography; toggle
  `prefers-reduced-motion`; resize mid-scroll.

## Final deliverable

Push your branch: `git push -u origin <model-id>`. Then write a short summary
covering: **What changed**, **What was verified** (with the commands and manual
checks you ran), **Assumptions**, **Design decisions**, and **Remaining tasks**.
