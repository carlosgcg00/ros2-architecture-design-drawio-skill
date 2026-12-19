# ROS 2 semantics

| Element | Capture when relevant and evidenced |
| --- | --- |
| Package / executable | Manifest name, path, build type, dependency kind, executable or entry point |
| Node | Effective name, namespace, responsibility, launch profile and instance identity |
| Process / component | Executable, plugin class, component container, process, host and observed PID if relevant |
| Topic | Resolved name, message type, publisher and subscriber roles |
| Service / action | Resolved name, interface type, client and server roles |
| TF | Parent, child, broadcaster, static/dynamic status and activation condition |
| Parameter | Owner, effective or proposed value, unit, override source |
| QoS | Per-endpoint reliability, durability, history and depth, with other policies when consequential |
| Launch / lifecycle | Entry point, arguments, includes, conditions, manager and documented transitions |
| Controller / hardware | Command and state interfaces, device revision, function, transport and evidence |
| Network / safety | Host, domain, RMW, bridge, segment, mechanism, trigger and authority where known |

Track declared and resolved names, including private names. Resolve namespaces, scoped remaps and launch arguments per profile. Retain the unresolved expression when substitutions are incomplete. A package, executable, node instance, component and process are distinct even if they share names.

Model ROS interfaces with endpoints and explicit roles. Use an edge label for a simple topic flow or a topic shape when fan-out/fan-in matters. Give service and action paths distinct labels and show requests, responses, goal, feedback and result when the question requires them. Use parent-to-child arrows in a TF view and identify the broadcaster when supported. Keep commands, feedback and safety paths distinguishable. Capture units, frame IDs, types, rates and timing from evidence.

Give multi-robot instances distinct IDs even if they share executables. Show cross-domain traffic where bridge configuration or observation supports it. A supervision view describes mechanisms and evidence, without asserting a certification.
