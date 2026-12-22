# Billings Tracery Studio

A book from 1851, turned into an app.

This page brings to life *The Power of Form Applied to Geometric Tracery* by the architect Robert William Billings: one hundred Gothic designs, all drawn from a single diagram. Browse the engravings, see the construction behind each one, turn them into stained glass, or set any of them as the rose window of a cathedral nave in real-time 3D.

Made by [Fredy Fortich](https://www.instagram.com/ai_fredyfortich) by directing AI in conversation.

## What it does

- **Book:** opens from the cloth cover to the title page.
- **Plate:** designs I to C in the book's order, each with Billings' own construction diagram, as an engraving or as stained glass. Swipe or use the arrows to turn the page.
- **Nave:** any design carved in stone and lit by the sun, with sliders for sun height, sun bearing, beam and stone depth.
- **Tricks:** every rendering technique with its own switch.
- **Export:** "Copy tracery OBJ" copies the carved window as 3D geometry.

## Run it locally

There is nothing to install or build. The page needs a local web server, because browsers block its images from being read when the file is opened directly.

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The 3D view needs a browser with WebGL 2 and an internet connection, since three.js and the fonts load from public servers.

## Put it online with GitHub Pages

In the repository, go to **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`. On a free GitHub plan the repository has to be public.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole app: layout, styles, shaders and 3D scene |
| `cover.webp`, `title.webp` | The book's cover and title page |
| `plates/1.webp` to `plates/100.webp` | One image per design, three 1040 px squares stacked: engraving, traced openings, construction diagram |

## How the 3D works

The openings of each window are traced from the engraving. A distance field from every edge shapes the carved stone, and the engraved lines are cut in as grooves. The nave is rendered with three.js r160: volumetric sunlight coloured by the glass, translucent glass, ambient occlusion, screen-space bounce light, contact-hardening shadows, planar reflections, bloom, height fog, depth of field in close views, eye adaptation, a colour grade, and temporal anti-aliasing that keeps the picture clean while the camera moves. Shaders are compiled before the first frame, and the resolution drops by itself on slower devices.

## What is Billings' and what is not

The engravings, diagrams, their order and the quoted remarks come from the book. The glass colours, glazing pattern and nave are additions. The openings were traced by software, so a few tiny ones may differ from the engraving.

## Source

Robert William Billings, *The Power of Form Applied to Geometric Tracery: One Hundred Designs and their Foundations resulting from One Diagram*, William Blackwood and Sons, Edinburgh and London, 1851. The book is in the public domain. Scan: Getty Research Institute, via the [Internet Archive](https://archive.org/details/powerofformappli00bill_0).
