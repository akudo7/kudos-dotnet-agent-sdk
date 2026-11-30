# 7. Settings

[Manual](README.md) · Previous: [Fix the Skill](06-fix-the-skill.md) · Next: [Editions](08-editions.md)

Open the settings with the gear in the pane's header. Changes apply from the next **New chat** unless the screen says otherwise.

## Instructions

![Settings › Instructions](images/settings-instructions.png)

1. **Your instructions** — added after the built-in instructions, for example "Report lengths in millimetres."
2. **Replace the built-in instructions** (Advanced) — use your own text instead of the built-in instructions.
3. **Save**.

## Skills

![Settings › Skills](images/settings-skills.png)

1. The built-in skill `inventor-csharp` — how to write C# for the Inventor API. **Edit** on a built-in skill saves your own copy; the built-in one comes back when you delete yours.
2. Turn a skill on or off.
3. **New skill** — write your own procedure or rules.

## MCP

![Settings › MCP](images/settings-mcp.png)

1. **Add server** — an MCP server gives the agent more tools (a local program started with a command). Every call of its tools asks for your approval.

## A2A

With an Unlimited key, **A2A** lets another agent — for example Claude Code on another computer — ask this agent. With other editions the tab is greyed out.

![Settings › A2A](images/settings-a2a.png)

1. Turn the server on — it listens on this computer only (`127.0.0.1`; another computer reaches it through an ssh tunnel, shown under **Connecting**).
2. **Port** — where it listens. Kudos Agent for Revit uses the same default port: if both serve A2A on one computer, give one of them another port.
3. Whether it is listening.

Conversations from another agent show in the pane, one at a time with yours, and their approvals come to you.

## Agent

![Settings › Agent](images/settings-agent.png)

1. **Compress long conversations** — older messages are summarized before the context is full, so a long conversation can go on.
2. **Show the model's thinking** — the Thinking rows in the pane ([Asking](05-asking.md)).
3. **Script run time** — how long one script may run (Inventor waits meanwhile). **Tool calls per chat** limits a conversation.
4. **Save**.

## About this extension

The product, its versions, the license agreement and third-party notices, and the License Key — see [License Key](03-license.md).

> **Built with the SDK** — the instructions are the SDK session's instructions; skills, MCP servers, A2A, compression and limits are SDK configuration (`kudos-agent.json` keys) that the add-in edits for you. See [Configuration](../../../CONFIGURATION.md), [Skills guide](../../../SKILLS-GUIDE.md), [Tools — MCP integration](../../../TOOLS.md#mcp-integration), [A2A](../../../A2A.md).
