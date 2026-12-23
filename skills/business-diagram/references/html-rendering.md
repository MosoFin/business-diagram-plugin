# HTML rendering

Read this after the JSON candidate passes the specification checks. It describes the page in words and tables. You write the markup, the styles, and the short script yourself.

## Rules that never change

- Write one self-contained `.html` file: one inline `style` element, one inline `svg`, and at most one short inline `script`.
- Load nothing from the network. Do not use external scripts or style sheets, web fonts, remote images, analytics, a library from a CDN, or any script call that sends or requests data. The file checks in `references/delivery-contract.md` list what to search for. A link that the reader clicks is allowed only when the user supplied it.
- Use system fonts only (see "Fonts").
- Draw every shape from the JSON specification. Do not add nodes, edges, amounts, or facts that are not in it.
- Take every colour from the token tables. Do not write a literal colour on an element, so that light and dark stay equal.
- Escape ampersands, angle brackets, and double quotes in every authored string.

## Page skeleton

Write a standard HTML5 page with the parts below. Keep the element names, classes, IDs, and attributes as given, because the styles and the script use them.

- The `html` element has `lang`, `data-theme` set to `dark` (the script corrects it when the page opens), and `data-preset` set to `meta.visual_preset`, or to `classic` when it is omitted.
- The `head` has the UTF-8 character set, a viewport tag for the device width, a `title` with `meta.title`, and the `style` element.
- The `body` has one `main` element with class `container`, and then the `script` element.
- Inside `main`, in this order:
  1. A `header` with class `header`. It holds an `h1` with `meta.title`, a `p` with class `subtitle` only when `meta.subtitle` is set, and the toolbar.
  2. A `section` with class `diagram-container`. It holds the diagram.
  3. A `section` with class `cards`. It holds one card for each entry in `cards`. Leave it out when there are none.

### Toolbar

The toolbar is a `nav` with class `toolbar` and the accessible name "Diagram controls". Its controls are `button` elements of type `button`, in this order:

| Button text | Include it when | `data-action` | `data-view` |
|---|---|---|---|
| Light / Dark | always | `theme` | not set |
| All | `meta.views` has entries | `view` | empty |
| The view's `label` | one for each entry in `meta.views` | `view` | the view's `id` |
| Motion | `meta.animation` is `trace` | `motion` | not set |
| Save SVG | always | `svg` | not set |
| Save PNG | always | `png` | not set |

When `meta.views` has entries, add a small status line after the buttons: an empty `p` with class `view-note` and the role `status`.

### Diagram

The diagram is one `svg` with the ID `diagram`, a `viewBox` that starts at 0 0, the role `img`, and an `aria-labelledby` attribute that names the two IDs below. It holds these parts in this order, because later parts are drawn on top of earlier ones:

1. A `title` with the ID `d-title`. Its text is `meta.title`.
2. A `desc` with the ID `d-desc`. Its text is one sentence with the type, the node count, and the main path.
3. A `defs` element with the arrow markers.
4. Five `g` groups, each with one of these classes:
   - `layer-frames`: boundaries, lanes, stages, phases, segments
   - `layer-edges`: relationship paths
   - `layer-nodes`: nodes, participants, states, pillars
   - `layer-labels`: relationship label masks and labels
   - `layer-legend`: the legend, unless `meta.legend.mode` is `hidden`

## Fonts

- All text: `ui-sans-serif, system-ui, "Segoe UI", Roboto, "Noto Sans", "PingFang SC", "Microsoft YaHei", sans-serif`.
- IDs, tags, and protocols: `ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace`.
- The title and card titles in the `editorial` preset: `Georgia, "Times New Roman", serif`.

Set the font on the `svg` element as well as on the page.

## Styles that also work in a saved file

The Save buttons copy the `svg` and the style sheet, but nothing around the `svg`. So every rule that draws a part of the diagram, its font included, must work without the page:

- Start its selector at the ID `diagram`, or at a class inside the diagram. Never name the page, the `main` element, or the container in it.
- When a rule depends on the theme, the preset, or motion, select on that attribute alone, without the `html` element.

## Colour tokens

Define every token below as a CSS custom property, with a dark and a light value. Its name is the token name after the two hyphens that CSS requires, and elements use it through `var(--…)`. The dark values also apply when no theme is set.

The tables give hex colours without the number sign. Add it when you write the CSS. "at 40%" is the opacity.

| Token | Dark | Light |
|---|---|---|
| `page` | 020617 | f8fafc |
| `grid` | 1e293b | e2e8f0 |
| `text` | ffffff | 0f172a |
| `text-muted` | 94a3b8 | 64748b |
| `text-dim` | 475569 | 94a3b8 |
| `panel` | 0f172a at 50% | ffffff |
| `panel-border` | 1e293b | e2e8f0 |
| `lane-fill` | 0f172a at 22% | f8fafc at 65% |
| `lane-stroke` | 334155 | cbd5e1 |
| `arrow` | 64748b | 94a3b8 |
| `arrow-emphasis` | 34d399 | 059669 |
| `mask` | 0f172a | ffffff |

Each component type has two tokens: its name followed by `-fill`, and its name followed by `-stroke`. For example, `backend` has `backend-fill` and `backend-stroke`.

| Component type | Dark fill | Dark stroke | Light fill | Light stroke |
|---|---|---|---|---|
| `frontend` | 083344 at 40% | 22d3ee | 22d3ee at 15% | 0891b2 |
| `backend` | 064e3b at 40% | 34d399 | 34d399 at 18% | 059669 |
| `database` | 4c1d95 at 40% | a78bfa | a78bfa at 20% | 7c3aed |
| `cloud` | 78350f at 30% | fbbf24 | fbbf24 at 18% | d97706 |
| `security` | 881337 at 40% | fb7185 | fb7185 at 15% | e11d48 |
| `messagebus` | fb923c at 30% | fb923c | fb923c at 15% | ea580c |
| `external` | 1e293b at 50% | 94a3b8 | 94a3b8 at 18% | 64748b |

Lifecycle state types map to these tokens: `start` and `active` → backend, `waiting` → cloud, `decision` → frontend, `success` → backend, `failure` → security, `neutral` and `external` → external.

Card `dot` colours map to: cyan → frontend stroke, emerald → backend stroke, violet → database stroke, amber → cloud stroke, rose → security stroke, orange → messagebus stroke, slate → external stroke.

### Presets

A preset changes style only. It never changes IDs, geometry, or text.

- `classic`: the tokens above, node corner radius 8, no glow.
- `signal-flow`: classic tokens, a soft radial background (two radial gradients in the frontend and database colours at 12–14% opacity), and a glow on emphasis edges only (a drop shadow with no offset and a 6px blur, in the `arrow-emphasis` colour).
- `blueprint`: classic tokens, a 32px grid of 1px lines in the `grid` colour on the page background, corner radius 0, no shadow or glow.
- `editorial`: the `page` token is 181611 in dark and f2eee5 in light, serif title and card titles, corner radius 4, no glow.

## Shared SVG parts

In this section, a token name stands for the colour of that token.

- Markers in `defs`: an arrowhead with the ID `arrow` in `arrow`, one with the ID `arrow-emphasis` in `arrow-emphasis`, and one for security in `security-stroke`. Size 8×8, with `orient` set to `auto-start-reverse`.
- Node: a `g` with class `node`, `data-id` set to the node ID, and `tabindex` set to 0. It holds two rects of the same size. The first is filled with `mask`, so that edges under it are hidden. The second has the fill and the stroke of the node's type, at 1.5px. Label: 13px, weight 600, `text`, centred. Sublabel: 11px, `text-muted`, under the label. `tag`: a 10px monospace chip in the top-right corner, in the stroke colour of the type.
- Default node size: 160×60 (architecture), 150×56 (workflow, dataflow, lifecycle). A node with a product chip needs a height of 80. Use `size`, `width`, or `height` from the JSON when present.
- Edge: one `path` with no fill and the matching marker at its end. It has class `edge` and its variant as a second class, and `data-from` and `data-to` set to the IDs of its two nodes.
  - `default`: `arrow`, 1.5px.
  - `emphasis`: `arrow-emphasis`, 2px.
  - `security`: `security-stroke`, 1.5px.
  - `dashed`: `arrow`, 1.5px, dashes of 6 with gaps of 4.
  - Sequence `return`: `text-muted`, 1.25px, dashes of 4 with gaps of 4.
  - Workflow `role`: `main` uses emphasis unless a variant is set; `error` uses security; `async` and `return` use dashed.
- Edge label: a `g` with class `edge-label` and the same `data-from` and `data-to` as its edge. It holds a rect filled with `mask`, with 4px horizontal padding and radius 3, and then 11px text in `text-muted`. Width estimate: 6.5px × characters + 13px (CJK characters count twice). Put the label at the middle of the longest segment, or at `labelAt`, shifted by `labelDx`/`labelDy`, or on segment `labelSegment`.
- Boundary or frame: a rect filled with `lane-fill`, with a `lane-stroke` outline in dashes of 4 with gaps of 4, radius 12 (0 for blueprint), and its label at the top left in 11px uppercase `text-muted`. A `security-group` uses `security-stroke` for the outline and the label.

## Routing

- Use orthogonal paths (horizontal and vertical segments only) unless `route` is `straight`.
- Ports start at side midpoints. When the JSON gives `fromSide`/`toSide`, the first and last segment must leave and enter perpendicular to that side. Otherwise pick the sides that face each other.
- When several edges use one side of a node, spread their ports evenly along that side and keep 16px from each corner.
- Honour `via` points, `channelX`, `channelY`, and the named `route` values: `bottom-channel` runs under the rows, `top-channel` and `up-channel` above them, `outside-right` and `right-channel` beyond the last column, `return-left` and `left-channel` back on the left, `drop` straight down, and `vertical-channel` in the gap between stages.
- Every segment at least 8px; every interior segment at least 16px. Round corners with radius 6 (0 for blueprint).
- Draw edges before nodes, so a node hides any line under it. An edge must still never pass through an unrelated node.

## Layout by type

### Architecture

- When `layout.mode` is `grid`, place component `row`/`col` at `origin + col × (cellW + gapX)`, `origin + row × (cellH + gapY)`. Otherwise use `pos` (top-left) and `size`.
- A boundary wraps the bounding box of its `wraps` IDs plus `pad` (default 24) and leaves room for its label above the members.
- Use `meta.viewBox` when present; otherwise fit all shapes plus 40px margin and the legend.

### Workflow

- Lanes are horizontal bands, top to bottom in array order, label on the left in a 120px gutter. Lanes with the `exception` variant use the security stroke for the label.
- Columns are equal width. A node sits in lane `lane`, column `col`, centred, moved by `yOffset`.
- Phases are headers above the lanes, from column `fromCol` to column `toCol`. Groups are dashed frames in one lane, from column `fromCol` to column `toCol`.
- Draw `mainPath` edges as emphasis and keep that path monotonic left to right.

### Sequence

- Participants are boxes in one top row, in array order. When `meta.column_fit` is `spread`, spread them across the full width; otherwise use a 108px gap and 86px boxes.
- Each participant has a dashed lifeline in `lane-stroke` down to the last message plus 40px.
- Each message is a horizontal arrow at its `y` from the `from` lifeline to the `to` lifeline, label above the line. A self-message is a 30px loop to the right.
- Activations are 10px-wide rects on the lifeline from `from` to `to` (y values), coloured by `type` or the participant type.
- Segments are full-width bands from `from` to `to` (y values) with their label at the left.

### Dataflow

- Stages are columns in array order, with the stage label as a header. Rows go top to bottom. A node sits at its `stage` and `row`, moved by `yOffset`.
- Put the flow `label` on the line and `classification` as a small monospace chip next to it.

### Lifecycle

- Lanes are horizontal bands. A state sits in its `lane` and `col`. Phase columns 0 to 4 hold the main rail; event and outcome columns 0 to 2 sit under the later phases.
- `start` is a filled circle with its label beside it. `decision` is a diamond. `success` and terminal states have a double border. Other states are rounded rects (pill radius for `waiting`).
- `step` is a small number badge at the top left of the state.
- A recoverable `failure` must show its transition back to the active state.

### Pillars

- Roof: a wide trapezoid across the top, narrower at its top edge. Write the roof `label` (and `sublabel`) centred inside it.
- Pillars: 3–6 equal columns under the roof. Each has a capital with the label and sublabel (the system of record), a shaft with the `items` as a list, and a plinth with the `tag`. Leave the plinth out when there is no `tag`.
- Foundation: one bar per foundation entry across the full width, under the pillars.
- Draw no relationships.

## Brands

A node with `brand` gets a small text chip with the product name under its sublabel. Never draw, trace, or link to a logo image. When `meta.node_style` is `logo`, use the same box and chip. See `references/brand-marks.md`.

## Legend

Unless `meta.legend.mode` is `hidden`, draw a legend row at the bottom of the diagram. `auto` (the default) lists only the types and line styles that are present. `all` lists every key in the type's legend table in `schemas/schema-guide.md`. A line style without a key in that table gets a short label of your own, such as "Main path". When `meta.legend.entries` has a key, use its `label`, and leave the key out when its `visible` is false. Without a `label`, name a type by what it stands for in this diagram, such as "Payments", not by its key, such as "backend".

## Cards

Under the diagram, draw one card for each entry in `cards`, in a responsive grid: as many equal columns of at least 260px as the width allows. A card has a coloured dot, its title, and its items as a list. Its background is `panel` and its border is `panel-border`.

## Motion

When `meta.animation` is `trace`, give the main-path edges one more class, `trace`, and animate their dash offset with CSS so that a dash runs along them, for a finite number of loops (for example 3). The main path is `mainPath` in a workflow, the messages in order in a sequence, the main rail in a lifecycle, and the `emphasis` edges in the other types. Show the dashes only while the animation runs, so that the still frame has complete lines. There is no motion when the reader's system asks for reduced motion, in print, or while `data-motion` is `off`.

## Desktop fit

The page must fit a desktop screen without scrolling. At 1440×900, 1600×1000, and 1920×1080, the scroll width and height of the document must not be larger than the inner width and height of the window. Give the `svg` its full available width, an automatic height, and a maximum height equal to the window height minus the header, the cards, and the spacing. Fix overflow by removing redundant content or compacting spacing, not by hiding overflow, clipping, adding an inner scroller, or shrinking text. Narrow screens may scroll.

## Page behaviour

Write one short script that does what this section says and nothing more. Leave out the parts that the diagram does not use. It must work when the file is opened from a disk, without a connection.

### When the page opens

Set `data-theme` to `light` when the reader's system prefers a light colour scheme, and to `dark` otherwise.

### When the reader uses the toolbar

Find the button that was clicked and act on its `data-action`:

- `theme`: switch `data-theme` between `dark` and `light`. Leave `data-preset` as it is.
- `motion`: switch `data-motion` on the `html` element between `off` and empty.
- `view`: when `data-view` is empty, show everything at full opacity and empty the status line. Otherwise find that view in the script's own copy of `meta.views`. Dim each node that is not in the view's `focus` list to an opacity of 0.2. Dim each edge and its label to 0.15 unless both of its nodes are in the list. Show the view's `note` in the status line.
- `svg` and `png`: save the diagram, as described next.

### Saving the diagram

A saved file must look the same as the diagram on the page, although it has no page around it. For both formats, start with this copy:

1. Copy the whole `svg` element.
2. Give the copy a fixed size: the width and height of its `viewBox`, as attributes and as inline styles, with a minimum height of 0 and no maximum height. Without this, the page's own layout rules shrink the saved picture.
3. Set `data-theme` and `data-preset` on the copy to the values that the `html` element has now. For PNG, also set `data-motion` to `off`, so that the picture has complete lines. For SVG, do that only when motion is off on the page.
4. Read the current value of every colour token from the `html` element and set each one as an inline style on the copy.
5. Set the copy's background to the `page` colour, also as an inline style.
6. Add a `style` element as the first child of the copy, made in the SVG namespace, with every rule of the page's style sheet.
7. Turn the copy into text with the browser's XML serializer. It adds the namespace itself, so do not add one.

For SVG, save that text. For PNG, load the text into an image as a URL-encoded data address, not as a blob address. When the image has loaded, draw it on a canvas at twice the size of the `viewBox`, and save the canvas.

Name both files after the page title. Drop apostrophes, keep the letters and digits of every language, and join the words with hyphens. For example, "Order to cash: 2026/07 (v2)" becomes `Order-to-cash-2026-07-v2`. When the title has no letters or digits, use `diagram`.

To save a file, put the data in a blob with the right type and make a temporary link to it that carries the file name. Click the link from the script, and release the blob's address one second later.
