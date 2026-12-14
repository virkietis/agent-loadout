---
name: ui-variants
description: Builds disposable tabbed HTML variants of a screen or component, one variant per design axis, so the user can see which design priority feels right. Use when the user points at part of the app (named, or an annotated screenshot) and wants design alternatives, or wants to refine or merge variants from an earlier round.
---

# UI Variants

A fast, rough design-exploration tool. Output is disposable HTML, not production code. Speed and low token use matter more than polish.

## Input

The user points at a target: a screen, panel, component or navigation element, by name or with an annotated screenshot. In a screenshot, arrows, circles and marks are pointers to the area of interest, not part of the design: do not reproduce them. The user may add the change they want, or just ask for alternatives.

If the target is clear enough to start, start. Ask a question only when the target truly cannot be identified, and ask just one.

## Modes

- **Grounded (default):** read the design markdown document, plus the code of the target and the files it directly uses. Do not explore the rest of the app. Reuse the app's colours, tokens, typography, spacing and components, so variants look like they belong in the app.
- **Fresh (only if the user asks for it):** ignore the existing code and design from the description and screenshots only.
- **Fallback:** if grounded mode finds no design document and no usable code, switch to a neutral look (grays, one accent colour, system font stack) and say so in one line.

## Design axes

Each variant takes exactly ONE axis and pushes it hard as the top priority. Everything else stays reasonable.

1. Hierarchy and emphasis: what dominates; what gets colour, weight or size; what recedes.
2. Density: compact against airy.
3. Structure: list, grid, cards, table, grouping, ordering.
4. Orientation: vertical, horizontal, side by side.
5. Action: where the primary action sits and how visible it is.
6. Visual style: flat, layered, bordered; how surfaces and separation are drawn.
7. Information shown: which fields are visible, collapsed or removed.
8. Interaction model: hover reveal, expand in place, inline edit, detail panel.

Variants must genuinely diverge. If two variants end up looking alike, or differ only in colour or copy, replace one with a real alternative, or drop it and say so.

## Scope check (before round one)

Decide whether the target warrants all eight axes. A very simple component may not.

- All eight make sense: build all eight.
- Fewer would do: tell the user in one or two lines which axes you would skip and why, then wait for their go-ahead. Example: "This looks simple. I'd skip orientation and visual style. Want all eight anyway?"
- If the user asks for all eight, build all eight.

## Round one

One variant per chosen axis, in a single HTML file.

## Refinement rounds

The user says in plain words which tab they like, plus critiques and requirements. There is no command format. Build three new variants from that.

The new file has four tabs: the original first, then the three new variants. The original is a faithful copy of the chosen design, unchanged, including its mobile view, so old and new can be compared fairly.

The user may like parts of different variants and ask to merge them. Treat this as a normal request: take the named parts from each design, merge them into one coherent base, and build the three new variants around that merged result. In that case the first tab shows the merged base.

## Output file

- Folder: `temp-design/` at the repository root. Create it if missing.
- One self-contained HTML file per round (inline CSS and JS, no build step).
- File name: the design name plus the round number, verbose is fine. Example: `dashboard-items-panel-round-1.html`, then `dashboard-items-panel-round-2.html`.
- Never delete anything in `temp-design/`. The user cleans up manually and keeps old attempts as reference.

## Page structure (rigid, same every time)

- A tab bar fixed along the top. Each tab holds exactly one variant.
- Tab names describe the direction, such as "Dense", "Action first" or "Cards". Never "Variant A", "Option 2" or similar. In round one, the axis name is fine.
- On the right side of the tab bar: a Desktop / Mobile toggle. Desktop shows the variant in a frame 1280 pixels wide. Mobile shows the same variant in a frame 390 pixels wide. It is the same markup, not a separate layout.
- The variant fills the page below the tab bar.
- A small info panel in the bottom right corner, toggled by the user, collapsed by default. Content: the axis this variant focuses on, and one short sentence on what the user asked for. Nothing else.

## Content and interactivity

- Show the target inside a minimal mock of its surroundings (for example a panel inside a bare dashboard shell, with neighbouring blocks as plain grey boxes), so size and spacing are judged in context. A component floating alone on a blank page misleads.
- Data is mocked from how the component is used. It does not need to be realistic.
- Visual interactivity is required: collapsible panels open and close, buttons have hover, active and pressed states, tabs, toggles and dropdowns switch state, and animations and transitions are present where the design calls for them.
- Functionality is not required. A calculate button needs no calculation, only the look and feel of being clicked.

## Speed rules

- Do not open the file, screenshot it, or test it. No verification step. The user will report problems and fix details with you afterwards.
- Keep variants rough but real: enough to judge the design idea.
- Do not explain at length.

## Final message

After writing the file, reply briefly: the file path, then one line per tab saying what it pushes and what it costs. Always add one clickable link that opens the file in the browser: markdown, absolute path, forward slashes, no other links. Example: `[Open variants](file:///C:/repo/temp-design/dashboard-items-panel-round-1.html)`. Do not rank the variants or pick a favourite. If the user asks which one you would choose, answer with one reason rooted in how the component is used.
