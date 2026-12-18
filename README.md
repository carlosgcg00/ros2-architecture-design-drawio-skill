# Design ROS 2 Architecture in Draw.io

A standalone Codex skill for designing or documenting the architecture of a ROS 2 project. It uses the project under review for evidence and can document a proposed system from requirements. The skill and its output default to English. Users can explicitly request another language.

## Install in a project

Clone this skill repository or extract its release archive. Place the full skill folder at `.agents/skills/design-architecture-ros2-drawio/` in your target project. Its `SKILL.md` should be directly inside that folder.

To keep the skill as a Git submodule, run the following in the target project with `SKILL_REPO_URL` set to the URL or path of this Git repository.

```bash
git submodule add "$SKILL_REPO_URL" .agents/skills/design-architecture-ros2-drawio
```

In a fresh clone of the target project, run `git submodule update --init -- .agents/skills/design-architecture-ros2-drawio`. Open Codex from the target project's root. [Codex skill discovery](https://developers.openai.com/codex/skills)

## Requirements and recommended skills

**Required for the full `.drawio` and `.png` deliverable.** Install Python 3 and a local copy of Draw.io Desktop. The exporter renders PNGs locally and embeds the editable diagrams. See [Regenerate PNG previews](#regenerate-png-previews) for how to point the exporter to your installation.

**For the best results, install both companion skills.** Follow their upstream installation instructions so Codex can discover them in the target project. When available, the architecture skill uses their guidance in this order.

1. `ros2-engineering-skills` helps interpret launch files, nodes, interfaces, QoS, and TF before drawing. [ROS 2 Engineering Skills](https://github.com/dbwls99706/ros2-engineering-skills)
2. `drawio` guides native Draw.io authoring, layout, and local export. [Official Draw.io skill](https://github.com/jgraph/drawio-mcp/tree/main/plugins/codex/drawio/skills/drawio)

Both companion skills are optional. The bundled references cover the workflow when either is unavailable. The project generates and exports its files locally, so the hosted Draw.io MCP server is optional. When local PNG export is unavailable, the workflow can still deliver editable `.drawio` files.

## Use

> $design-architecture-ros2-drawio Design the ROS 2 architecture of this project.

| Target location | Content |
| --- | --- |
| `docs/architecture/` | Editable `.drawio` files, matching `.png` previews, and a source-linked diagram index |
| `docs/figures/` | External logos, illustrations or component images used by the diagrams, with attribution |

## Regenerate PNG previews

The exporter uses Python 3 and Draw.io Desktop. Pass the diagram files explicitly or give an output directory containing single-page `.drawio` files. Run it from the target project root.

```bash
python3 .agents/skills/design-architecture-ros2-drawio/scripts/export_png.py docs/architecture
```

If Draw.io Desktop is outside `PATH`, provide `--drawio /path/to/drawio` or set `DRAWIO_BIN`. WSL can use the Windows executable when its path is supplied. Draw.io Desktop embeds the original diagram in each PNG. [Draw.io Desktop releases](https://github.com/jgraph/drawio-desktop/releases)
