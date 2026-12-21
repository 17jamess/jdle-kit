# API

Kit and Pro ship the kit as one module, `kit/kit.min.js`. Ultra ships the same API as readable modules in `kit/` (registry.js, core.js, ui.js, theme.js, icons.js and so on).

```js
import { byId, COMPONENTS, THEMES, spring, SPR, tw, ease, label, iconSVG, stylize, STYLE_PRESETS, generatedThemes, loadKitFonts, makeWorld } from './kit/kit.min.js';
```

## The piece

Every component, background and character is one object:

```js
{
  id: 'crypto-swap',        // unique, stable across 1.x
  name: 'Crypto Swap',
  cat: 'Finance',           // category shown in the library
  w: 440, h: 420,           // design size in canvas units
  dur: 8,                   // loop length in seconds
  desc: 'A token swap that quotes, confirms and settles.',
  props: { ... },           // defaults
  draw(ctx, t, theme, props) { ... },
  init?(theme, faces) { ... } // 3-D blocks only: builds their stage once per theme (async)
}
```

`draw` paints the frame at `t` seconds into a context already translated and scaled to the piece's `w × h` box. It keeps no state between calls and never reads the clock, so `draw(ctx, 3.25, ...)` always paints the same frame. Backgrounds fill whatever box you give them: pass `{ ...props, w, h }` with the size in canvas units.

## Pieces

| Export | |
| --- | --- |
| `COMPONENTS` | Every piece in this edition: components, backgrounds, characters, templates and brand pieces |
| `byId[id]` | One piece by id |
| `CATS` | Category names |
| `snapshot(piece, theme, t, scale, pad)` | Draws one frame to a new canvas, for textures and thumbnails |
| `EDITION` | `'pro'` |

## Themes

`THEMES` holds the seven house themes as functions: `THEMES.paper()`, `THEMES.mat()`, `THEMES['halo-dark']()` and so on. A theme is a flat object of colour tokens: `mode, bg, bgAlt, surface, surface2, surface3, border, borderStrong, text, text2, text3, accent, accentSoft, accentText, onAccent, success, warning, danger, pop, shadow, glass, glassEdge`. `generatedThemes()` returns this edition's generated themes with the same tokens plus `id`, `name` and `neutral`. `contrast(a, b)` returns the WCAG ratio of two hex colours.

## Motion

| Export | |
| --- | --- |
| `ease.*` | linear, inCubic, outCubic, inOutCubic, outQuart, outExpo, inExpo, inOutExpo, outBack |
| `tw(t, t0, dur, from, to, easeFn)` | A tween that is `from` before `t0` and `to` after `t0 + dur` |
| `spring(dt, { k, z, m })` | Closed-form spring from 0 to 1 with overshoot, so frames render in any order |
| `SPR` | Spring presets: `snappy`, `bouncy`, `soft`, `heavy` |
| `clamp, lerp, inv, map` | The usual |
| `camera`, `logZoom`, `shake`, `handheld`, `squash`, `sweep`, `maskedRise`, `typed`, `count` | Camera and motion helpers |
| `grain`, `vignette` | Finishing passes |
| `rng(seed)`, `noise1(x)` | Seeded randomness |

## Drawing

`card`, `button`, `chip`, `progress`, `spinner`, `dot`, `checkMark`, `avatar`, `label`, `wrap`, `measure`, `shadow`, `swatch`. `label(ctx, text, x, y, px, colour, { kind, w, align, alpha })` sets type in the kit's faces: `kind` is `ui`, `display`, `mono` or `serif`.

## Icons

| Export | |
| --- | --- |
| `ICONS` | This edition's icons, each `{ cat, tags, ... }`, keyed by name |
| `CATEGORIES` | Their categories |
| `iconSVG(name, { size, color, style, weight })` | An SVG string. `style`: `line`, `duotone`, `solid`, `soliduo`. `weight`: 1 to 5 |
| `drawIcon(ctx, name, x, y, size, opts)` | Draws an icon on a canvas |
| `searchIcons(query)` | Names that match words in the name, tags or category |
| `iconPaths(name)` | The raw path data, for plotting or morphing |

## Render styles

`stylize(dstCtx, srcCanvas, style, opts, t)` re-renders a source frame in one of 28 processes (`STYLE_IDS`). `STYLE_PRESETS()` returns this edition's tuned presets, each `{ id, name, style, opts }`, ready to pass to `stylize`.

## The desk

`await makeWorld({ W, H, texPx, dof, paper, ink, bg })` builds the three.js desk: `print(fn)`, `plot(iconName, { x, z, s, t0, dur })`, `addCard(...)`, `focusOn(x, y, z)`, `update(t)` then `render()`. Pass `dof: false` for about 40% faster frames.

## Fonts

`await loadKitFonts()` waits until every face the kit draws with has loaded. Call it before the first frame.

## Films

A film is a page that sets `window.seek = t => { ... }` and `window.READY = true`. See `examples/hello-film.html`.
