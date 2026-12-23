# Business Diagram skill

This folder teaches Claude to turn a description of a business or software system into a validated, interactive HTML diagram: architecture, workflow, sequence, data flow, lifecycle, or operating pillars. It contains instructions and data only: the skill itself, its reference documents, the JSON schemas, and small JSON examples. It has no programs and connects to nothing.

## What this skill runs, reads, and sends

- **Runs:** nothing, and it adds no software. Claude writes the JSON specification and the HTML file itself, and checks them by following `references/delivery-contract.md`.
- **Reads:** the files in this folder, and the brief or files the user points Claude to. It needs no sign-in and no account.
- **Sends:** nothing.
- **Generated HTML:** one self-contained file with inline SVG, CSS, and a short script. It loads nothing from the network: no remote scripts, fonts, images, or analytics. Products are named in text; no logo is drawn or fetched.
