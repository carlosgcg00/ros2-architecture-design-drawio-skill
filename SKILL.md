---
name: design-architecture-ros2-drawio
description: Design, document, or update the ROS 2 architecture of any project using editable Draw.io diagrams. Use when asked to design a ROS 2 system or visualize an existing workspace, its subsystems, node and interface graph, deployment, TF, or connected robot hardware.
---

# Design ROS 2 architecture in Draw.io

Use the user's ROS 2 project as the source and output root. Resolve the intended project when the request names a path or the session contains several workspaces. Write labels, titles, filenames, and documentation in English by default. Change the output language only when the user explicitly requests it. Preserve identifiers from code and configuration.

1. Determine whether the request concerns the existing design, a proposed design, or both. Follow [ROS 2 architecture discovery](references/architecture.md) to collect the project-specific inputs, resolve launch profiles, and identify gaps. When available, read and apply `ros2-engineering-skills` for the relevant ROS 2 domains.
2. Select views and layout using [Draw.io design and delivery](references/drawio.md). When available, read and apply `drawio` for native authoring and rendering. Produce an overview, then add detail views where they resolve a design or operational question. Include physical, electrical, or deployment views when they are relevant and backed by evidence.
3. Write editable `.drawio` files to `docs/architecture/` in the target project. Use one page per file so each view has a matching `.png`. Add `docs/architecture/README.md` with a diagram index, profile coverage, sources, assumptions, and unresolved questions. Keep external assets that are actually used in `docs/figures/` and record their provenance. Use existing documentation as evidence and keep unrelated files intact.
4. Export the selected diagrams with `scripts/export_png.py` from this skill package. Retain the `.drawio` sources and verify the PNGs visually. Prefer local file output for project diagrams. If no PNG renderer is available, deliver the verified editable diagrams and report which previews remain pending.
