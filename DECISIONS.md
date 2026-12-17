# Decisions

Newest first. Add an entry when a choice would be hard to work out from the code later.

## 2026-12-17: Hosted on Netlify, deployed from GitHub

- **Why:** chosen by the owner.
- **How:** Netlify detected the build settings itself, so there is no `netlify.toml`. They are listed in `PROJECT_STATUS.md`.

## 2026-12-16: The inquiry form uses the visitor's email app

- **Why:** chosen by the owner. It needs no server, account or API key.
- **How:** on submit, `src/main.tsx` builds a `mailto:` link from the form. The address is the text of `#inquiryMailLink` in
  `index.html`; it also appears in the contact details, so change both.
- **Limits:** the message is capped at 1000 characters because some browsers and email apps reject links over about 2000.
- **Rejected:** a form service, which is smoother for visitors but needs an account.

## 2026-12-16: The logo is drawn as SVG, not exported from Canva

- **Why:** it stays sharp at any size and the waterline follows `--accent-green`. The original is the "Henrik Lindqvist Logo" design in Canva.
- **How:** the mark is in two places, the header in `index.html` and `public/favicon.svg`. The icon uses thicker lines, a dark
  background and a fixed green, so change both together.

## 2026-12-16: The Send Inquiry button is red

- **Why:** requested by the owner. All other buttons stay green.
- **How:** the `.btn-send` class in `src/index.css`, added to that one button in `index.html`.

## 2026-12-16: Accent color is green, not yellow

- **Why:** requested by the owner.
- **How:** `--accent-green` (`#22c55e`) and `--accent-green-hover` (`#4ade80`) at the top of `src/index.css`.
  The form focus glow repeats the green as an `rgba()` value, so change both together.

## 2026-12-16: Install with Bun from `bun.lock`

- **Why:** `npm install` failed on an `esbuild` version conflict. `bun.lock` ships with the project and
  installs the exact versions it was built with, without editing `package.json`.
- **Rejected:** `npm install --legacy-peer-deps`, which ignores the conflict and adds a second lockfile.
- **Update, 2026-12-17:** `esbuild` was unused and has been removed, so `npm install` works. Bun stays the default so there is one lockfile.

## 2026-12-16: Run locally on port 3001, localhost only

- **Why:** another program on this computer was already using port 3000. The default `npm run dev` also makes
  the site reachable from the local network, which was not needed.
- **How:** passed as command-line options; the `dev` script is unchanged.

## 2026-12-16: Report problems, do not fix them yet

- **Why:** the request was to analyse, install, run and document. The problems found are listed in `PROJECT_STATUS.md`.

## Already in the code when received

Seen in the source. Reasons are given only where a code comment states them.

- **Plain TypeScript and Bootstrap, not React.** `index.html` loads `src/main.tsx`, which never renders a React component.
- **Gallery images use fixed `/src/assets/...` paths.** The `copy-unbundled-src-assets` plugin in `vite.config.ts`
  copies them into `dist/` so they work in production. Its comment says "Do not remove".
- **`DISABLE_HMR=true` turns off live reload and file watching.** Meant for AI Studio, to prevent flicker and save
  CPU during agent edits. Leave it unset locally.
