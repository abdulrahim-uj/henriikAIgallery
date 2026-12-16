# Project Status

_Last updated: 2026-12-16_

## What this is

A single-page photography portfolio for "Henrik Lindqvist", exported from Google AI Studio.
It is a static front end: no backend, no database, no API calls.

**State: installs, typechecks, builds and runs.** Source changes since the export: the accent is green instead of yellow, the Send Inquiry button is red, the small line above the main heading is reworded, the header and browser tab have a logo, the hero photo fits on phones, and the inquiry form opens a pre-filled email.

## How to run

Needs Node.js (checked with v22.21.0). Install with Bun, not `npm install` (see Known issues, 1).

```bash
npx bun install --frozen-lockfile
npm run dev                                                      # port 3000, reachable from your network
npm run dev -- --port=3001 --strictPort --host=127.0.0.1         # port 3001, this computer only
```

| Command | Does |
|---|---|
| `npm run lint` | Typecheck (`tsc --noEmit`) |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the production build |
| `npm run clean` | Delete `dist/` |

No `GEMINI_API_KEY` or `.env.local` is needed. The README asks for one, but no code reads it.

## How it is built

TypeScript that updates the page directly, with Bootstrap 5 for layout, modal and mobile menu. Vite serves and bundles it.

| File | Role |
|---|---|
| `index.html` | All page sections, the inquiry form and the lightbox markup |
| `src/main.tsx` | All behaviour: gallery, filters, lightbox, form |
| `src/data/portfolio.ts` | The 6 photos and their details (`PORTFOLIO_PLATES`) |
| `src/index.css` | Theme (dark, green accent) and layout |
| `public/favicon.svg` | Browser tab icon. The same mark is drawn inline in the `index.html` header |
| `src/assets/images/` | 6 JPEGs, 680–872 KB each |
| `src/App.tsx` | Unused React stub |
| `vite.config.ts` | Also copies `src/assets` into `dist/`, which the gallery images depend on |

To add a photo: put the image in `src/assets/images/`, add an entry to `PORTFOLIO_PLATES`,
and update the hard-coded filter counts in `index.html` (lines 208, 215, 222).

## Checked on 2026-12-16

In headless Chrome against the dev server:

- Filters show 6 / 3 / 3 photos, and all 6 images load
- Lightbox opens, arrow keys work and wrap around
- "Inquire About This Print" pre-fills the form
- Form validation and the confirmation message appear
- The mobile menu opens, and closes after a link is chosen
- Typecheck and production build pass; `bun audit` reports no known vulnerabilities

Not checked: the production build in a browser, other browsers, real phones, screen readers.
There are no automated tests.

## Known issues

1. **`npm install` fails (ERESOLVE).** `package.json` line 31 has `esbuild ^0.25.0`, but Vite 8 accepts only `^0.27 || ^0.28`.
2. **The inquiry form depends on the visitor's email app.** It opens a pre-filled email to `studio@henriklindqvist.no`;
   nothing is sent until the visitor presses send. With no email app set up, they only get the address to write to.
   Whether that inbox exists has not been confirmed.
3. **Unused dependencies:** `@google/genai`, `express`, `dotenv`, `lucide-react`, and React itself apart from the
   `App.tsx` stub and the Vite config. `esbuild`, `tsx`, `autoprefixer` and `@types/express` are not used directly
   either. Tailwind is loaded as a plugin, but the CSS never imports it.
4. **Minor:** no social preview image; Vite warns that `__dirname` in
   `vite.config.ts` will stop working in a future major version; fonts come from Google Fonts, so they need internet.
