# Business Diagram plugin

This plugin teaches Claude to produce a validated business or software diagram. The plugin is instructions and data only: the skill, its reference documents, the JSON schemas, and small examples live in `skills/business-diagram/`.

Published diagrams and docs: https://diagram.mosofin.com

Source project: https://github.com/MosoFin/mosofin-diagram

Claude writes each diagram as one self-contained HTML file by following the skill's instructions. The plugin contains no programs, needs no network access, and sends nothing. The skill's folder gives the details.

## What is here

- `.claude-plugin/` holds the plugin manifest.
- `skills/business-diagram/` is the skill: its instructions, `schemas/`, `references/`, and small JSON examples.
