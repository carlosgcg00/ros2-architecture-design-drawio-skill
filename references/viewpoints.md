# Select views

| ID | Viewpoint | Levels | Include when the question matters |
| --- | --- | --- | --- |
| CTX | System Context | L0 | What is inside, outside and exchanged? |
| FUNC | Functional | L1–L2 | Which subsystem owns each responsibility or state? |
| STRUCT | System Decomposition | L1–L2 | What composes the system? |
| PHY | Physical | L2–L3 | Which devices are fitted and connected? |
| ELEC | Electrical / Power | L2–L3 | How do supported power and signal paths connect? |
| SW | Software Components | L2–L3 | Which components exist and how do their responsibilities relate? |
| PKG | Package Dependencies | L2–L4 | What are the build, execution or test dependencies in the manifests? |
| ROS | ROS Communication | L2–L3 | Which endpoints interact on which ROS interfaces? |
| DEP | Deployment | L2–L3 | Where does each executable, process or component run? |
| TF | Coordinate Frames | L2–L3 | Which frames and transforms exist and who broadcasts them? |
| DATA | Data Flow | L1–L3 | How does information move and change? |
| SEQ | Sequence / Startup | L3–L4 | What happens in what order? |
| STATE | State / Lifecycle | L3–L4 | What drives state transitions? |
| SAFE | Safety / Supervision | L1–L3 | Which evidenced mechanism addresses a condition or failure? |
| REQ | Requirements Mapping | L0–L3 | Which elements address stated requirements? |
| NET | Network Architecture | L2–L3 | Which hosts, segments, domains and bridges communicate? |
| SIM | Simulation / HIL | L2–L3 | Which responsibilities are simulated and where are the boundaries? |
| ALG | Algorithm Detail | L4 | How does the requested implementation work? |

Start with the user's questions and evidence. Skip unsupported or irrelevant views. Keep runtime interfaces apart from package dependencies and split incompatible configurations. Use formal UML or SysML labels only for diagrams that follow the corresponding notation.

| Depth | Typical scope |
| --- | --- |
| overview | Context, function and one relevant follow-up, often 2–3 views |
| standard | Main structure and evidence-backed interface or execution views, often 5–8 |
| detailed | Further refinement where warranted, sometimes 10 or more |
| custom | Explicit selection of levels, subsystems, views or launch profiles |

The counts are illustrative. Start with an overview unless the user scoped the request to a specific detail. Use a child view for distinct questions, profiles or scales. Record relevant omissions in the project index.

For each planned view record its stable ID, title, viewpoint, levels, question, scope, profile, parent view, entity/interface references, layout, output filename and evidence. Choose a [layout](layout-patterns.md) after the selection.
