# Musical Map of India

An interactive cultural atlas exploring India's regional music traditions through geography, artist profiles, instruments, audio examples, historical context, and data-driven visualizations.

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=111827" alt="React 19"/>
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Vite-Rolldown-646CFF?logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/Visuals-D3%20%2B%20Recharts-7C3AED" alt="D3 and Recharts"/>
</p>

## Experience

- **Interactive India map:** explore musical regions geographically and open region-specific profiles.
- **Regional artist catalogue:** discover artists, genres, instruments, awards, communities and active periods.
- **Audio exploration:** listen to regional music and instrument samples through a shared audio player.
- **Advanced filters:** combine genre, instrument, artist status, awards, communities, time periods and text search.
- **Cultural learning:** contextual overlays explain traditions, instruments and regional background.
- **Timeline:** explore musical traditions across historical periods.
- **Analytics:** inspect regional and catalogue-level summaries.
- **Musical news:** discover current context and updates related to Indian music.

## Tech stack

- React 19 and TypeScript
- Vite / Rolldown build
- Tailwind CSS 4
- D3, Recharts and an India map component
- Framer Motion
- Howler and WaveSurfer for audio experiences
- Lucide icons

## Project structure

~~~text
.
├── website/
│   ├── public/
│   │   ├── audio/              # Regional music, instrument and ambient samples
│   │   └── music-map.svg       # App favicon
│   ├── src/
│   │   ├── components/         # Map, filters, region modal, audio, analytics and timeline
│   │   ├── data/               # Region and artist datasets
│   │   ├── types/               # Shared TypeScript models
│   │   └── utils/               # Mobile and interaction helpers
│   ├── docs/                    # Feature and content implementation notes
│   ├── package.json
│   └── package-lock.json
└── README.md
~~~

## Run locally

Requires Node.js 20+.

~~~bash
cd website
npm ci
npm run dev
~~~

Open the local URL printed by Vite.

Production build and preview:

~~~bash
npm run build
npm run preview
~~~

Run lint checks:

~~~bash
npm run lint
~~~

## Content and audio

Regional content is maintained in the typed data modules under src/data. Audio assets are stored under public/audio and indexed by the accompanying audio manifest and documentation.

When adding or replacing audio, preserve attribution and licensing information in the relevant audio catalogue. Do not assume that a file's presence in the repository grants permission to redistribute it. Keep backup files and unused alternatives out of production bundles unless they are intentionally referenced.

## Engineering notes

The application is feature-rich and contains detailed implementation notes under website/docs. Those documents remain the source of truth for the existing map, search, timeline, educational, analytics and audio features.

The main app previously contained temporary console logging around region selection and modal lifecycle. Those debug statements have been removed; functional error reporting should use structured development-only diagnostics rather than noisy render logs.

## Roadmap

- [ ] Add automated tests for region filtering, search combinations, and modal selection.
- [ ] Add accessibility checks for map navigation and non-map region selection.
- [ ] Add audio attribution/license metadata and validate every audio manifest entry.
- [ ] Lazy-load large audio assets and provide explicit loading/error states.
- [ ] Add content-source citations for regional traditions and artist biographies.
- [ ] Add an automated production bundle-size budget.
- [ ] Add visual regression tests for desktop and mobile layouts.

## Copyright and cultural accuracy

Music, photographs, artist biographies and cultural descriptions require clear source and licensing records. Keep attribution close to each asset and avoid presenting regional traditions as homogeneous or static.
