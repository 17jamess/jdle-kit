# API

Everything in `kit/` is a plain ES module. Import what you need with a relative path.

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
  props: { ... },           // defaults; pass your own to change the content
  draw(ctx, t, theme, props) { ... },
  init?(theme, faces) { ... } // 3-D blocks only: builds their stage once per theme (async)
}
```

`draw` paints the frame at `t` seconds into a context already translated and scaled to the piece's `w × h` box. It keeps no state between calls, never reads the clock and uses no unseeded randomness, so `draw(ctx, 3.25, ...)` always paints the same frame. Backgrounds fill whatever box you give them: pass `{ ...props, w, h }` with the size in canvas units.

## registry.js

| Export | |
| --- | --- |
| `COMPONENTS` | Every piece: components, backgrounds, characters, templates and brand pieces |
| `byId[id]` | One piece by id |
| `CATS` | Category names |
| `snapshot(piece, theme, t, scale, pad)` | Draws one frame to a new canvas, for textures and thumbnails |

## theme.js and themes-gen.js

`THEMES` holds the seven house themes as functions: `THEMES.paper()`, `THEMES.mat()`, `THEMES['halo-dark']()` and so on. A theme is a flat object of colour tokens:

`mode, bg, bgAlt, surface, surface2, surface3, border, borderStrong, text, text2, text3, accent, accentSoft, accentText, onAccent, success, warning, danger, pop, shadow, glass, glassEdge`

`generatedThemes()` returns the 1,100 generated themes with the same tokens plus `id`, `name`, `neutral` and `params`. `makeTheme({ mode, h, c })` builds one from a hue, and `contrast(a, b)` returns the WCAG ratio of two hex colours. `RAMPS` holds the colour ramps the house themes are drawn from.

## core.js

Timing and motion, all pure functions of time.

| Export | |
| --- | --- |
| `ease.*` | linear, inCubic, outCubic, inOutCubic, outQuart, outExpo, inExpo, inOutExpo, outBack |
| `tw(t, t0, dur, from, to, easeFn)` | A tween that is `from` before `t0` and `to` after `t0 + dur` |
| `spring(dt, { k, z, m })` | Closed-form spring from 0 to 1 with overshoot, so frames render in any order |
| `SPR` | Spring presets: `snappy`, `bouncy`, `soft`, `heavy` |
| `clamp, lerp, inv, map` | The usual |
| `camera(ctx, W, H, { x, y, s, r })`, `logZoom(a, b, p)` | Camera moves; zooms in log space read as a constant-speed dolly |
| `shake, handheld, squash, sweep, maskedRise, typed, count` | Motion helpers used by the recipes |
| `grain, vignette` | Finishing passes |
| `rng(seed)`, `noise1(x)` | Seeded randomness |

## ui.js

Drawing helpers the pieces are built from: `card`, `button`, `chip`, `progress`, `spinner`, `dot`, `checkMark`, `avatar`, `label`, `wrap`, `measure`, `shadow`, `swatch`, `drawIcon`. `label(ctx, text, x, y, px, colour, { kind, w, align, alpha })` sets type in the kit's faces: `kind` is `ui`, `display`, `mono` or `serif`.

## icons.js

| Export | |
| --- | --- |
| `ICONS` | 1,600 icons, each `{ cat, tags, ... }`, keyed by name |
| `CATEGORIES` | The 28 categories |
| `iconSVG(name, { size, color, style, weight })` | An SVG string. `style`: `line`, `duotone`, `solid`, `soliduo`. `weight`: 1 to 5 |
| `drawIcon(ctx, name, x, y, size, opts)` | Draws the same icon on a canvas |
| `searchIcons(query)` | Names that match words in the name, tags or category |
| `iconPaths(name)` | The raw path data, for plotting or morphing |

## styles.js and style-presets.js

`stylize(dstCtx, srcCanvas, style, opts, t)` re-renders a source frame in one of 28 processes:

`dither, atkinson, halftone, riso, ascii, pixel, crt, blueprint, glitch, gradientMap, thermal, linocut, mosaic, engraving, crosshatch, stipple, posterize, lcd, ledMatrix, emboss, neonEdge, vhs, cmyk, crossStitch, contour, pointillism, kaleido, sketch`

`STYLE_PRESETS()` returns the 1,000 tuned presets, each `{ id, name, style, opts }`, ready to pass straight to `stylize`.

## world.js

`await makeWorld({ W, H, texPx, dof, paper, ink, bg })` builds the three.js desk and returns an object with:

- `print(fn)`: draw onto the paper with a canvas function `fn(ctx, t)`
- `plot(iconName, { x, z, s, t0, dur })`: the pen plotter draws an icon stroke by stroke
- `addCard(...)`: stand a kit piece on the desk as a printed card
- `focusOn(x, y, z)`, `setDof(aperture, maxBlur)`: depth of field
- `update(t)` then `render()`: draw the frame at `t`; `canvas` holds the result
- `cam`, `scene`, `THREE`: the camera, scene and three.js itself

Pass `dof: false` for about 40% faster frames when the shot doesn't need depth of field.

## fonts.js

`await loadKitFonts()` waits until every face the kit draws with has loaded. Call it before the first frame, because canvas text never waits for fonts.

## Films and rendering

A film is a page that sets `window.seek = t => { ... }` and `window.READY = true`. See `examples/hello-film.html`. The jdle-motion skill's renderer opens the page in a headless browser, calls `seek` for every frame (with sub-frame motion blur when asked) and encodes H.264 at 60 fps, 1080p or 4K, in 9:16, 16:9 or 1:1.
