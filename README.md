# DevEvent – Next.js 16 course project

A landing page for a developer-events hub ("The Hub for Every Dev Event You Can't Miss") that lists featured hackathons, meetups and conferences as cards. It was built by following a Next.js 16 course, so it is a learning project rather than an original product: it is early-stage and the event data is hard-coded sample content.

## Features

- Home page with a hero section, an "Explore Events" button and a grid of featured event cards (title, poster, location, date, time)
- Animated light-rays background (WebGL, via `ogl`) that follows the mouse
- Shared layout with a navigation bar and Google fonts (Schibsted Grotesk, Martian Mono)
- Event data kept in a typed constant in `lib/constants.ts` (twelve sample events)

## Tech stack

Next.js 16 (App Router, Turbopack), React 19 with the React Compiler enabled, TypeScript, Tailwind CSS 4, shadcn/ui configuration (`components.json`) with Radix UI, `lucide-react`, `class-variance-authority`, `clsx` and `tailwind-merge`, and `ogl` for the background effect.

## Getting started

Requires Node.js (a version supported by Next.js 16, 20.9 or newer) and npm.

```bash
npm install
npm run dev      # http://localhost:3000
```

Other scripts:

```bash
npm run build    # production build
npm run start    # serve the production build
npm run lint     # ESLint
```

`next/font/google` downloads the fonts at build and dev time, so an internet connection is needed for `dev` and `build`.

## Project structure

```
app/            layout, home page, global styles
components/     NavBar, EventCard, ExploreBtn, LightRays
lib/            constants.ts (sample events), utils.ts (class-name helper)
public/         icons and event poster images
assets.zip      original course assets (icons and images)
```

## Status and known gaps

- Event cards link to `/events/<slug>`, but no event detail pages exist yet, so those links lead to a 404.
- The "Create Event" and "Events" navigation links currently point to the home page, and there is no backend or database.
- `npm run lint` currently reports three errors (an unescaped apostrophe in `app/page.tsx` and two `any` types in `components/LightRays.tsx`); the TypeScript check (`tsc --noEmit`) passes.
- There are no tests, no CI configuration and no license file.
