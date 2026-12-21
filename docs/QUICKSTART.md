# Quickstart

## 1. Browse the library

The kit is plain ES modules, so it needs to be served over http rather than opened as a file. From the `jdle-kit` folder:

```
npx serve kit
```

or, with Python:

```
python3 -m http.server 8000 --directory kit
```

Open the address it prints. You get the full library: search the 1,200 components, open one to scrub through its loop, click a theme to re-theme the page, and click an icon to copy its SVG.

## 2. Play one piece at full size

```
http://localhost:8000/examples/play.html?id=crypto-swap&theme=mat
```

Every piece's id is shown in the library when you open it. Themes in the switcher: `paper`, `mat`, `halo-dark`, `halo-light`, `acid-dark`, `mint-dark`, `coral-light`.

## 3. Put a piece in your own page

```html
<link rel="stylesheet" href="kit/fonts.css">
<script type="importmap">{"imports":{"three":"./kit/vendor/three.module.js","three/addons/":"./kit/vendor/addons/"}}</script>
<canvas id="cv" width="880" height="840"></canvas>
<script type="module">
  import { byId } from './kit/registry.js';
  import { THEMES } from './kit/theme.js';
  import { loadKitFonts } from './kit/fonts.js';
  await loadKitFonts();

  const x = document.getElementById('cv').getContext('2d');
  const piece = byId['crypto-swap'], theme = THEMES.paper();
  const start = performance.now() / 1000;
  (function frame(now) {
    x.setTransform(2, 0, 0, 2, 0, 0);          // draw at 2x for a sharp canvas
    x.fillStyle = theme.bgAlt; x.fillRect(0, 0, piece.w, piece.h);
    piece.draw(x, now / 1000 - start, theme, piece.props);
    requestAnimationFrame(frame);
  })(performance.now());
</script>
```

The import map is only needed if you use the 3-D blocks or the desk.

## 4. Make a film

Open `examples/hello-film.html`. It is a 6-second vertical film built from a background, a component and a character. The whole film is one function, `window.seek(t)`, that draws the frame at time `t`. Change it, reload, and it plays.

To render it to video with Pro, install the jdle-motion skill (below) and point its renderer at your film folder. Because every frame is a pure function of time, frames can be rendered in any order, in parallel, with real motion blur.

## 5. Use the kit from an agent

jdle-icons comes with every edition. jdle-motion and the MCP server come with Pro and Team.

Skills, for Claude and any agent that reads SKILL.md folders: add `skills/jdle-motion.skill` and `skills/jdle-icons.skill`, then ask for things like:

```
/jdle-motion make a 15 s reel: chatbot vs agent
/jdle-icons icons for approved, rejected, pending
```

MCP server, so any MCP client can search the kit:

```
claude mcp add jdle-kit -- node /path/to/jdle-kit/kit/mcp.mjs
```

It offers `search_components`, `get_component`, `list_categories`, `search_icons`, `get_icon_svg`, `get_theme`, `list_templates` and `get_recipe`.
