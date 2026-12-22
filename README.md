# Business Diagram plugin

This plugin teaches Claude to produce a validated business or software diagram. The plugin is instructions and data only: the skill, its reference documents, the JSON schemas, and small examples live in `skills/business-diagram/`.

Published diagrams and docs: https://diagram.mosofin.com

Claude writes each diagram as one self-contained HTML file by following the skill's instructions. The plugin downloads nothing, installs nothing, runs no program, and sends nothing. `skills/business-diagram/README.md` gives the details.

## What is here

- `.claude-plugin/plugin.json` is the plugin manifest. The skill is found in the default `skills/` folder.
- `skills/business-diagram/` is the skill: `SKILL.md`, `schemas/`, `references/`, and small JSON examples. It holds no program.
