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

| Dependency | Role |
| --- | --- |
| Local Draw.io Desktop and Python 3 | Required for the complete `.drawio` and `.png` deliverable. Draw.io Desktop renders the PNGs locally and embeds the editable diagrams. |
| `ros2-engineering-skills` | Recommended. Codex uses its guidance for the ROS 2 domains relevant to the project when the skill is available. |
| `drawio` | Recommended. Codex uses its local authoring and export guidance when the skill is available. |

The bundled references support local `.drawio` authoring on their own. The workflow can produce the editable sources when PNG export is unavailable. The hosted Draw.io MCP server is optional and sits outside the project's generation and export workflow.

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
