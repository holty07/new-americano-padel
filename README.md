# Americano Padel

A React application for building fair Americano padel schedules with full partner coverage and balanced rests, then tracking points.

## Live Demo

The app is deployed on **GitHub Pages** at:

**https://holty07.github.io/new-americano-padel/**

> ⚠️ Note: GitHub Pages needs to be enabled in the repository settings (Settings → Pages). The workflow below automates the deployment once Pages is configured to source from the `gh-pages` branch (or `main` branch with `/(root)`).

## Deployment

This project is automatically deployed to GitHub Pages using GitHub Actions. The workflow (`.github/workflows/deploy.yml`):

- Triggers on every push to the `main` branch
- Installs dependencies, builds the app with `npm run build`
- Publishes the `./dist` folder to GitHub Pages using the `peaceiris/actions-gh-pages` action

The built static files are in the `dist/` directory after running `npm run build`.

### Configuring GitHub Pages

1. Go to **Settings → Pages** in the GitHub repo
2. Set **Source** to deploy from the `gh-pages` branch (or select `main` branch if using project pages configuration)
3. The workflow will then publish updates on each push to `main`

## Local Development

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) to view the app locally.

## Available Scripts

- `npm run dev` — Start development server
- `npm run build` — Build for production
- `npm run preview` — Preview the production build locally
- `npm run typecheck` — Check TypeScript types

## Features

- **Side-by-side teams** — each match card shows both teams with their score right under the team names, so it's easy to see who scored what.
- **Add more rounds** — on the Schedule tab, use "Add more rounds" to extend an existing draw. Rests stay fair first, then teams mostly pair a higher-ranked player with a lower-ranked one (by average points per game so far) against an evenly matched team, while varying partners and opponents. Scores already entered are kept. Add rounds one at a time to use the latest rankings for each.
- **Installable app** — the app ships a web app manifest and service worker, so it can be installed to the home screen as a standalone app (not just a shortcut) and works offline once loaded.