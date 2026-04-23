# Excalidraw Skill for Claude Code — Jack Vidal Edition

Turn text descriptions into professional diagrams on a live Excalidraw canvas. Your AI agent draws, screenshots its own work, and iterates until it looks right — with first-class **Hebrew / RTL support** and **dark-mode-only** defaults.

## What's different in this edition

- 🇮🇱 **Hebrew / RTL recipe** — a working two-pass "measure-then-reposition" technique that gets Hebrew text right-aligned despite Excalidraw MCP silently stripping `textAlign`, `containerId`, and `autoResize: false`.
- 🌙 **Dark-mode-only** — every diagram starts on a dark panel (`#0f172a`) with bright strokes and light text. No light variations unless you explicitly ask.
- 📐 **Precise positional math** — documented x/y offsets for 3-column card layouts so your diagrams look the same every time.
- ✅ Everything from the original skill — 10 visual techniques, quality checklist, screenshot-iterate loop, Mermaid conversion.

## What you get

- **10 visual techniques** — glow effects, color-coded zones, bound arrows, decision nodes, font hierarchy, semantic colors, and more
- **Self-correcting diagrams** — the agent sees its own canvas via screenshots and fixes issues automatically
- **Layout best practices** — spacing rules, arrow routing, zone labels that actually work
- **Quality checklist** — catches truncation, overlap, bad arrows, and missing RLM markers before you export
- **Multiple exports** — PNG, SVG, .excalidraw (re-editable), or shareable URL

## Prerequisites

You need the Excalidraw MCP server installed and running.

### 1. Clone and build the MCP server

```bash
git clone https://github.com/yctimlin/mcp_excalidraw && cd mcp_excalidraw
npm ci && npm run build
```

### 2. Add to Claude Code

```bash
claude mcp add excalidraw -s user \
  -e EXPRESS_SERVER_URL=http://localhost:3000 \
  -- node /absolute/path/to/mcp_excalidraw/dist/index.js
```

Replace `/absolute/path/to/` with wherever you cloned the repo.

### 3. Start the canvas

```bash
cd /path/to/mcp_excalidraw
PORT=3000 npm run canvas
```

Open `http://localhost:3000` in your browser to see the live canvas.

## Install the skill

### Option A — Global (works in every project)

Copy `.claude/skills/excalidraw/SKILL.md` into `~/.claude/skills/excalidraw/`:

```bash
mkdir -p ~/.claude/skills/excalidraw
curl -L https://raw.githubusercontent.com/jackvidal/excalidraw-skill/main/.claude/skills/excalidraw/SKILL.md \
  -o ~/.claude/skills/excalidraw/SKILL.md
```

### Option B — Per-project

Clone this repo into your project or copy the `.claude/skills/excalidraw/SKILL.md` file into your project's `.claude/skills/excalidraw/` folder.

## Try it

Once the MCP server is running and the skill is installed:

- "Draw an architecture diagram for a web app with a load balancer, two servers, and a database"
- "Create a flowchart showing user authentication with success and failure paths"
- "Make a comparison diagram: Chat vs Cowork vs Claude Code — dark mode, and a Hebrew version too"

## Hebrew / RTL example

The Hebrew section of the skill documents the exact recipe — create all text elements with an RLM prefix (`‏`) and dots on the right, then `query_elements` to get the auto-resized widths, then `import_scene` a corrected `.excalidraw` file with right-aligned x positions computed as `cardRightEdge − padding − measuredWidth`.

The result: bullet text hugs the right edge of each card, section headers sit at the right, and multi-line blocks read naturally RTL — all without any `textAlign` support from the MCP.

## Visual techniques included

| # | Technique | What it does |
|---|-----------|-------------|
| 1 | Layered Glow | Stacked rectangles at decreasing opacity for depth |
| 2 | Color-Coded Zones | Background rectangles grouping related elements |
| 3 | Bound Arrows | Arrows that snap to shapes and auto-route |
| 4 | Line Style Meaning | Solid = sync, dashed = async, dotted = optional |
| 5 | Diamond Decisions | Flowchart branching with Yes/No paths |
| 6 | Mixed Shapes | Ellipse = actor, rectangle = service, diamond = decision |
| 7 | Numbered Badges | Solid filled circles with step numbers |
| 8 | Emoji Icons | Scannable icons inside labels |
| 9 | Mermaid Conversion | Convert Mermaid syntax to editable Excalidraw |
| 10 | Screenshot Loop | Agent sees and fixes its own work |

## Known limitations (documented in the skill)

- **`textAlign` / `verticalAlign` / `autoResize: false` / `containerId`** — all silently stripped by the MCP sync. The skill works around this via manual x-positioning.
- **Z-order** — no API; the skill uses insertion order in `batch_create_elements`.
- **Images, freedraw, raw SVGs** — workarounds documented (drag into the browser).

## Credits

- **Original skill** — [robonuggets/excalidraw-skill](https://github.com/robonuggets/excalidraw-skill) (MIT)
- **MCP server** — [yctimlin/mcp_excalidraw](https://github.com/yctimlin/mcp_excalidraw) (MIT)
- **This edition** — [Jack Vidal](https://github.com/jackvidal) — Hebrew/RTL support, dark-mode defaults, measure-then-reposition recipe

## License

MIT — see [LICENSE](LICENSE).
