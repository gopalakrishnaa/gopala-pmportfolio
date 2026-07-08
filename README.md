# Gopala — PM Portfolio

AI Product Manager portfolio for Gopalakrishna Anegundi, built in Apple-style **liquid glass** (glassmorphism with real SVG-displacement refraction).

**Live:** https://gopala-pmportfolio.vercel.app/

## Stack

- Single static `index.html` — no build step, no framework
- [liquid-glass.js](https://github.com/deepika-builds/liquid-glass) (MIT, vendored) for physically-inspired glass refraction on nav and buttons — frosted `backdrop-filter` fallback on Safari/Firefox
- Animated mesh-gradient backdrop, scroll-reveal via `IntersectionObserver`

## Run locally

```sh
python3 -m http.server 4173
# open http://localhost:4173
```

## Deploy

Hosted on Vercel as a static site — push to `main` redeploys.
