# Velvet Eclipse

A gothic-Victorian daily ritual, journal and monthly mystery app built with React, TypeScript and Vite.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Deploy with GitHub Pages

The included `.github/workflows/deploy.yml` builds the app and publishes the `dist` folder to GitHub Pages. In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source.

## Features

- Animated-style opening and parchment welcome screen
- Elegant responsive gothic/Victorian interface
- Daily rituals and five-consecutive-perfect-day case unlock
- Six clue envelopes per monthly mystery
- Mystery rotates automatically when the calendar month changes
- Journal entries saved in browser local storage
- Settings and local progress reset

All progress is stored locally in the current browser; no account or external service is required. Google Fonts are loaded online when available, with serif fallbacks.
