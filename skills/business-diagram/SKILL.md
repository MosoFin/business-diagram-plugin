---
name: business-diagram
description: Turn how a business actually runs into a validated, explorable diagram — the whole operating stack (supply chain, CRM, commerce, inventory, fulfilment, payments, spend, payroll, bank, books, data), which system owns each part, and where work changes hands. Creates architecture, workflow, sequence, data-flow, lifecycle, and pillar (operating-model-on-a-page) diagrams as standalone HTML with inline SVG, dark/light themes, optional trace motion, and SVG/PNG download; also converts pasted Mermaid. Use when the user asks to map, outline, or understand their business or its software stack; for finance questions (ledger, close, revenue walk, payout rec, AR, cash, QuickBooks, Stripe, Shopify); or for software systems (infrastructure, cloud topology, API call chains, data pipelines, ETL, state machines). Claude writes the HTML itself from this skill; nothing is downloaded, installed, or run.
license: MIT
metadata:
  version: "1.2"
  author: MosoFin
  homepage: https://diagram.mosofin.com
  upstream: https://github.com/MosoFin/mosofin-diagram
  based_on: Cocoon-AI/architecture-diagram-generator (MIT, v1.0)
---

# Mosofin

Create a self-contained, interactive HTML diagram from a small typed JSON specification. Static output is the default when no scenario matches. When a row in `references/scenario-visuals.md` matches the question, use that row's preset, logo or box, and motion.

This skill holds the authoring instructions, schemas, references, and examples. It has no program. You (Claude) write the JSON specification, check it against the rules in this skill, and then write the HTML file yourself by following `references/html-rendering.md`. `schemas/`, `examples/`, and `references/` paths are relative to this skill directory.

Hard rules for this skill:

- Do not download, clone, install, or run any package or program to make a diagram. Do not run `npx`, `npm`, `pip`, `git clone`, `curl`, or a similar command for this skill.
- The HTML must be self-contained. It must not load anything from the network: no `<script src>`, no `<link>` to fonts or CSS, no remote `<img>`, no `fetch`, no web fonts, no analytics. Use system fonts and inline SVG only.
- Do not send the specification, the diagram, or the user's data to any service.

## Fast authoring path

Use this bounded path for ordinary generation. Do not read the optional Viewer Runtime reference unless the user asks about those features.

0. Business or finance mapping: if the user is mapping **how a business runs** (its software stack, supply chain, CRM, fulfilment, teams, handoffs, or several of these together), read `references/business-onboarding.md` and load or create workspace `BUSINESS-BRIEF.md`. If the question is specifically financial and must tie out (ledger, close, revenue walk, payout rec, AR, cash to a date, tax), read `references/finance-onboarding.md` and use `FINANCE-BRIEF.md` instead — that contract is stricter and stays authoritative for numbers. A whole-business map that merely contains a ledger uses the business contract. Then continue at step 1 with the routed diagram type. Diagrams of a purely software system skip this step. The example briefs in `examples/business-brief.md` and `examples/finance-brief.md` are field shape only, not facts and not renderer input.
1. Before choosing a type or writing JSON, read `references/scenario-visuals.md` and match the question to one row. That row picks the diagram type and the visual treatment, ahead of authoring. If nothing matches, choose `architecture`, `workflow`, `sequence`, `dataflow`, `lifecycle`, or `pillars` from the question. For a business or finance brief, use that contract's intent table, then the same scenario row.
2. Read one matching schema in `schemas/`, `schemas/common.schema.json`, and one **comprehensive** JSON example in `examples/` for that type — prefer the richest upstream-style specs such as `business-operating-map.architecture.json`, `production-deployment.architecture.json`, `agent-tool-call.workflow.json`, `product-analytics.dataflow.json`, `cache-miss-request.sequence.json`, `agent-run.lifecycle.json`, `northline-operating-pillars.pillars.json`, `maka-architecture.architecture.json`, or `rag-pipeline.architecture.json`. Do **not** imitate a tiny 3–4 node toy. Read only those files. Fresh authorship means new stable IDs, domain wording, and layout; use the example for field shape and density, not facts. Example `meta.output` paths are file names only: write the HTML where the user asks, or in the current working directory, and never into this skill directory. When a node names a real product, read `references/brand-marks.md`.
3. Artifact first: the next tool action must write the candidate. Do not plan exact coordinates in prose. Start with one clear main path, short side branches, sparse labels, and at most 12 primary nodes. Set `meta.quality_profile` to `"showcase"` unless the user explicitly requests a dense `standard` map. Start with plain orthogonal routes and centred labels. Do not add `via`, `channelX`, `channelY`, or `labelAt` before a check calls for one; apply at most one geometry control per repair.
4. Check the candidate after every edit and immediately before you write HTML. Use the checklist in `references/delivery-contract.md`: schema shape, unique IDs, every reference resolves, at most 12 primary nodes, and the finance or business contract when it applies. Report each failed check and fix only that subject. A candidate that passes is frozen: do not edit it afterward without checking again.
5. Write the HTML by following `references/html-rendering.md`, then run the geometry and visual checks in `references/delivery-contract.md`. If a check fails, change only the subject of that failure and check again. If two consecutive rounds do not reduce the number of failed checks, stop and report the open failures truthfully. Never describe a failed check as a pass.

Pillars note: no relationships, 3–6 pillars, one system of record per pillar. The roof is the business in one sentence, items are facts a system owns (never tasks or amounts), the tag is the one-phrase truth claim, and the foundation names the entity and truth rules.

Lifecycle note: phase columns `0..4` occupy the main rail; event/outcome columns `0..2` align beneath later phases. A recoverable state uses `type: "failure"` plus a real transition back to the active state.

## Type router

| Type | Use for |
|---|---|
| `architecture` | Components, services, cloud/security boundaries, infrastructure |
| `workflow` | Processes, approval gates, tool calls, runbooks, CI/CD |
| `sequence` | API call chains, request lifecycles, async traces, returns |
| `dataflow` | Pipelines, ETL/ELT, lineage, governance, consumers |
| `lifecycle` | State/status transitions, retries, waiting and terminal states |
| `pillars` | The operating model on one page: shared goal, one pillar per domain with its system of record, the foundation it stands on |

When the question is ambiguous, ask the user one short question about what the reader must learn, then choose. Scenario examples are structural references, not facts to copy. Finance mapping chooses the type from `references/finance-onboarding.md` first.

## Mermaid input

Read Mermaid for topology and meaning, then author fresh Mosofin JSON; do not mechanically copy Mermaid styling. Do not load a Mermaid library.

- `flowchart` / `graph` → `workflow`, or `architecture` for a component map.
- `sequenceDiagram` → `sequence`; participants become semantic participants and arrows become messages.
- `stateDiagram` → `lifecycle`; states and transitions retain meaning, not Mermaid style.

## Authoring invariants

- One obvious main path; side branches leave the nearest main-path node. Remove low-value edges before adding routing controls.
- Omit `meta.visual_preset` by default so every diagram opens in `classic`, regardless of whether its resolved color mode is light or dark. Color mode and visual preset are independent: switching Light / Dark must preserve the current preset. Set `signal-flow` or `blueprint` when the matched row in `references/scenario-visuals.md` names it, or when the user explicitly requests that visual style. Set `editorial` only when the user explicitly requests publication or launch-note styling; no shipped example uses it. `meta.node_style` may record `"logo"` when that row says logo; this skill draws such nodes as boxes with a product-name chip (see `references/brand-marks.md`).
- Omit `meta.subtitle` by default. Never invent a subtitle that restates the title, nodes, or cards; include one short supporting line only when the user explicitly asks for it.
- Treat the standalone desktop viewer as a first-screen artifact by default, not a shallow strip. Generate one responsive artifact for laptops and external displays—never device-specific HTML or alternate topology. The viewer may adapt only the outer reading width from the live viewport height; it must preserve the authored SVG/viewBox, proportions, semantic geometry, and normal document flow. On a wide or tall desktop, use enough authored vertical rhythm that the diagram panel and its necessary conclusion cards occupy the screen as a balanced whole; runtime scaling cannot repair an over-compressed Y layout or an undersized explicit `meta.viewBox`. Before handoff, open the real HTML at 1440×900, 1600×1000, and 1920×1080; additionally check 2048×1320 whenever the composition is intended for a large desktop display. Require `document.documentElement.scrollWidth <= window.innerWidth` and `scrollHeight <= window.innerHeight` at every checked size, while visually checking that the diagram remains comfortably readable and vertically balanced at the largest checked viewport. Repair overflow by removing only genuinely redundant content or compacting spacing before shrinking nodes, labels, or the main panel. If the largest viewport still has a conspicuous empty lower band at the viewer's width cap, redistribute authored Y positions and increase the viewBox height proportionally; do not add filler copy or decorative cards. Never counterfeit a pass with `overflow: hidden`, clipped content, an internal diagram scroller, stretched SVG height, or smaller typography. Narrow/mobile layouts may scroll vertically when containment requires it.
- Omit `meta.legend` for the truthful `auto` default. When needed, use only `mode: auto|all|hidden` and renderer-supported `entries.<kind>.label|visible`; labels never change semantics.
- Choose one primary authored language from an explicit user choice; otherwise follow the request or conversation's dominant language. `meta.locale` controls only renderer-owned Viewer UI and accepts `"en"` only. For any other requested language, omit `meta.locale`, write all reader-facing text, including the viewer buttons, in that language, and set `<html lang>` to match. The renderer never translates authored content. See `references/authoring-contract.md` for details.
- Preserve exact product names, code identifiers, commands, protocols, API paths, and environment names. They may remain English inside localized copy, but never justify leaving the surrounding explanatory prose in another language.
- Brand identity is optional and explicit. Put a short lowercase product ID in `brand` when the node names that real product. It is drawn as text, never as a logo, and nothing is fetched. Never infer a brand from a vague role such as "database", and never let a badge replace the semantic `type`, label, or relationship facts.
- Omit `icon`. This skill draws no pictograms. Keep the role in the semantic `type` and the product name in the sublabel.
- For sequence diagrams, omit `meta.column_fit` for the stable `fixed` layout. Set it to `"spread"` when a wide viewBox would otherwise leave unused horizontal space or when meaningful participant labels do not fit the fixed boxes; do not shorten semantic labels before trying `spread`.
- Component types are `frontend`, `backend`, `database`, `cloud`, `security`, `messagebus`, and `external`; variants are `default`, `emphasis`, `security`, and `dashed`.
- Relationship labels are semantic data. When one collides, move the label, adjust the route or spacing, then shorten the wording while preserving meaning. Only delete a label when both endpoints fully imply the relationship and it contains no protocol, action, direction, synchronous/asynchronous behavior, or cross-boundary mechanism; explain why the deleted label is redundant. Never delete a meaningful label merely to pass a check.
- Omit `meta.engineering_profile` by default. Region, cluster, and security boundary wording do not by themselves enable it. Enable `deployment-ownership` only when the user explicitly asks for a production deployment topology, ownership handoff, or fail-closed deployment review and the source facts are known. Once enabled, must not remove the engineering profile merely to pass a check; repair the facts or report the failed checks truthfully.
- Spacing means clear gap, not center distance. For a relationship label, clear gap must exceed its measured mask width; use the label-preserving repair order before considering deletion.
- Automatic routes own their endpoint sides. A side is a direction contract: the first and final segment must leave/enter perpendicular to that side.
- When several relationships share one side of a node, spread their ports evenly along that side with a 16px corner gutter. Keep every route segment at least 8px long and every interior segment at least 16px long.
- Never accept an edge crossing an unrelated opaque node, an ambiguous shared corridor, or a relationship label masking another route.

Read `references/authoring-contract.md` only when you need field enums, spacing math, geometry repair rules, repository evidence, or mode-specific placement.

## Delivery

Write one `.html` file. Follow `references/html-rendering.md` for the page skeleton, the colour tokens for each preset and theme, the shape of each diagram type, routing, labels, cards, and the small inline script. Then follow `references/delivery-contract.md` for the checks and the handoff receipt.

To see the result, use a browser or screenshot tool only if the environment already has one. Do not install a browser or a package to do this. If you cannot see the page, report `visual_review: skipped`.

Open the file for the user only when they ask, with the operating system's own opener.

## Optional viewer capabilities

The HTML you write includes a light/dark switch, guided views from `meta.views`, and SVG and PNG downloads. Set `meta.animation` to `"trace"` when the matched scenario row says trace; otherwise omit it. `meta.views` is optional and should contain at most five curated chapters.

Read `references/viewer-runtime.md` only when the user asks about motion, guided views, export, or another reader feature.

## Output

Return the HTML path, diagram type, the checklist summary, and a truthful visual-review status. Do not claim a check you did not do.
