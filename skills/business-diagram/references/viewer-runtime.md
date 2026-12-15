# Viewer reference

Read this only when the user asks about a reader feature. The HTML you write
from `references/html-rendering.md` has these features, and nothing else. They
use HTML inputs and CSS only; the page has no script.

- **Light / Dark.** Opens dark; the Light switch changes the colour tokens.
  Switching theme keeps the preset.
- **Guided views.** One button per `meta.views` entry, plus "All". A view dims
  every node and edge outside its `focus` list and shows its `note`. Views come
  only from the authored array; never infer a route, cause, or edge from them.
- **Motion.** With `meta.animation: "trace"`, a finite dash runs along the main
  path. The Still switch turns it off. Reduced-motion settings and print show
  the still frame, which is always complete.
- **Saving a picture.** The reader uses the browser's own print or screenshot.
  The page has no download or export code.

Do not add a script, a hosted service, a storage surface, a remote library,
telemetry, or any feature that needs the network. If the user asks for a feature that is not
in this list, say so and offer the nearest one above.
