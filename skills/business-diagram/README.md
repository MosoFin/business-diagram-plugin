# Business Diagram skill

This folder teaches Claude to turn a description of a business or software system into a validated, interactive HTML diagram: architecture, workflow, sequence, data flow, lifecycle, or operating pillars. It contains instructions and data only: `SKILL.md`, the reference documents, the JSON schemas, and small JSON examples. There is no program, hook, or MCP server in this plugin.

Docs: https://diagram.mosofin.com

## What this skill downloads, runs, reads, and sends

- **Downloads:** nothing.
- **Runs:** nothing. Claude writes the JSON specification and the HTML file itself, and checks them by following `references/delivery-contract.md`.
- **Reads:** the files in this folder, and the brief or files the user points Claude to. It asks for no credentials, tokens, or accounts.
- **Sends:** nothing.
- **Generated HTML:** one self-contained file with inline SVG and CSS, and no script. It loads nothing from the network: no remote stylesheets, fonts, images, libraries, or analytics. Products are named in text; no logo is drawn or fetched.
