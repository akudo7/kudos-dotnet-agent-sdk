# Built with Kudos Agent SDK

Kudos Agent for Autodesk® Navisworks® is one application of [Kudos Agent SDK](../../../README.md) 1.0.0: the agent loop, the models, approvals, skills, MCP, A2A, attachments and licensing all come from the SDK; the add-in adds the Navisworks-specific parts — a Navisworks plugin on .NET Framework 4.8, its `execute_code` that runs C# on Navisworks' main thread, Navisworks' Undo, and the pane as an HTML page in a Navisworks docking window. This page maps each feature you see in the [manual](manual/README.md) to the part of the SDK behind it, so you can see what the same SDK gives your own application — here one whose host runs on .NET Framework, with the SDK in a .NET 10 process beside it.

| What you see in Navisworks | SDK part | Where to read |
|---|---|---|
| One conversation per chat, kept as you ask follow-up questions; **New chat** starts another | `AgentSessionBuilder` → `CodingAgentSession`, `RunTurnEventsAsync` | [API — AgentSessionBuilder](../../API.md#agentsessionbuilder), [Sessions](../../SESSIONS.md) |
| The answer streams in; **Thinking** rows; tool rows with their arguments and results | `AgentEvent` stream (`AgentTextDelta`, `AgentReasoningDelta`, tool events) | [API — AgentEvent](../../API.md#agentevent) |
| Local models, a llama.cpp server, Claude and other vendors' models in **Settings → Models** | `Kudos.Agent.Sdk.LlamaSharp` (local GGUF models) and `Kudos.Agent.Sdk.Providers` — `OpenAICompatible`, `Anthropic`, `OpenAI`, `Gemini` | [Models](../../MODELS.md) |
| The model tools (`nw_document_info`, `nw_find_items`, `nw_get_properties`, `nw_list_clash_tests`, `nw_set_appearance`, `nw_api_lookup`, `capture_view`); the agent writes C# and runs it inside Navisworks (`execute_code`); `nw_undo` / `nw_redo` | Host tools: `AddTool` / `RemoveTool` (the add-in replaces the built-in `execute_code` with one that sends the script to Navisworks), `ITool` | [Tools — Adding, replacing, and removing tools](../../TOOLS.md#adding-replacing-and-removing-tools) |
| The **approval card** before a script; **Ask before running** / bypass mode | Safety gate and approval policies, `UseApprovalHandler` | [Safety — The approval handler contract](../../SAFETY.md#the-approval-handler-contract) |
| **Skills** (the bundled `navisworks-csharp`, your own skills, on / off); **Fix the skill** saves a rule to your skill | Skills: `SKILL.md`, the skill index and `load_skill` | [Skills guide](../../SKILLS-GUIDE.md) |
| **MCP** servers in Settings → MCP | MCP client (`mcpServers`) — `mcp_<server>_<tool>` tools | [Tools — MCP integration](../../TOOLS.md#mcp-integration) |
| **A2A**: another agent (for example on another computer) asks this one | `Kudos.Agent.Sdk.A2A` — `A2AServerHost`, served turns sharing the model with the pane | [A2A — Hosting the server inside a desktop application](../../A2A.md#hosting-the-server-inside-a-desktop-application) |
| Images and PDFs attached to a question | Attachments | [Attachments](../../ATTACHMENTS.md) |
| `/compact`, long chats that keep going | Context compression, `CompactAsync` | [Sessions — Context compression](../../SESSIONS.md#context-compression) |
| The license, its edition and last day in **About this extension**; the evaluation license bound to the PC | Licensing: keys, levels, concurrent sessions, machine binding | [Licensing](../../LICENSING.md) |
| Every conversation recorded (what ran, what was approved) | Rollout recording | [Sessions — Rollout recording](../../SESSIONS.md#rollout-recording) |

## What the add-in itself adds

- The Navisworks plugin (.NET Framework 4.8): the **Kudos Agent** button on the **Tool add-ins 1** tab, the docking pane on the window's right edge with the HTML pane in Navisworks' own WebView2, and the agent's .NET 10 process it starts and stops with Navisworks (no window; connected to the pane over this computer only, with a token)
- The model tools: reading the model (overview, items by property, name or type, properties, Clash Detective's saved results), changing how items look after one approval card, looking up Navisworks' .NET API with its documentation's descriptions, and the view as an image — fixed C# the plugin runs like the agent's scripts
- The `execute_code` that has the plugin compile the C# (Roslyn, inside Navisworks) and run it on Navisworks' main thread, with a change as one transaction — one step of Navisworks' **Undo** — rolled back on error, and a rehearsal that is always taken back before the card of a later attempt
- Navisworks' Undo for the agent: its changes and your own work kept apart, so `nw_undo` / `nw_redo` take back only the agent's
- The bundled skill `navisworks-csharp`, written from Navisworks' API reference, with examples compiled against Navisworks 2027's API
- The editions of the add-in (which SDK features each one turns on)

The view model behind the pane, its settings, the Markdown rendering of answers and the licensing screens are shared with Kudos Agent for Revit, Inventor, AutoCAD, Civil 3D and Fusion: one product-neutral layer, with a small product part for each host.

Everything else is the SDK — the same packages you reference with `dotnet add package Kudos.Agent.Sdk`.
