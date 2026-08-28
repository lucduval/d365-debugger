# ERD Diagram UI Improvements

## Current State

The ERD viewer (`components/ERDViewer.tsx`) uses mermaid.js v11 with the `default` theme, top-to-bottom layout, and basic zoom/pan controls. The diagram renders as inline SVG with Tailwind-styled chrome around it.

---

## 1. Theming & Colour Palette

### Dark theme option
Switch between `default` and `dark` mermaid themes to match the app's appearance or user preference. Could store the preference in local state or a user setting.

```ts
mermaid.initialize({
  theme: prefersDark ? 'dark' : 'default',
});
```

### Custom theme variables
Override mermaid's CSS variables to match the app's indigo/slate brand palette instead of mermaid's stock colours:

```ts
mermaid.initialize({
  themeVariables: {
    primaryColor: '#6366f1',      // indigo-500
    primaryTextColor: '#ffffff',
    lineColor: '#94a3b8',         // slate-400
    secondaryColor: '#e0e7ff',    // indigo-100
    tertiaryColor: '#f8fafc',     // slate-50
    primaryBorderColor: '#4f46e5', // indigo-600
    fontSize: '14px',
  },
});
```

---

## 2. Layout Direction Toggle

Currently hardcoded to `TB` (top-to-bottom). Add a toggle for:

- **TB** - Top to bottom (current)
- **LR** - Left to right (better for wide/shallow graphs)
- **RL** - Right to left
- **BT** - Bottom to top

A simple segmented control in the toolbar would let users pick the best orientation for their diagram.

---

## 3. Entity Attributes in Diagram

The current generation produces empty entity blocks:

```mermaid
erDiagram
    Account {
    }
```

Populate them with key columns (primary key, foreign keys, important fields) to make the diagram more informative:

```mermaid
erDiagram
    Account {
        guid accountid PK
        string name
        guid primarycontactid FK
        int statecode
    }
```

This makes the ERD genuinely useful as a reference rather than just a relationship map.

---

## 4. Minimap / Overview Panel

For large diagrams with many entities, add a small minimap in the corner (similar to VS Code's minimap) showing:

- A thumbnail of the full diagram
- A highlighted viewport rectangle showing the current visible area
- Click-to-navigate within the minimap

This could be implemented by rendering the SVG at a very small scale in an overlay `<div>`.

---

## 5. Search & Highlight

Add a search box that:

- Filters/highlights entities by name as you type
- Scrolls and centres the viewport on the matched entity
- Dims non-matching entities to reduce visual noise

Implementation: parse the SVG DOM to find `<g>` nodes matching the search term and apply opacity/stroke styles.

---

## 6. Fit-to-View / Auto-Zoom

Add a "Fit" button alongside the existing zoom controls that:

- Calculates the bounding box of the rendered SVG
- Sets zoom and pan to fit the entire diagram within the visible container
- Useful after regenerating or when opening a large diagram for the first time

```ts
const handleFitToView = () => {
  const svg = renderRef.current?.querySelector('svg');
  const container = containerRef.current;
  if (!svg || !container) return;
  const bbox = svg.getBBox();
  const { width, height } = container.getBoundingClientRect();
  const scale = Math.min(width / bbox.width, height / bbox.height) * 0.9;
  setZoom(scale);
  setPan({ x: 0, y: 0 });
};
```

---

## 7. Relationship Labels

Currently relationships use empty labels (`: ""`). Adding meaningful labels makes the diagram self-documenting:

```mermaid
erDiagram
    Account ||--o{ Contact : "has"
    Account ||--o{ Opportunity : "owns"
    Contact }o--o{ Campaign : "participates in"
```

The generation action could derive labels from the D365 relationship schema name or display name.

---

## 8. Colour-Coded Entity Groups

Group entities by solution component type or functional area using mermaid's `style` directives or by post-processing the SVG to apply different fill colours to different groups. For example:

- **Core entities** (Account, Contact) in indigo
- **Custom entities** in teal
- **Junction/intersect entities** in amber

This could be driven by metadata from D365 (e.g., `IsCustomEntity`).

---

## 9. Interactive Tooltips

Add hover tooltips on entities and relationships showing:

- Entity: logical name, record count, description
- Relationship: relationship type, cascading behaviour, schema name

Implementation: attach event listeners to SVG `<g>` elements after render, or overlay transparent hit areas with Radix/Floating UI tooltips.

---

## 10. Split-Pane Live Preview

Replace the current "edit then save to preview" flow with a side-by-side split pane:

- Left: code editor (with syntax highlighting via CodeMirror or Monaco)
- Right: live-rendered diagram that updates on a debounce

This is a much better editing experience and is the standard pattern for mermaid editors.

---

## 11. PNG/PDF Export

Currently only SVG export is supported. Add:

- **PNG export** - render SVG to canvas, then `toDataURL('image/png')`
- **PDF export** - use a library like jsPDF to embed the SVG

These formats are more universally shareable, especially for stakeholders who don't have SVG viewers.

---

## 12. Animation on Load

Add a subtle fade-in or scale-up animation when the diagram first renders:

```css
@keyframes diagramFadeIn {
  from { opacity: 0; transform: scale(0.97); }
  to { opacity: 1; transform: scale(1); }
}
```

Small polish that makes the UI feel more refined.

---

## 13. Keyboard Shortcuts

Add keyboard shortcuts for common actions:

| Shortcut | Action |
|----------|--------|
| `+` / `-` | Zoom in / out |
| `0` | Reset zoom |
| `F` | Fit to view |
| `E` | Toggle edit mode |
| `Ctrl+S` | Save (when editing) |
| `Ctrl+C` | Copy mermaid code |

---

## 14. Improved Zoom (Scroll-to-Cursor)

The current zoom centres on the top-left origin. Improve it to zoom towards the mouse cursor position, like design tools (Figma, Miro):

```ts
const handleWheel = (e: React.WheelEvent) => {
  e.preventDefault();
  const rect = containerRef.current!.getBoundingClientRect();
  const mouseX = e.clientX - rect.left;
  const mouseY = e.clientY - rect.top;
  const delta = e.deltaY > 0 ? -0.1 : 0.1;
  const newZoom = Math.min(Math.max(zoom + delta, 0.1), 5);
  const scale = newZoom / zoom;
  setPan({
    x: mouseX - scale * (mouseX - pan.x),
    y: mouseY - scale * (mouseY - pan.y),
  });
  setZoom(newZoom);
};
```

---

## Priority Ranking

| Priority | Improvement | Effort | Impact |
|----------|------------|--------|--------|
| High | Custom theme variables (#1) | Low | High |
| High | Entity attributes (#3) | Medium | High |
| High | Fit-to-view (#6) | Low | High |
| High | Scroll-to-cursor zoom (#14) | Low | Medium |
| Medium | Layout direction toggle (#2) | Low | Medium |
| Medium | Relationship labels (#7) | Medium | Medium |
| Medium | Split-pane live preview (#10) | Medium | High |
| Medium | Search & highlight (#5) | Medium | Medium |
| Low | Dark theme (#1) | Low | Low |
| Low | Minimap (#4) | High | Medium |
| Low | Colour-coded groups (#8) | Medium | Medium |
| Low | Interactive tooltips (#9) | High | Medium |
| Low | PNG/PDF export (#11) | Low | Low |
| Low | Load animation (#12) | Low | Low |
| Low | Keyboard shortcuts (#13) | Low | Low |
