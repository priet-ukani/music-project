# Musical Map of India

A web-based cultural atlas for exploring the regional music traditions of India through an interactive map, artist catalogue, instruments, audio examples, historical timelines, learning context and analytics.

The maintained application lives in [website/](website/). Start with the [website README](website/README.md) for features, architecture, setup and development commands.

## Repository layout

~~~text
.
├── website/
│   ├── src/                  # React + TypeScript application
│   ├── public/audio/         # Regional, instrument and ambient audio assets
│   ├── docs/                 # Feature, content and implementation notes
│   ├── package.json
│   └── README.md
└── README.md
~~~

## Run locally

~~~bash
cd website
npm ci
npm run dev
~~~

## Main capabilities

- Explore musical traditions geographically by region.
- Search and filter artists by genre, instrument, community, awards and time period.
- Listen to regional tracks, instrument samples and ambient soundscapes.
- Read educational context and explore historical timelines.
- View catalogue analytics and related musical news.

## Content and asset policy

The repository includes audio and image assets. Preserve source attribution and license details when adding or replacing them. A file being present in the repository does not by itself establish permission to redistribute it.

For development details, see [website/README.md](website/README.md) and the implementation notes under [website/docs/](website/docs/).
