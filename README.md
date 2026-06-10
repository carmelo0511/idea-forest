# Idea Forest 🌲

An interactive mind-map of ideas, rendered as a living constellation. A single self-contained HTML page — no dependencies, no build step.

**[Live demo →](https://ideaforest.vercel.app)** *(deploy your own with the button below)*

## Features

- **Radial idea map** — 15 topic nodes orbit a central "Idea Forest" hub, connected by hairline wires, each with a hand-drawn pixel-art icon
- **Living physics** — every node drifts on its own noise path, springs, collides elastically with neighbors, bounces off viewport walls, and squashes on impact
- **Drag & throw** — place a node and it stays; fling it and it glides with friction, plows through the field, and settles where it stops
- **Hover focus** — hovering a node fades the rest of the forest and reveals its subtitle
- **Branch expansion** — click a node to expand its leaf chips; click again, hit `Esc`, or click the canvas to collapse
- **Draggable center** — grab the hub and the whole constellation trails behind it on elastic springs
- **Katana load animation** — three glowing crescent sword-swings circle the logo, a final blade cuts straight through it, and the screen falls open in two halves along the cut

## Run it

Open `index.html` in a browser. That's it.

```sh
# or serve it locally
python3 -m http.server 4173
```

## Tech

Vanilla HTML/CSS/JS in one file. DOM nodes + one SVG underlay for wires, a single `requestAnimationFrame` integrator for springs/collisions/glide, CSS-only loader animation (respects `prefers-reduced-motion`), pixel icons authored as ASCII bitmaps and rendered as crisp SVG rects.

## Type

- **Newsreader** — center wordmark
- **Schibsted Grotesk** — node labels
- **IBM Plex Mono** — chips, location, hints
