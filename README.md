# Abdelrahman Mamdouh — Portfolio

Personal portfolio: cognitive intelligent systems (agents, voice AI, computer vision, grounded LLM pipelines).

A static site with no build step. Everything is in `index.html`; the libraries (GSAP, Lenis, three.js) and fonts load from CDNs.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page |
| `hcs-night.mp4` | HCS night stall footage |
| `horse.json` | Horse tracking boxes for the HCS video |
| `taste2.mp4` | Emotion Analyzer clip (MART PRODUCTION / Pexels, free licence) |
| `face2.json` | Face landmarks for the Emotion Analyzer clip |
| `vercel.json` | Vercel settings (clean URLs, caching for media) |

## Deploy on Vercel

1. Push this repo to GitHub.
2. On vercel.com, choose **Add New → Project** and import the repo.
3. Framework preset: **Other**. Leave the build command and output directory empty.
4. Click **Deploy**.

## Run locally

```bash
python -m http.server 8000
```

Then open http://localhost:8000. The page needs a local server, not `file://`, because it loads `horse.json` and `face2.json`.
