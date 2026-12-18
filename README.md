# Design ROS 2 Architecture in Draw.io

A standalone Codex skill for designing or documenting the architecture of a ROS 2 project. It uses the project under review for evidence and can document a proposed system from requirements. The skill and its output default to English. Users can explicitly request another language.

## Install in a project

Clone this skill repository or extract its release archive. Place the full skill folder at `.agents/skills/design-architecture-ros2-drawio/` in your target project. Its `SKILL.md` should be directly inside that folder.

To keep the skill as a Git submodule, run the following in the target project with `SKILL_REPO_URL` set to the URL or path of this Git repository.

```bash
git submodule add "$SKILL_REPO_URL" .agents/skills/design-architecture-ros2-drawio
```

In a fresh clone of the target project, run `git submodule update --init -- .agents/skills/design-architecture-ros2-drawio`. Open Codex from the target project's root. If you also have `ros2-engineering-skills` and `drawio`, the skill uses their guidance when relevant. Native Draw.io files can be authored with the instructions in this package alone. [Codex skill discovery](https://developers.openai.com/codex/skills)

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
