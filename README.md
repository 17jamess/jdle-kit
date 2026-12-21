# jdle kit

**7,000 animated pieces for motion graphics, drawn in code.**

Components, icons, backgrounds, characters, render styles and themes, each one a pure function of time. Give a piece a canvas and a number of seconds and it draws that exact frame, so it plays live in a browser and renders frame-exact into 60 fps video. No After Effects, no stock footage, no subscription.

**[Try the free sample at kit.jdle.link](https://kit.jdle.link)**

---

## What's in the kit

| | Count | |
| --- | ---: | --- |
| Components | 1,200 | Cards, charts, controls, dialogs, AI agent screens, match analysis, phone screens, 3-D blocks |
| Icons | 1,600 | 28 categories on a 24-unit grid, four styles, five weights, as SVG or on canvas |
| Backgrounds | 1,100 | 39 families in 12 hues on three grounds, each a seamless 8-second loop |
| Characters | 1,000 | A flat, printed cast that bobs, blinks, looks around and changes mood |
| Render styles | 1,000 | Presets from 28 processes: dither, halftone, riso, ASCII, engraving, CMYK and more |
| Themes | 1,100 | Built in OKLCH; every theme passes WCAG contrast (body 7:1, secondary 4.5:1, controls 3:1) |

Every generated piece was rendered and checked for errors, blank frames, spills outside its frame and near-duplicates before it was kept.

## Editions

| | Kit | Pro | Ultra |
| --- | :---: | :---: | :---: |
| Price, one payment | $29 | $59 | $99 |
| Pieces | 2,322 | 4,705 | **All 7,000** |
| The browsable library, examples and docs | ✓ | ✓ | ✓ |
| jdle-icons skill: find, build or draw icons in the same style | | ✓ | ✓ |
| MCP server: search and pull pieces from any MCP client | | ✓ | ✓ |
| **jdle-motion skill: one sentence in, a rendered 60 fps film out** | | | ✓ |
| Motion recipes: kinetic type, springs, 3-D, camera, transitions | | | ✓ |
| Full, readable source | | | ✓ |
| Client work | | ✓ | ✓ |
| Updates through 1.x | ✓ | ✓ | ✓ |

Kit is a third of each section (components, icons, backgrounds, characters, render styles and themes), Pro is two thirds, and Ultra is everything.

**[See the editions](https://kit.jdle.link/#get)**

## How it works

A piece is one object with a `draw(ctx, t, theme, props)` function. A film is one function, `seek(t)`, that draws the frame at time `t`:

```js
import { byId, THEMES, spring, SPR } from './kit/kit.min.js';

const bg = byId['bg-mat-grid-160-0'], card = byId['crypto-swap'], th = THEMES.mat();

window.seek = t => {
  bg.draw(ctx, t, th, { w: 1080, h: 1920 });            // full-bleed background loop
  const p = spring(t - 0.9, SPR.bouncy);                 // closed-form spring, safe to seek
  ctx.save(); ctx.translate(80, 640 + 260 * (1 - p));
  card.draw(ctx, t - 0.9, th, card.props);               // a component plays its own loop
  ctx.restore();
};
```

Because no frame depends on the one before it, a renderer can draw frames in any order, in parallel, with real motion blur. With Ultra, you can skip the code and ask your agent:

```
/jdle-motion make a 15 s reel: chatbot vs agent
```

## Requirements

- A current browser. 3-D pieces and the desk need WebGL; everything else is plain canvas 2D.
- Node 20 or later for the MCP server (Pro and Ultra) and the film renderer (Ultra).
- No build step, no framework, no account.

## Documentation

- [Quickstart](docs/QUICKSTART.md): five minutes to your first frame
- [API](docs/API.md): the piece format and every module
- [Changelog](CHANGELOG.md)
- [Licence](LICENSE.md)

## About this repository

This repository holds the kit's documentation and is where to report problems. The kit itself is a paid download and is not in this repository.

Found a broken piece? [Open an issue](../../issues/new?template=broken-piece.md) with its id and the browser it failed in.

---

jdle kit is made by [jdle.ai](https://kit.jdle.link). Fonts under the SIL Open Font License, three.js under MIT.
