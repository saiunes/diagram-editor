# **SAIUNES** Diagram Editor

**[Open Diagram Editor ↗](https://saiunes.com/dashboard/diagram-editor)** &nbsp; · &nbsp; [Read the guide](https://saiunes.com/journal/introducing-diagram-editor) &nbsp; · &nbsp; [All 12 editors](https://saiunes.com/editors)

Map a decision, a database schema or a sequence of messages in the browser. Start with connected shapes, import structured data or turn a short Mermaid definition into an editable flowchart.

Sign in to **SAIUNES** to use the editor in your browser. This repository contains the guide only.

![Creator publishing workflow showing connected flowchart nodes organized into swimlanes](https://github.com/user-attachments/assets/b2929e87-5778-4850-a5fa-e3cb042788ba)

*Creator publishing workflow showing connected flowchart nodes organized into swimlanes.*

## Map a review process with Mermaid

1. Copy the Mermaid source below into the editor’s Mermaid import. If GitHub shows the diagram, use its source view to copy the text.
2. Move the decision node and check that both labeled paths stay attached.
3. Rename the review steps for your own workflow and export an SVG for your documentation.

```mermaid
flowchart LR
    A[Draft] --> B{Ready?}
    B -->|Yes| C[Publish]
    B -->|No| D[Revise]
    D --> A
```

## Online flowchart, Mermaid and UML tools

| Task | What you can do |
| --- | --- |
| **Canvas** | Work on an infinite canvas or a sized page. Organize diagrams with layers, grids, rulers, pages and an outline. |
| **Connections** | Attach arrows to named ports or entity fields, label branches, move bends and check routing as nodes move. |
| **Technical diagrams** | Build UML class and sequence diagrams, entity relationships, swimlanes, process flows and mind maps. |
| **Layout** | Preview a tree, radial, circular, grid or directional arrangement. Pin important nodes and adjust spacing around them. |
| **Data import** | Preview and map CSV, XLSX or Graph JSON data. Import an OPML outline or a supported Mermaid definition. |
| **Presentation** | Walk through pages and export the result as a vector graphic, page image or PDF. |

## Files and compatibility

- **Mermaid** — Import a subset of flowchart, sequence and ER syntax. Use one edge per line. Changes on the canvas do not update the original source.
- **Interchange** — Import plain or compressed draw.io XML and export XML. Complex stencils, groups and styles may change. CSV and Graph JSON carry graph data.
- **Output** — Export SVG, PNG, JPEG, PDF or a ZIP of page images. Keep `.saiunes-diagram` for the full editable layout.

> [!TIP]
> Use a question for each decision and label its outgoing arrows with the possible answers. That makes it easier to spot a missing branch.

## What you can make

Map a content approval process, draw an ER diagram around tables and keys, or use sequence diagrams to document the order of messages. Export SVG for technical docs and PDF for review.

## Common questions

### Can I edit a Mermaid flowchart visually?

Import supported Mermaid syntax, drag the nodes into a clearer layout and edit the connectors. Save the editable diagram if you want to reopen it and keep the canvas changes.

### Can I import a draw.io diagram?

Yes, for common draw.io shapes, pages and connections. Review the result and keep the source XML when the diagram uses advanced stencils or styles.

---

**[Open Diagram Editor on saiunes.com →](https://saiunes.com/dashboard/diagram-editor)**
