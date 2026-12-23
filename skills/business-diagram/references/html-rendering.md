# HTML rendering

Read this after the JSON candidate passes the specification checks. It tells you how to write the diagram HTML yourself. It is guidance for you, not a program.

## Rules that never change

- Write one self-contained `.html` file: inline `<style>`, one inline `<svg>`, and at most one short inline `<script>`.
- Load nothing from the network. Do not use external scripts or style sheets, web fonts, remote images, `@import`, `url(http…)`, `fetch`, `XMLHttpRequest`, `WebSocket`, `navigator.sendBeacon`, analytics, or a library from a CDN. A link that the reader clicks is allowed only when the user supplied it.
- Use system fonts only (see the skeleton).
- Draw every shape from the JSON specification. Do not add nodes, edges, amounts, or facts that are not in it.
- Use colour tokens through `var(--…)`. Do not write a literal colour on an element, so that light and dark stay equal.
- Escape `&`, `<`, `>`, and `"` in every authored string.

## Page skeleton

```html
<!DOCTYPE html>
<html lang="en" data-theme="dark" data-preset="classic">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{meta.title}</title>
<style>/* tokens and classes from this file */</style>
</head>
<body>
<main class="container">
  <header class="header">
    <h1>{meta.title}</h1>
    <!-- <p class="subtitle"> only when meta.subtitle is set -->
    <nav class="toolbar" aria-label="Diagram controls">
      <button type="button" data-action="theme">Light / Dark</button>
      <!-- one button per meta.views entry, plus "All" -->
      <!-- "Motion" button only when meta.animation is "trace" -->
      <button type="button" data-action="svg">Save SVG</button>
      <button type="button" data-action="png">Save PNG</button>
    </nav>
  </header>
  <section class="diagram-container">
    <svg id="diagram" viewBox="0 0 W H" role="img" aria-labelledby="d-title d-desc">
      <title id="d-title">{meta.title}</title>
      <desc id="d-desc">{one sentence: type, node count, main path}</desc>
      <defs><!-- markers, grid pattern --></defs>
      <g class="layer-frames"><!-- boundaries, lanes, stages, phases, segments --></g>
      <g class="layer-edges"><!-- relationship paths --></g>
      <g class="layer-nodes"><!-- nodes, participants, states, pillars --></g>
      <g class="layer-labels"><!-- relationship label masks and labels --></g>
      <g class="layer-legend"><!-- legend, unless meta.legend.mode is hidden --></g>
    </svg>
  </section>
  <section class="cards"><!-- one card per cards[] entry --></section>
</main>
<script>/* the inline script from this file */</script>
</body>
</html>
```

Set `data-preset` to `meta.visual_preset`, or `classic` when it is omitted. Start in the theme that `prefers-color-scheme` gives; the script below does this.

Font stack for all text: `ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans", "PingFang SC", "Microsoft YaHei", sans-serif`. For IDs, tags, and protocols use `ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace`. The `editorial` preset uses `Georgia, "Times New Roman", serif` for the title and card titles.

## Colour tokens

Put these in the `<style>` block. Each component type has a fill and a stroke.

```css
:root, [data-theme="dark"] {
  --page:#020617; --grid:#1e293b; --text:#ffffff; --text-muted:#94a3b8; --text-dim:#475569;
  --panel:rgba(15,23,42,.5); --panel-border:#1e293b; --lane-fill:rgba(15,23,42,.22); --lane-stroke:#334155;
  --arrow:#64748b; --arrow-emphasis:#34d399; --mask:#0f172a;
  --frontend-fill:rgba(8,51,68,.4);    --frontend-stroke:#22d3ee;
  --backend-fill:rgba(6,78,59,.4);     --backend-stroke:#34d399;
  --database-fill:rgba(76,29,149,.4);  --database-stroke:#a78bfa;
  --cloud-fill:rgba(120,53,15,.3);     --cloud-stroke:#fbbf24;
  --security-fill:rgba(136,19,55,.4);  --security-stroke:#fb7185;
  --messagebus-fill:rgba(251,146,60,.3); --messagebus-stroke:#fb923c;
  --external-fill:rgba(30,41,59,.5);   --external-stroke:#94a3b8;
}
[data-theme="light"] {
  --page:#f8fafc; --grid:#e2e8f0; --text:#0f172a; --text-muted:#64748b; --text-dim:#94a3b8;
  --panel:#ffffff; --panel-border:#e2e8f0; --lane-fill:rgba(248,250,252,.65); --lane-stroke:#cbd5e1;
  --arrow:#94a3b8; --arrow-emphasis:#059669; --mask:#ffffff;
  --frontend-fill:rgba(34,211,238,.15);  --frontend-stroke:#0891b2;
  --backend-fill:rgba(52,211,153,.18);   --backend-stroke:#059669;
  --database-fill:rgba(167,139,250,.2);  --database-stroke:#7c3aed;
  --cloud-fill:rgba(251,191,36,.18);     --cloud-stroke:#d97706;
  --security-fill:rgba(251,113,133,.15); --security-stroke:#e11d48;
  --messagebus-fill:rgba(251,146,60,.15); --messagebus-stroke:#ea580c;
  --external-fill:rgba(148,163,184,.18); --external-stroke:#64748b;
}
```

Lifecycle state types map to these tokens: `start` and `active` → backend, `waiting` → cloud, `decision` → frontend, `success` → backend, `failure` → security, `neutral` and `external` → external.

Card `dot` colours map to: cyan → frontend stroke, emerald → backend stroke, violet → database stroke, amber → cloud stroke, rose → security stroke, orange → messagebus stroke, slate → external stroke.

### Presets

A preset changes style only. It never changes IDs, geometry, or text.

- `classic`: the tokens above, node corner radius 8, no glow.
- `signal-flow`: classic tokens, a soft radial background (two `radial-gradient`s in the frontend and database colours at 12–14% opacity), and `filter: drop-shadow(0 0 6px var(--arrow-emphasis))` on emphasis edges only.
- `blueprint`: classic tokens, a 32px grid on the page background (`linear-gradient(var(--grid) 1px, transparent 1px)` in both axes), corner radius 0, no shadow or glow.
- `editorial`: dark `--page:#181611`, light `--page:#f2eee5`, serif title and card titles, corner radius 4, no glow.

## Shared SVG parts

- Markers in `<defs>`: `arrow` (fill `var(--arrow)`) and `arrow-emphasis` (fill `var(--arrow-emphasis)`), and one for security (fill `var(--security-stroke)`). Size 8×8, `orient="auto-start-reverse"`.
- Node: a `<g class="node" data-id="{id}" tabindex="0">` with two rects of the same size. The first is filled `var(--mask)` so edges under it are hidden; the second is filled `var(--{type}-fill)` and stroked `var(--{type}-stroke)` at 1.5px. Label: 13px, weight 600, `var(--text)`, centred. Sublabel: 11px, `var(--text-muted)`, under the label. `tag`: 10px monospace chip in the top-right corner, stroke colour of the type.
- Default node size: 160×60 (architecture), 150×56 (workflow, dataflow, lifecycle). Use `size`, `width`, or `height` from the JSON when present.
- Edge: one `<path class="edge {variant}" data-from data-to>` with `fill:none` and `marker-end`.
  - `default`: `var(--arrow)`, 1.5px.
  - `emphasis`: `var(--arrow-emphasis)`, 2px.
  - `security`: `var(--security-stroke)`, 1.5px.
  - `dashed`: `var(--arrow)`, 1.5px, `stroke-dasharray: 6 4`.
  - Sequence `return`: `var(--text-muted)`, 1.25px, `stroke-dasharray: 4 4`.
  - Workflow `role`: `main` uses emphasis unless a variant is set; `error` uses security; `async` and `return` use dashed.
- Edge label: a rect filled `var(--mask)` with 4px horizontal padding and radius 3, then 11px text in `var(--text-muted)`. Width estimate: 6.5px × characters + 13px (CJK characters count twice). Put the label at the middle of the longest segment, or at `labelAt`, shifted by `labelDx`/`labelDy`, or on segment `labelSegment`.
- Boundary or frame: a rect with `fill: var(--lane-fill)`, `stroke: var(--lane-stroke)`, `stroke-dasharray: 4 4`, radius 12 (0 for blueprint), and its label at the top left in 11px uppercase `var(--text-muted)`. `security-group` uses `var(--security-stroke)` for the stroke and label.

## Routing

- Use orthogonal paths (horizontal and vertical segments only) unless `route` is `straight`.
- Ports start at side midpoints. When the JSON gives `fromSide`/`toSide`, the first and last segment must leave and enter perpendicular to that side. Otherwise pick the sides that face each other.
- When several edges use one side of a node, spread their ports evenly along that side and keep 16px from each corner.
- Honour `via` points, `channelX`, `channelY`, and the named `route` values (`bottom-channel` runs under the rows, `top-channel` above, `outside-right` beyond the last column, `return-left` back on the left, `drop` straight down, `vertical-channel` in the gap between stages).
- Every segment at least 8px; every interior segment at least 16px. Round corners with radius 6 (0 for blueprint) using `Q` or arc commands.
- Draw edges before nodes, so a node hides any line under it. An edge must still never pass through an unrelated node.

## Layout by type

### Architecture

- When `layout.mode` is `grid`, place component `row`/`col` at `origin + col × (cellW + gapX)`, `origin + row × (cellH + gapY)`. Otherwise use `pos` (top-left) and `size`.
- A boundary wraps the bounding box of its `wraps` IDs plus `pad` (default 24) and leaves room for its label above the members.
- Use `meta.viewBox` when present; otherwise fit all shapes plus 40px margin and the legend.

### Workflow

- Lanes are horizontal bands, top to bottom in array order, label on the left in a 120px gutter. `variant: "exception"` lanes use the security stroke for the label.
- Columns are equal width. A node sits in lane `lane`, column `col`, centred, moved by `yOffset`.
- Phases are headers above the lanes spanning `fromCol`..`toCol`. Groups are dashed frames in one lane spanning `fromCol`..`toCol`.
- Draw `mainPath` edges as emphasis and keep that path monotonic left to right.

### Sequence

- Participants are boxes in one top row, in array order. `meta.column_fit: "spread"` spreads them across the full width; otherwise use a 108px gap and 86px boxes.
- Each participant has a dashed lifeline (`var(--lane-stroke)`) down to the last message plus 40px.
- Each message is a horizontal arrow at its `y` from the `from` lifeline to the `to` lifeline, label above the line. A self-message is a 30px loop to the right.
- Activations are 10px-wide rects on the lifeline from `from` to `to` (y values), coloured by `type` or the participant type.
- Segments are full-width bands from `from` to `to` (y values) with their label at the left.

### Dataflow

- Stages are columns in array order, with the stage label as a header. Rows go top to bottom. A node sits at its `stage` and `row`, moved by `yOffset`.
- Put the flow `label` on the line and `classification` as a small monospace chip next to it.

### Lifecycle

- Lanes are horizontal bands. A state sits in its `lane` and `col`. Phase columns `0..4` hold the main rail; event and outcome columns `0..2` sit under the later phases.
- `start` is a filled circle with its label beside it. `decision` is a diamond. `success` and terminal states have a double border. Other states are rounded rects (pill radius for `waiting`).
- `step` is a small number badge at the top left of the state.
- A recoverable `failure` must show its transition back to the active state.

### Pillars

- Roof: a wide trapezoid across the top with the roof `label` (and `sublabel`) centred.
- Pillars: 3–6 equal columns under the roof. Each has a capital with the label and sublabel (the system of record), a shaft with the `items` as a list, and a plinth with the `tag`.
- Foundation: one bar per foundation entry across the full width, under the pillars.
- Draw no relationships.

## Brands

A node with `brand` gets a small text chip with the product name under its sublabel. Never draw, trace, or link to a logo image. `meta.node_style: "logo"` uses the same box and chip. See `references/brand-marks.md`.

## Legend

Unless `meta.legend.mode` is `hidden`, draw a legend row at the bottom of the SVG. `auto` (the default) lists only the types and variants that are present. `all` lists every key in the type's legend table in `schemas/schema-guide.md`. Apply `entries.<key>.label` and `entries.<key>.visible`.

## Cards

Under the SVG, draw one card per `cards[]` entry in a responsive grid (`grid-template-columns: repeat(auto-fit, minmax(260px, 1fr))`). A card has a coloured dot, its title, and its items as a list. Cards use `var(--panel)` and `var(--panel-border)`.

## Motion

When `meta.animation` is `"trace"`, give the main-path edges the class `trace` and animate `stroke-dashoffset` with CSS so a dash runs along them, for a finite number of loops (for example 3). The still frame must show the complete diagram. Turn motion off under `@media (prefers-reduced-motion: reduce)` and in print. The Motion button toggles a `data-motion="off"` attribute on `<html>`.

## Desktop fit

The page must fit a desktop screen without scrolling: at 1440×900, 1600×1000, and 1920×1080 `document.documentElement.scrollWidth <= innerWidth` and `scrollHeight <= innerHeight`. Make the SVG `width:100%; height:auto; max-height: calc(100vh - {header and cards height})`. Fix overflow by removing redundant content or compacting spacing, not by hiding overflow, clipping, adding an inner scroller, or shrinking text. Narrow screens may scroll.

## Inline script

Use this script, or a shorter one. It works offline and makes no network request. Remove the parts the diagram does not use.

```html
<script>
(() => {
  const root = document.documentElement;
  const svg = document.getElementById('diagram');
  root.dataset.theme = matchMedia('(prefers-color-scheme: light)').matches ? 'light' : 'dark';

  const views = /* meta.views as a JSON literal, or [] */ [];
  function showView(wanted) {
    const view = views.find(({ id }) => id === wanted);
    const focus = view ? new Set(view.focus) : null;
    const shown = (...ids) => focus ? ids.every(id => focus.has(id)) : true;
    svg.querySelectorAll('[data-id]').forEach(({ style, dataset: { id } }) => {
      style.opacity = shown(id) ? '' : '0.2';
    });
    svg.querySelectorAll('.edge').forEach(({ style, dataset: { from, to } }) => {
      style.opacity = shown(from, to) ? '' : '0.15';
    });
  }

  function exportSvg() {
    const copy = svg.cloneNode(true);
    const css = getComputedStyle(root);
    const rules = [...document.styleSheets[0].cssRules];
    const names = new Set(rules.flatMap(({ style }) => style ? [...style] : []).filter(n => n.startsWith('--')));
    const colours = [...names].map(n => n + ':' + css.getPropertyValue(n)).join(';');
    copy.setAttribute('style', colours + ';background:' + css.getPropertyValue('--page'));
    const sheet = document.createElementNS(svg.namespaceURI, 'style');
    sheet.textContent = rules.map(rule => rule.cssText).join(' ');
    copy.prepend(sheet);
    return new XMLSerializer().serializeToString(copy);
  }

  // The file is named after the page title: its letters and digits, joined by hyphens.
  function save(blob, type) {
    const words = document.title.replace(/['’]/g, '').match(/[\p{L}\p{M}\p{N}]+/gu) ?? ['diagram'];
    const link = Object.assign(document.createElement('a'), {
      href: URL.createObjectURL(blob),
      download: words.join('-') + '.' + type
    });
    link.dispatchEvent(new MouseEvent('click'));
    setTimeout(() => URL.revokeObjectURL(link.href), 1000);
  }

  document.querySelector('.toolbar').addEventListener('click', ({ target }) => {
    const button = target.closest('button');
    if (!button) return;
    const { action, view } = button.dataset;
    if (action === 'theme') root.dataset.theme = root.dataset.theme === 'dark' ? 'light' : 'dark';
    if (action === 'motion') root.dataset.motion = root.dataset.motion === 'off' ? '' : 'off';
    if (action === 'view') showView(view);
    if (action === 'svg') save(new Blob([exportSvg()], { type: 'image/svg+xml' }), action);
    if (action === 'png') {
      const img = new Image(), box = svg.viewBox.baseVal, scale = 2;
      img.onload = () => {
        const canvas = document.createElement('canvas');
        canvas.width = box.width * scale;
        canvas.height = box.height * scale;
        canvas.getContext('2d').drawImage(img, 0, 0, canvas.width, canvas.height);
        canvas.toBlob(blob => save(blob, action));
      };
      img.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(exportSvg());
    }
  });
})();
</script>
```

View buttons use `data-action="view"` and `data-view="{view id}"`; the "All" button uses `data-view=""`. Show `view.note` in a small status line when a view is active.
