# Built with Kudos Agent SDK

Kudos Agent for Civil 3D is one application of [Kudos Agent SDK](../../../README.md) 1.0.0: the agent loop, the local model, approvals, skills, MCP, A2A, attachments and licensing all come from the SDK; the add-in adds the Civil 3D-specific parts — its tools, Civil 3D's application context, document locks and transactions, and the pane inside a Civil 3D palette. Civil 3D is built on AutoCAD, and the add-in shares its code with Kudos Agent for AutoCAD. This page maps each feature you see in the [manual](manual/README.md) to the part of the SDK behind it, so you can see what the same SDK gives your own .NET application.

| What you see in Civil 3D | SDK part | Where to read |
|---|---|---|
| One conversation per chat, kept as you ask follow-up questions; **New chat** starts another | `AgentSessionBuilder` → `CodingAgentSession`, `RunTurnEventsAsync` | [API — AgentSessionBuilder](../../API.md#agentsessionbuilder), [Sessions](../../SESSIONS.md) |
| The answer streams in; **Thinking** rows; tool rows with their arguments and results | `AgentEvent` stream (`AgentTextDelta`, `AgentReasoningDelta`, tool events) | [API — AgentEvent](../../API.md#agentevent) |
| A local model running **inside the Civil 3D process** (GGUF), fast follow-up questions | `Kudos.Agent.Sdk.LlamaSharp` — in-process llama.cpp, incremental KV reuse, MTP speculative decoding | [Models — In-process local models](../../MODELS.md#in-process-local-models-llamacpp), [KV cache](../../KV-CACHE.md) |
| A llama.cpp server, Claude and other vendors' models in **Settings → Models** | `Kudos.Agent.Sdk.Providers` — `OpenAICompatible`, `Anthropic`, `OpenAI`, `Gemini` | [Models — Remote providers](../../MODELS.md#remote-providers) |
| The drawing tools — Civil 3D's (`c3d_drawing_info`, `c3d_list_alignments`, `c3d_list_surfaces`, `c3d_get_properties`) and AutoCAD's (`acad_drawing_info`, `acad_list_layers`, `acad_find_entities`, `acad_get_properties`, `acad_api_lookup` …); the agent writes C# and runs it inside Civil 3D | Host tools: `AddTool` / `RemoveTool` (the add-in replaces the built-in `execute_code` with one that runs in Civil 3D's application context), `ITool`, `ToolFunction` | [Tools — Adding, replacing, and removing tools](../../TOOLS.md#adding-replacing-and-removing-tools) |
| The **approval card** before a script or a block insertion; **Ask before running** / bypass mode | Safety gate and approval policies, `UseApprovalHandler` | [Safety — The approval handler contract](../../SAFETY.md#the-approval-handler-contract) |
| **Skills** (the built-in C# skill, your own skills, on / off); **Fix the skill** saves a rule to your skill | Skills: `SKILL.md`, the skill index and `load_skill` | [Skills guide](../../SKILLS-GUIDE.md) |
| **MCP** servers in Settings → MCP | MCP client (`mcpServers`) — `mcp_<server>_<tool>` tools | [Tools — MCP integration](../../TOOLS.md#mcp-integration) |
| **A2A**: another agent (for example on another computer) asks this one | `Kudos.Agent.Sdk.A2A` — `A2AServerHost`, served turns sharing the model with the pane | [A2A — Hosting the server inside a desktop application](../../A2A.md#hosting-the-server-inside-a-desktop-application) |
| Images and PDFs attached to a question; the agent looks at the active view | Attachments, `view_image` | [Attachments](../../ATTACHMENTS.md) |
| `/compact`, long chats that keep going | Context compression, `CompactAsync` | [Sessions — Context compression](../../SESSIONS.md#context-compression) |
| The license, its edition and last day in **About this extension**; the evaluation license bound to the PC; the license server that lends the licenses bought | Licensing: keys, levels, concurrent sessions, machine binding, license-server leases | [Licensing](../../LICENSING.md) |
| Every conversation recorded (what ran, what was approved) | Rollout recording | [Sessions — Rollout recording](../../SESSIONS.md#rollout-recording) |

## What the add-in itself adds

- The drawing tools, and the `execute_code` that runs C# in Civil 3D's application context with the drawing locked, with one transaction per script — one step of Civil 3D's **Undo** — and roll-back on error
- The pane (WPF) inside a Civil 3D palette, the **Coding Agent** panel on the Add-ins tab and the `KUDOSAGENT` command
- The bundled C# skill `civil3d-csharp` (Civil 3D's objects through `CivilDocument`, on top of the AutoCAD rules) and the Fix the skill flow
- The About tab's **API documentation**: Autodesk's AutoCAD .NET API reference and Civil 3D .NET API reference (`AeccDbMgd`, `AeccDataShortcutMgd`, `AeccPressurePipesMgd`, `AeccDrainageDesignMgd`), downloaded from nuget.org when the user accepts Autodesk's license — the add-in does not ship it
- The editions of the add-in (which SDK features each one turns on)

The pane, its settings screens, the Markdown rendering of answers and the licensing screens are shared with Kudos Agent for Revit, Inventor and AutoCAD: one product-neutral WPF and settings layer, with a small product part for each host.

Everything else is the SDK — the same packages you reference with `dotnet add package Kudos.Agent.Sdk`.
