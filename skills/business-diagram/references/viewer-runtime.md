# Viewer reference

Read this only when the user asks about a reader feature. The HTML you write
from `references/html-rendering.md` has these features, and nothing else:

- **Light / Dark.** Starts from the reader's system setting. Switching theme
  keeps the preset.
- **Guided views.** One button per `meta.views` entry, plus "All". A view dims
  every node and edge outside its `focus` list and shows its `note`. Views come
  only from the authored array; never infer a route, cause, or edge from them.
- **Motion.** With `meta.animation: "trace"`, a finite dash runs along the main
  path. A Motion button turns it off. Reduced-motion settings and print show
  the still frame, which is always complete.
- **Download SVG / PNG.** Both are made in the browser from the page itself,
  with the current theme, and named after the page title. Nothing is uploaded.

Do not add a hosted service, a storage surface, a remote library, telemetry, or
any feature that needs the network. If the user asks for a feature that is not
in this list, say so and offer the nearest one above.
