# graph-cosmos

Standalone orbital graph visualization using Canvas 2D with custom physics. No dependencies.

![graph-cosmos demo](screenshot.png)

## Quick Start

```bash
# Clone and open
git clone https://github.com/Gabicus/graph-cosmos.git
cd graph-cosmos
python -m http.server 8000
# Open http://localhost:8000
```

Or just open `index.html` directly (uses `window.__GRAPH_DATA` fallback for `file://` protocol).

## Data Format

Place a `data.json` alongside `index.html`:

```json
{
  "nodes": [
    {
      "id": "unique-id",
      "label": "Display Name",
      "group": "category",
      "weight": 5,
      "tags": ["tag1", "tag2"],
      "metadata": {
        "description": "Optional description",
        "url": "https://example.com",
        "creator": "@someone",
        "tier": "S",
        "summary": "Shown in tooltip"
      }
    }
  ],
  "edges": [
    {
      "source": "node-a",
      "target": "node-b",
      "weight": 2,
      "type": "related"
    }
  ],
  "config": {
    "title": "My Knowledge Graph",
    "subtitle": "A description shown in the header",
    "groupColors": {
      "category": "#a78bfa"
    },
    "weightColors": {
      "5": "#fbbf24",
      "3": "#60a5fa"
    }
  }
}
```

### Node Fields

| Field | Required | Description |
|-------|----------|-------------|
| `id` | Yes | Unique identifier |
| `label` | Yes | Display name |
| `group` | No | Category string (drives "By Group" taxonomy) |
| `weight` | No | Numeric importance (drives "By Weight" taxonomy and node size) |
| `tags` | No | Array of strings (drives "By Tag" taxonomy and cross-connections) |
| `metadata` | No | Object with arbitrary keys; `creator`, `url`, `summary`, `tier`, `description` have special handling |

### Config Fields

| Field | Description |
|-------|-------------|
| `title` | Page title and header text |
| `subtitle` | Shown next to title in header |
| `groupColors` | Map of group name to hex color |
| `weightColors` | Map of weight value (string) to hex color |

## Taxonomies

The visualization builds four taxonomy views from your data, switchable via the sidebar:

- **By Group** — Galaxies = unique `group` values; clusters = weight bands within each group
- **By Weight** — Galaxies = unique weights; clusters = groups within each weight
- **By Tag** — Galaxies = top 8 most-used tags; clusters = groups within each tag
- **By Creator** — Galaxies = top creators (from `metadata.creator`); only shown if creators exist with 2+ nodes

Each taxonomy arranges the 3-tier orbital hierarchy: Galaxy > Cluster > Entry.

## Controls

### Mouse / Keyboard

| Action | Effect |
|--------|--------|
| Scroll | Zoom in/out |
| Left-drag (empty space) | Pan |
| Left-drag (on node) | Pin and drag node; physics continues for others |
| Right-drag / Middle-drag | Rotate cosmos angle |
| Click entry | Pin tooltip with metadata |
| Click galaxy/cluster | Fly-to zoom |
| `u` | Toggle U-menu |
| `Esc` | Reset camera / close tooltip / close U-menu |

### U-Menu Reference

Open with `u` key or sidebar button.

**Lines**
- Radial (parent to child) opacity and width
- Orbit path opacity
- Inter-galaxy connector opacity

**Motion**
- Orbit speed multiplier
- Freeze motion (snap to orbit targets)
- Trails (motion blur effect)

**Expansion**
- Expand all clusters (force-show cluster tier)
- Expand all entries (force-show entry tier)

**Nodes**
- Radius multiplier
- Glow intensity multiplier
- Star background density

**Labels**
- Always-on mode
- Size multiplier

**Filters**
- Toggle weight tiers on/off

**Cross-connections**
- Toggle each dimension (group, tags, weight, creator, metadata keys)
- Global cross-connection opacity
- Hover-only mode (show links only for hovered node)
- Curved vs straight lines
- Arrow button makes a cross-dimension the primary orbital taxonomy

**Presets**
- Minimal — collapsed clusters and entries
- Dense — expanded clusters, collapsed entries
- X-ray — everything expanded

## Embedding

```html
<script>
window.__GRAPH_DATA = { nodes: [...], edges: [...], config: {...} };
</script>
<iframe src="index.html" style="width:100%;height:600px;border:none"></iframe>
```

Or inject data before the page loads:

```html
<script>
window.__GRAPH_DATA = await fetch('/api/graph').then(r => r.json());
</script>
<script src="index.html"></script>
```

## Zoom Semantic Bands

The bottom-center pills show the current semantic zoom level:

| Scale | Band |
|-------|------|
| < 1.2 | Cosmos (see all galaxies) |
| 1.2 - 4 | Galaxy (clusters visible) |
| 4 - 11 | Cluster (entries visible) |
| > 11 | Entry (full detail) |

## License

MIT — see [LICENSE](LICENSE).
