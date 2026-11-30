# DOOMSDAY PREP — MCU Mission Control

A responsive, cinematic, single-page fan project inspired by the Avengers: Doomsday countdown experience.

## Run locally

No build tools are required. Open `index.html` in a modern browser, or serve the folder with any static web server:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Included features

- Responsive desktop and mobile layout
- Live countdown to 18 December 2026 (India time)
- MCU watchlist with category filters
- Watched/unwatched tracking saved in browser localStorage
- Mission-readiness progress indicator
- Character/team roster section
- Simple watch-plan generator
- Cinematic CSS animations and visual styling

## Customization

The project is intentionally dependency-free. Edit `index.html` to change the watchlist, text, colors, sections, and countdown target.

## Deployment

This is a static website and can be deployed to Vercel, Netlify, or GitHub Pages. For Vercel, import the folder/repository and use the default static deployment settings; no build command is required and the output directory is `.`.

## Notes

This is an unofficial fan-made project and is not affiliated with Marvel Studios or Disney. Character and franchise names are used for fan reference. Visuals are CSS-generated rather than official movie artwork.
