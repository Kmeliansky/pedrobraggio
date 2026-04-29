# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install          # Install dependencies
npm run dev          # Start dev server at http://localhost:3000
npm run build        # Production build (outputs to .next/)
npm run start        # Start production server (requires build first)
npm run lint         # Type-check with tsc --noEmit (no separate test suite)
```

There is no test runner configured. Type checking (`npm run lint`) is the primary correctness tool.

## Environment

Copy `.env.example` to `.env.local` and set `GEMINI_API_KEY`. For client-side access in Next.js, prefix it as `NEXT_PUBLIC_GEMINI_API_KEY` in `.env.local`. When running in Google AI Studio, the key is injected automatically from the Secrets panel.

## Architecture

This is a **single-page Next.js (App Router) landing site** for financial consultant Pedro Braggio. The entire UI lives in `app/page.tsx` — there is no routing beyond the home page, no separate components directory, and no state management library. All sections (Hero, Metrics, Expertise, Methodology, About, Palestras, Blog, Footer) are rendered in one client component.

**Key design decisions:**
- **`'use client'` on the page** — required because `app/page.tsx` uses `useState` (accordion) and `motion/react` animations. The layout (`app/layout.tsx`) is a server component.
- **Tailwind CSS v4** via `@tailwindcss/postcss` (PostCSS plugin). Theme tokens (colors, typography utilities) are defined in `app/globals.css` under `@theme` and `@layer base`, not in a `tailwind.config` file. Custom text utilities (`.text-heading-1`, `.text-body-18`, `.text-btn`, etc.) are declared there as well.
- **Color palette**: `primary` is a gold/amber scale (`#EEBF00` base), `secondary` is a navy/dark-blue scale (`#08395C` base). These map directly to Tailwind utility classes like `bg-primary`, `text-secondary`.
- **Animations**: `motion/react` (Motion library, formerly Framer Motion) is used for entrance animations and hover effects. `AnimatePresence` drives the accordion open/close in the Methodology section.
- **Path alias**: `@` resolves to the project root (`.`), configured in `tsconfig.json`.
- **`@google/genai`** is listed as a dependency but is not currently used in the UI code — it is a template artifact from Google AI Studio scaffolding.
- **`next-env.d.ts`** is committed to the repo so TypeScript resolves Next.js types without requiring a build step first.

## Sections and their data

All content is hardcoded as arrays in `app/page.tsx`:
- `expertises` — five service cards + one CTA card in the grid
- `methodology` — four accordion steps with `activeStep` state controlling which is open
- `blogPosts` — three static article cards

Nav links use anchor hrefs (`#about`, `#expertise`, `#methodology`); the corresponding sections must keep matching `id` attributes.

Images use plain `<img>` tags (not `next/image`) with `referrerPolicy="no-referrer"` since all images are from Unsplash.
