# Design and deliver Draw.io views

## Choose the views

| View | Question it answers |
| --- | --- |
| System context | Who operates the system and which devices or services does it interact with? |
| Functional architecture | Which subsystems own sensing, state, planning, control or application logic? |
| Interface detail | Who produces and consumes each important topic, service or action in this profile? |
| Sequence, startup, or deployment | In what order does a flow occur, or where do the relevant processes run? |
| Robot hardware and connections | Which parts are fitted, where are they, and how are power, data and motion connected? |
| TF and sensor frames | Which transforms are published, by whom, and where does each sensor report its measurements? |

Start with a context or subsystem overview. Add dedicated views for important paths and independent responsibilities. For a physical robot, use a labeled assembled view when an appropriate image is available. Add a parts or connections view where the evidence supports it. Keep vendor-provided kit accessories distinguishable from fitted components and simulated equivalents.

## Visual grammar

- Give each view a descriptive title and identify its profile or scope. Use grouped layers or swimlanes for meaningful boundaries such as application, control, ROS middleware, simulation, and hardware. Use the subset that fits the project.
- Use readable labels, aligned elements, consistent component names, distinct connector styles for the kinds of links in that view, and a short legend where needed. Keep color meaningful and encode link meaning in labels or line patterns as well.
- Follow a clear reading direction. Route connectors around shapes and text. Separate commands, feedback, data reads and TF parent-child relationships if a joint view would obscure their semantics. Show topics as labeled links for simple paths and as nodes when fan-in or fan-out matters. Summarize secondary interfaces in the index or a companion table.
- Use images and logos where they help identify parts or explain a physical layout. Use user-provided or appropriately reusable upstream media, favoring a manufacturer, project or standards body as the source. Save used external assets under `docs/figures/` with descriptive names. Record original URL or provenance, attribution, and reuse conditions if stated in `docs/figures/README.md`. Use native shapes and text if the source, identity, or reuse status is unclear.

## Author and check

- Produce native editable Draw.io shapes and connectors. Follow the [Draw.io XML essentials](https://raw.githubusercontent.com/jgraph/drawio-mcp/main/shared/xml-essentials.md) for XML authoring or convert Mermaid with Draw.io for views that fit its layout. If a local asset is embedded in a diagram, retain the corresponding source under `docs/figures/` so it can be updated and attributed.
- Save each view as a single-page `.drawio` file and export its paired `.png` to `docs/architecture/`. Author native XML locally. Use the local file workflow of the recommended Draw.io skill when available. Export PNGs with embedded editable source through Draw.io Desktop running locally. The bundled exporter accepts a `DRAWIO_BIN` environment variable or an explicit `--drawio` path.
- Verify that every significant block and arrow matches a source or a stated design choice. Check for unintended duplicate nodes, reversed directions, mixed launch profiles, unclear arrow semantics, and overlapping or clipped elements. Open each preview at a readable scale. Link the final artifacts and relevant evidence from `docs/architecture/README.md` in the target project.
