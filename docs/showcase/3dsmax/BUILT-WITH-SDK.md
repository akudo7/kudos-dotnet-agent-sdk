# Built with Kudos Agent SDK

Kudos Agent for Autodesk® 3ds Max® is one application of [Kudos Agent SDK](../../../README.md) 1.0.0: the agent loop, the models, approvals, skills, MCP, A2A, attachments and licensing all come from the SDK; the add-in adds the parts for 3ds Max and for **AEC work** (architecture, engineering and construction). This page maps each feature you see in the [manual](manual/README.md) to the part of the SDK behind it, so you can see what the same SDK gives your own application.

| What you see in 3ds Max | SDK part | Where to read |
|---|---|---|
| One conversation per chat, kept as you ask follow-up questions; **New chat** starts another | `AgentSessionBuilder` → `CodingAgentSession`, `RunTurnEventsAsync` | [API — AgentSessionBuilder](../../API.md#agentsessionbuilder), [Sessions](../../SESSIONS.md) |
| The answer streams in; **Thinking** rows; tool rows with their arguments and results | `AgentEvent` stream (`AgentTextDelta`, `AgentReasoningDelta`, tool events) | [API — AgentEvent](../../API.md#agentevent) |
| Local models, a llama.cpp server, Claude and other vendors' models in **Settings → Models** | `Kudos.Agent.Sdk.LlamaSharp` (local GGUF models) and `Kudos.Agent.Sdk.Providers` — `OpenAICompatible`, `Anthropic`, `OpenAI`, `Gemini` | [Models](../../MODELS.md) |
| The scene tools (`max_scene_info`, `max_find_nodes`, `max_get_properties`, `max_list_materials`, `max_create_object`, `max_api_lookup`, `capture_view`); a plan approved once for several steps (`propose_plan`); scripts run inside 3ds Max (`execute_code`); `max_undo` / `max_redo` | Host tools: `AddTool` / `RemoveTool` (the add-in replaces the built-in `execute_code` with its own), `ITool` | [Tools — Adding, replacing, and removing tools](../../TOOLS.md#adding-replacing-and-removing-tools) |
| The **approval card** before a script; **Ask before running** / bypass mode | Safety gate and approval policies, `UseApprovalHandler` | [Safety — The approval handler contract](../../SAFETY.md#the-approval-handler-contract) |
| **Skills** (the bundled ones, your own skills, on / off); **Fix the skill** saves a rule to your skill | Skills: `SKILL.md`, the skill index and `load_skill` | [Skills guide](../../SKILLS-GUIDE.md) |
| **MCP** servers in Settings → MCP | MCP client (`mcpServers`) — `mcp_<server>_<tool>` tools | [Tools — MCP integration](../../TOOLS.md#mcp-integration) |
| **A2A**: another agent (for example on another computer) asks this one | `Kudos.Agent.Sdk.A2A` — `A2AServerHost`, served turns sharing the model with the pane | [A2A — Hosting the server inside a desktop application](../../A2A.md#hosting-the-server-inside-a-desktop-application) |
| Images and PDFs attached to a question | Attachments | [Attachments](../../ATTACHMENTS.md) |
| `/compact`, long chats that keep going | Context compression, `CompactAsync` | [Sessions — Context compression](../../SESSIONS.md#context-compression) |
| The license, its edition and last day in **About this extension** | Licensing: keys, levels, concurrent sessions, machine binding | [Licensing](../../LICENSING.md) |
| Every conversation recorded (what ran, what was approved) | Rollout recording | [Sessions — Rollout recording](../../SESSIONS.md#rollout-recording) |

## What the add-in itself adds

- The 3ds Max plug-in (.NET 10): the **Kudos Agent** menu, the docked window with the HTML pane, and the agent inside 3ds Max's process
- The scene tools: reading the scene, its objects and materials, making one simple object, looking up 3ds Max's .NET API, and the view as an image
- The `execute_code` that runs C#, MAXScript or Python on 3ds Max's main thread, with a change as one step of 3ds Max's **Undo** — taken back on error
- 3ds Max's Undo for the agent: `max_undo` / `max_redo` take back only the agent's own changes, never yours
- **The bundled skills, written for AEC**: `3dsmax-csharp`, `3dsmax-maxscript` and `3dsmax-python` (the rules of each script language, with examples that ran in 3ds Max 2027) and `3dsmax-build` (building parts, whole buildings from floor plans, materials of models from Revit, and pictures of buildings). They do not cover animation, characters, or assets for games and film
- The ready-made functions those skills use — walls with openings, storeys, slabs and roofs from a DXF floor plan, building materials in real size, sun, sky, ground, cameras and rendering
- The editions of the add-in (which SDK features each one turns on)

An application for another field would keep the same add-in and SDK and bring other skills: a skill is a Markdown file, not code. The view model behind the pane, its settings, the Markdown rendering of answers and the licensing screens are shared with the other Kudos Agent add-ins.

Everything else is the SDK — the same packages you reference with `dotnet add package Kudos.Agent.Sdk`.
