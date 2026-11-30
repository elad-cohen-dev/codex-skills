---
name: excalidraw-diagrams
description: Create editable Excalidraw architecture, flow, and sequence diagrams, and render them as PNGs. Use for diagrams in design documents or when replacing Mermaid or ASCII diagrams. Optionally publish the PNG and editable source to Confluence when requested.
---

# Excalidraw diagrams

Create a native `.excalidraw` file for every diagram. Render a PNG when the user needs an image, and inspect it before delivery. Publish to Confluence only when the user asks.

## Build a scene

Read the source material and preserve the components and connections it describes. Use [`example.py`](example.py) as a working architecture and sequence diagram example. The helper in [`scripts/excal_lib.py`](scripts/excal_lib.py) writes real bound text elements, so labels remain editable in Excalidraw.

In a generator placed beside the output files, locate the skill from `CODEX_HOME` or `~/.codex`:

```python
import os
import sys
from pathlib import Path

skill = Path(os.environ.get("CODEX_HOME", Path.home() / ".codex")) / "skills" / "excalidraw-diagrams"
sys.path.insert(0, str(skill / "scripts"))
from excal_lib import Scene, BLUE, GREEN

scene = Scene()
scene.box("web", 20, 80, 250, 90, "Web app", BLUE)
scene.box("api", 380, 80, 250, 90, "API", GREEN)
scene.arrow("request", [(270, 125), (380, 125)], "web", "api", label="POST /orders")
scene.save("architecture")  # writes architecture.excalidraw in the current directory
```

Use `zone` for groups, `box` for labeled components, and `arrow` for connectors. `lifelines` and `msg` help with sequence diagrams. Adjust coordinates until arrows and labels are legible. The palette in the library uses blue for frontend, purple for BFF, green for backend, teal for data, and orange for external services.

## Render and review

Run `scripts/render.mjs` from a directory with Playwright installed. Node resolves `playwright` relative to the renderer, so copy the script into that directory temporarily:

```bash
cp "$HOME/.codex/skills/excalidraw-diagrams/scripts/render.mjs" ./.render-excal.mjs
node ./.render-excal.mjs architecture.excalidraw
rm ./.render-excal.mjs
```

If `CODEX_HOME` is set, use that path instead of `$HOME/.codex`. Install Playwright and its Chromium browser in the working directory if needed (`npm install --no-save playwright` and `npx playwright install chromium`). The renderer loads Excalidraw assets from public CDNs, so it needs network access.

Open every PNG and check text placement, arrow routing, and clipping. Fix the scene and rerender as needed. Deliver the `.excalidraw` source alongside the PNG so others can edit it.

## Optional Confluence publishing

Use [`scripts/confluence_embed.py`](scripts/confluence_embed.py) only when the user requests publishing to an existing Confluence page. Set `CONFLUENCE_BASE_URL` (for example `https://example.atlassian.net/wiki`), `CONFLUENCE_EMAIL`, and `CONFLUENCE_TOKEN` in the environment. Keep credentials out of the repository.

The script uploads each PNG and its sibling `.excalidraw` source, then replaces the first unused code macro containing each marker with an inline image. Choose a unique marker for each target block. Review a dry run before applying:

```bash
python3 "$HOME/.codex/skills/excalidraw-diagrams/scripts/confluence_embed.py" PAGE_ID \
  --map "flowchart LR=architecture.png" --dry-run
```

Remove `--dry-run` to publish, only after confirming the intended page and replacement blocks. The script re-reads the page before updating it. Later edits should preserve Confluence storage markup for attachment images; re-publishing an older Markdown copy can remove them.
