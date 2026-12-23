# Delivery contract

This skill has no validator program. You do the checks yourself, in this order, and you report them truthfully. A check you did not do is not a pass.

## 1. Specification checks

Do these on the JSON candidate after every edit, and again before you write HTML.

- **Shape.** `schema_version` is `1`. `diagram_type` matches the schema you read. Every required field is present. No field is outside the schema (the schemas set `additionalProperties: false`). Every enum value is in its list.
- **IDs.** Every `id` matches `^[a-zA-Z][a-zA-Z0-9_-]*$` and is unique in its collection. Authored relationship IDs are unique.
- **References.** Every `from`, `to`, `lane`, `participant`, `wraps`, `mainPath`, and `views[].focus` value names an existing ID. `views` has at most five entries.
- **Size.** At most 12 primary nodes. Pillars: 3–6 pillars, at most five items each, no relationships.
- **Quality profile.** `meta.quality_profile` is spelled exactly and is `"showcase"` unless the user asked for `standard`.
- **Truth.** The finance or business contract applies when step 0 routed there: one source of truth per fact, no invented amounts, `connected` is not a tie-out. Under `deployment-ownership`, every non-external component has an owner `tag` and one region, every database is in a security group, and every boundary-crossing connection names its mechanism in `label`.

## 2. Geometry checks

Do these on the coordinates you write into the SVG.

1. No two nodes overlap, and every shape is inside the viewBox.
2. No edge passes through an unrelated node.
3. Each edge leaves and enters perpendicular to its side.
4. No two unrelated edges share a corridor for 8px or more. Segments are at least 8px; interior segments at least 16px.
5. Every relationship label fits its clear gap (label width ≈ 6.5px × characters + 13px, plus 8px), and no label covers a node, another label, or another route.
6. The main path reads in one direction.

Repair in that order. Change only the subject of a failed check, then check again.

## 3. File checks

Search the HTML text and confirm:

- No `src=` or `href=` points to `http:` or `https:` (a link the user supplied in a card is the only exception), no `@import`, no `url(http`, no `fetch(`, no `XMLHttpRequest`, no `WebSocket`, no `sendBeacon`.
- No literal colour on an SVG element; colours come from `var(--…)`.
- `<title>` and the SVG `<title>`/`<desc>` are present.
- Every label in the JSON is written in the diagram: nodes, relationships, boundaries, lanes, stages, phases, segments, and the pillars' roof and foundation.

## 4. Visual review

If the environment already has a browser or screenshot tool, open the file and check both themes, the default view, line crossings, label masks, node and card fit, and that the page fits at 1440×900, 1600×1000, and 1920×1080 without scrolling (`scrollWidth <= innerWidth`, `scrollHeight <= innerHeight`). If the tool can click, use each toolbar button once and check that both saved files open. Never add a browser or other software for this.

Report exactly one status:

- `visual_review: passed` — only after you looked at the rendered page.
- `visual_review: skipped (no viewer available)` — when you could not look.
- `visual_review: failed` — with the visible defect.

Use at most two focused correction rounds. If a visual fix changes the specification, do section 1 again.

## Handoff receipt

Return:

```text
diagram_type: architecture|workflow|sequence|dataflow|lifecycle|pillars
output: /absolute/path/to/file.html
specification_checks: passed|failed (list)
geometry_checks: passed|failed (list)
file_checks: passed|failed (list)
visual_review: passed|skipped (no viewer available)|failed
correction_rounds: 0|1|2
```
