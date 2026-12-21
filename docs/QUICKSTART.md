# Quickstart

## 1. Browse the library

The kit is an ES module, so serve it over http rather than opening the file. From the `jdle-kit-pro-1.0.0 (or ultra)` folder:

```
npx serve kit
```

or, with Python:

```
python3 -m http.server 8000 --directory kit
```

Open the address it prints. Search the pieces, open one to scrub through its loop, click a theme to re-theme the page, and click an icon to copy its SVG. Every piece shows its id when you open it.

## 2. Play one piece at full size

```
http://localhost:8000/examples/play.html?id=crypto-swap&theme=mat
```

Themes in the switcher: `paper`, `mat`, `halo-dark`, `halo-light`, `acid-dark`, `mint-dark`, `coral-light`.

## 3. Put a piece in your own page

```html
<link rel="stylesheet" href="kit/fonts.css">
<canvas id="cv" width="880" height="840"></canvas>
<script type="module">
  import { byId, THEMES, loadKitFonts } from './kit/kit.min.js';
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

## 4. Make a film

Open `examples/hello-film.html`. It is a 6-second vertical film built from a background, a component and a character. The whole film is one function, `window.seek(t)`, that draws the frame at time `t`. Change it, reload, and it plays. Because each frame depends only on `t`, you can record it with any screen or canvas recorder.

## 5. Use the kit from an agent

Add `skills/jdle-icons.skill` to Claude or any agent that reads SKILL.md folders, then ask for things like:

```
/jdle-icons icons for approved, rejected, pending
```

Connect the MCP server so any MCP client can search the kit:

```
claude mcp add jdle-kit -- node /path/to/jdle-kit-pro-1.0.0 (or ultra)/kit/mcp.mjs
```

Its tools: `search_components`, `get_component`, `list_categories`, `list_templates`, `search_icons`, `list_icon_categories`, `get_icon_svg`, `get_theme`, `search_themes` and `search_styles`.

The jdle-icons skill and the MCP server come with Pro and Ultra. The jdle-motion skill, which turns one sentence into a rendered 60 fps film, comes with Ultra.
