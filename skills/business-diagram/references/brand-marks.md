# Brands

Use a brand only when a real product, provider, or service identity helps the
reader. The semantic `type` still explains what the node does; `brand` says
whose product it is.

## How a brand is drawn

This skill draws no logos and loads no images. A node with `brand` gets a small
text chip with the product name under its sublabel, in the node's semantic
colour. `meta.node_style: "logo"` draws the same box and chip.

- Never draw, trace, or copy a vendor logo.
- Never link to a logo or icon on the internet, and never fetch a site icon.
- Never put a URL in `brand`.

## Decision path

1. Set `brand` only when the node names that real product, for example
   `"brand": "stripe"` on a node labelled "Stripe". Use a short lowercase ID.
2. Keep the product name in the label or sublabel, so the node reads correctly
   without the chip.
3. Never infer a brand from a vague role such as "database" or "bank".
4. A node with no product (a supplier, warehouse, controller, legal entity, or
   truth rule) has no `brand`. Omit `icon`; this skill draws no pictograms.
