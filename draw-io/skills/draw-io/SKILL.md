---
name: draw-io
description: "draw.io MCP connector guide: choosing between Mermaid, draw.io XML and CSV, searching the shape library, applying ELK layout and libavoid routing, and reading or editing pages of local .drawio files. Use whenever the user asks to create, draw, generate, sketch or edit a diagram, flowchart, architecture or network diagram, org chart, sequence/class/ER diagram, mind map, gantt chart or similar, or mentions draw.io, drawio, .drawio files, or diagram export."
description_zh: "draw.io 使用指引：Mermaid/XML/CSV 选型、图形库搜索、ELK 布局与 libavoid 连线路由，以及本地 .drawio 文件的分页读写。"
description_en: "draw.io MCP guide: format selection, shape search, ELK layout and libavoid routing, and page-level access to local .drawio files."
version: 1.0.0
---

# draw.io 使用指引

This skill applies when the `drawio` MCP server is connected. It opens diagrams in the draw.io editor (a browser tab) and returns their URL, and can read or edit pages of local `.drawio` files. Prefer the MCP tools over hand-writing URLs or XML files on disk.

## 1. Tool selection strategy

| Task | Tool |
|------|------|
| Flowchart, sequence, class, state, ER, gantt, mind map, timeline, C4, architecture and other standard types | `open_drawio_mermaid` (default) |
| Custom styling, precise positioning, or stencil-based diagrams (cloud, network, P&ID, UI mockups, floor plans) | `open_drawio_xml` |
| Diagram generated from rows of tabular data (org charts, tree/flow layouts) | `open_drawio_csv` |
| Read the full generation reference for a format | `get_drawio_reference` |
| Find an industry/brand/pictorial icon and its exact style string | `search_shapes` |
| Inspect a multi-page local `.drawio` file | `list_pages`, then `get_page` |
| Replace one page of a local `.drawio` file | `set_page` |

- **Prefer Mermaid** for every standard diagram type: draw.io converts it to native, editable shapes and connectors and lays it out automatically, which is far more reliable than hand-positioning cells.
- **Use XML** when the diagram needs custom styling, exact coordinates, or shapes that Mermaid cannot express.
- Never call a tool that is not in this list.

## 2. Generation workflow

### Mermaid (default)

1. Before the **first Mermaid diagram in a conversation**, call `get_drawio_reference` with `format: "mermaid"` and follow it. The first non-directive line's keyword selects the diagram type; a misspelled keyword yields a blank diagram.
2. Call `open_drawio_mermaid` with the Mermaid source in `content`.
3. For flowcharts that are large or complex (roughly ≥ 20 nodes, ≥ 3 decision diamonds, any back/feedback edge, or ≥ 3 endpoints), set `postLayout: "elk"` for a cleaner layered layout. Flow direction follows the flowchart code (`TD`/`TB` vs `LR`/`RL`), so `direction` is not used here.

### draw.io XML

1. Write `mxGraphModel` XML and pass it as `content` to `open_drawio_xml`. Keep the skeleton `<mxGraphModel><root><mxCell id="0"/><mxCell id="1" parent="0"/></root></mxGraphModel>` and give every cell a unique id.
2. Call `get_drawio_reference` with `format: "xml"` only when the diagram needs layers, tags, metadata/placeholders, tables, cross-functional grids or dark-mode colors.
3. Before using an icon you are unsure about, look it up with `search_shapes` and use the returned style string as is — do not guess `mxgraph.*` names.

### CSV

Pass draw.io CSV import content to `open_drawio_csv` (header directives such as `# label:`, `# connect:`, `# layout:`), one row per shape. Use it for org charts and other diagrams derived from tabular data.

### Rules

- Match the language of every diagram label to the user's language.
- **Never** include XML comments (`<!-- -->`) in XML output.
- Escape `&`, `<`, `>` and `"` inside attribute values.
- Ask a short clarifying question only when the diagram type or scope is genuinely ambiguous; otherwise pick the most fitting format and proceed.

## 3. Layout and routing (XML)

- `postLayout: "elk"` — re-places the vertices and routes the edges. Set it for directional/hierarchical XML diagrams (process, state, decision trees, pipelines). Set `direction: "vertical"` (default) or `"horizontal"` to control flow.
- `routing: "libavoid"` — keeps the vertex positions and reroutes connectors around shapes. Set it for hand-placed diagrams (architecture, network, deployment, UML, floor plans) whose edges would otherwise cross boxes.
- Treat the two as alternatives: **never set both** (`elk` already routes its own edges).

## 4. Local `.drawio` files (pages)

Paths must end in `.drawio` or `.xml`.

1. `list_pages` with `path` — returns each page's `index`, `id`, `name` and approximate size. Do this first on large multi-page files so only the needed page is loaded.
2. `get_page` with `path` and `page` (zero-based index, exact name, or id) — returns that page's `mxGraphModel` XML.
3. `set_page` with `path`, `page` and `content` (a single `<mxGraphModel>` element, no `<diagram>` tags) — replaces only that page.

**`set_page` is a write operation.** Before calling it, show the user what will change (target file and page) and get confirmation. Never overwrite a page silently.

## 5. Output and opening

- Every `open_drawio_*` call opens the diagram in the draw.io editor and returns its URL. Present that link to the user. If the server is configured with `DRAWIO_BROWSER=off`, no browser opens and only the URL is returned — still give the user the link.
- `lightbox: true` opens a read-only view; use it when the user only wants to view a diagram.
- `dark: "auto" | "true" | "false"` controls dark mode (default `auto`).

## 6. Error handling

- A syntax error in Mermaid/XML/CSV comes back with its line and a fix hint: correct the source and call the tool again instead of retrying unchanged.
- A blank Mermaid diagram almost always means a misspelled header keyword — re-read the Mermaid reference from `get_drawio_reference`.
- If a tool returns an error for a path, confirm the path exists and ends in `.drawio` or `.xml`.
- For diagrams in cloud storage (Google Drive, OneDrive, Dropbox, GitHub, GitLab), the page tools cannot reach them: have the user copy the XML out of draw.io (**Extras → Edit Diagram**), edit it with the user, and paste it back.
