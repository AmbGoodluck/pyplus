# PyPulse

A 15-minute morning and evening trainer for Python syntax and LeetCode patterns. It uses spaced repetition across 48 cards in three stages, with typing drills, flashcards, streaks and progress stats. Progress is saved in your browser.

It installs as an app on your phone or laptop (Add to Home Screen / Install) and works offline after the first visit.

## Project layout

```
public/
  index.html             the app
  manifest.webmanifest   install details (name, icons, colors)
  sw.js                  service worker for offline use
  _headers               caching headers
  icons/                 app icons (PNG + SVG)
wrangler.jsonc           Cloudflare Workers static assets config
package.json             wrangler dev and deploy scripts
```

## Run locally

```
npm install
npm run dev
```

## Deploy

Pushes to `main` deploy automatically through Cloudflare Workers Builds once the repo is connected in the Cloudflare dashboard. To deploy by hand:

```
npm run deploy
```
