---
name: ros2-architecture-design-drawio
description: Design, document, or update ROS 2 architectures with editable Draw.io views. Use for system context, subsystem decomposition, software, hardware, ROS interfaces, deployment, TF, behavior, simulation, and refinement across abstraction levels.
---

# Design ROS 2 architectures in Draw.io

Use the selected project as the evidence source and output root. For a proposed system, start from the supplied requirements. Default to English while preserving identifiers. Support software-only, physical, simulated, distributed and multi-robot projects without assuming a robot, package stack, distribution or middleware.

1. **Establish scope and evidence.** Determine whether the request is as-is, to-be, comparative, or an update. Follow [architecture discovery](references/architecture.md) and consult [ROS 2 semantics](references/ros2-semantics.md) for graph details. Inspect a runtime graph only when available or requested, using read-only queries. Mark facts, design decisions and gaps by evidence kind.
2. **Plan only the views needed.** Use [abstraction levels](references/abstraction-levels.md) and the [viewpoint catalog](references/viewpoints.md). Default to standard depth for full documentation and honor isolated view requests. Separate incompatible launch profiles and refine crowded views into focused child views.
3. **Maintain identity and traceability.** Use a shared [architecture model](references/architecture-model.md) for multiple views or repeatable updates. A lightweight internal plan is sufficient for a one-off view. Preserve canonical IDs, effective names and endpoint roles across views. Review affected views and preserve manual geometry and unrelated files when updating.
4. **Author and deliver locally.** Follow the [visual system](references/visual-design-system.md), [layout patterns](references/layout-patterns.md), and [Draw.io workflow](references/drawio.md). Write one native editable single-page .drawio per view to docs/architecture/. Include an editable legend that exactly matches the styles in use. Maintain docs/architecture/README.md with scope, view index, profiles, levels, parent views, sources, assumptions and validation status. Keep used external assets and provenance in docs/figures/.
5. **Validate and export.** Follow [validation](references/validation.md). Use scripts/export_png.py to create paired PNGs with embedded editable source. Inspect each preview at native size and publication width, repair the editable diagram and re-export affected views. If Desktop is unavailable, deliver the editable files and record previews as export pending.

Use locally installed ros2-engineering-skills and drawio guidance when available. Choose the local Draw.io workflow and fall back to the bundled references. Python 3.9+ suffices for validation. Export additionally needs Draw.io Desktop via PATH, DRAWIO_BIN, or --drawio, including the Windows executable on WSL. Report artifact paths and any checks still pending.
