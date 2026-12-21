# Built with Kudos Agent SDK

Kudos Agent for Autodesk® Fusion® is one application of [Kudos Agent SDK](../../../README.md) 1.0.0: the agent loop, the models, approvals, skills, MCP, A2A, attachments and licensing all come from the SDK; the add-in adds the Fusion-specific parts — a Fusion add-in in Python, its `execute_code` that runs Python on Fusion's main thread, Fusion's Undo, and the pane as an HTML page in a Fusion palette. This page maps each feature you see in the [manual](manual/README.md) to the part of the SDK behind it, so you can see what the same SDK gives your own application — here one whose host is not .NET.

| What you see in Fusion | SDK part | Where to read |
|---|---|---|
| One conversation per chat, kept as you ask follow-up questions; **New chat** starts another | `AgentSessionBuilder` → `CodingAgentSession`, `RunTurnEventsAsync` | [API — AgentSessionBuilder](../../API.md#agentsessionbuilder), [Sessions](../../SESSIONS.md) |
| The answer streams in; **Thinking** rows; tool rows with their arguments and results | `AgentEvent` stream (`AgentTextDelta`, `AgentReasoningDelta`, tool events) | [API — AgentEvent](../../API.md#agentevent) |
| A llama.cpp server, Claude and other vendors' models in **Settings → Models** | `Kudos.Agent.Sdk.Providers` — `OpenAICompatible`, `Anthropic`, `OpenAI`, `Gemini` | [Models — Remote providers](../../MODELS.md#remote-providers) |
| The agent writes Python and runs it inside Fusion (`execute_code`); `fusion_undo` / `fusion_redo` | Host tools: `AddTool` / `RemoveTool` (the add-in replaces the built-in `execute_code` with one that sends the script to Fusion), `ITool` | [Tools — Adding, replacing, and removing tools](../../TOOLS.md#adding-replacing-and-removing-tools) |
| The **approval card** before a script; **Ask before running** / bypass mode | Safety gate and approval policies, `UseApprovalHandler` | [Safety — The approval handler contract](../../SAFETY.md#the-approval-handler-contract) |
| **Skills** (your own skills, on / off); **Fix the skill** saves a rule to your skill | Skills: `SKILL.md`, the skill index and `load_skill` | [Skills guide](../../SKILLS-GUIDE.md) |
| **MCP** servers in Settings → MCP | MCP client (`mcpServers`) — `mcp_<server>_<tool>` tools | [Tools — MCP integration](../../TOOLS.md#mcp-integration) |
| **A2A**: another agent (for example on another computer) asks this one | `Kudos.Agent.Sdk.A2A` — `A2AServerHost`, served turns sharing the model with the pane | [A2A — Hosting the server inside a desktop application](../../A2A.md#hosting-the-server-inside-a-desktop-application) |
| Images and PDFs attached to a question | Attachments | [Attachments](../../ATTACHMENTS.md) |
| `/compact`, long chats that keep going | Context compression, `CompactAsync` | [Sessions — Context compression](../../SESSIONS.md#context-compression) |
| The license, its edition and last day in **About this extension**; the evaluation license bound to the PC | Licensing: keys, levels, concurrent sessions, machine binding | [Licensing](../../LICENSING.md) |
| Every conversation recorded (what ran, what was approved) | Rollout recording | [Sessions — Rollout recording](../../SESSIONS.md#rollout-recording) |

## What the add-in itself adds

- The Fusion add-in in Python: the **Kudos Agent** button in the Add-Ins panel, the palette docked on the window's right edge, and the agent's .NET process it starts and stops with Fusion's session (no window; connected to the pane over this computer only, with a token)
- The `execute_code` that has the add-in check the Python and run it on Fusion's main thread, with a change as one Fusion command — one step of Fusion's **Undo** — rolled back on error, and a rehearsal in a command that is always rolled back before the card of a later attempt
- Fusion's Undo for the agent: its changes and your own commands kept apart, so `fusion_undo` / `fusion_redo` take back only the agent's
- The pane as an HTML page that shows the same view model as the other products' WPF pane, and the Fix the skill flow
- The editions of the add-in (which SDK features each one turns on)

The view model behind the pane, its settings, the Markdown rendering of answers and the licensing screens are shared with Kudos Agent for Revit, Inventor, AutoCAD and Civil 3D: one product-neutral layer, with a small product part for each host.

Everything else is the SDK — the same packages you reference with `dotnet add package Kudos.Agent.Sdk`.
