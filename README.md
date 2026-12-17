# Henrik Lindqvist: photography portfolio

A single-page portfolio for landscape and portrait photography, built with TypeScript, Bootstrap 5 and Vite.
It is a static site: no server, database or API key.

Live at https://henrik-lindqvist.netlify.app

## Run locally

Needs Node.js 20.19 or later (or 22.12 or later).

```bash
npx bun install --frozen-lockfile
npm run dev
```

Then open http://localhost:3000. `npm install` also works, but it ignores `bun.lock` and creates a second lockfile.

## Build

```bash
npm run build
```

The site is written to `dist/`. Use `npm run preview` to check it locally.

## Deploy

Netlify builds and publishes the `main` branch, so pushing to `main` updates the live site.

More detail is in [PROJECT_STATUS.md](PROJECT_STATUS.md) and [DECISIONS.md](DECISIONS.md).

Originally exported from [Google AI Studio](https://ai.studio/apps/34fcde8e-c595-4c02-845e-3e21ce4a8543).
