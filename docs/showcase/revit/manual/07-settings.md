# 7. Settings

[Manual](README.md) · Previous: [Fix the Skill](06-fix-the-skill.md) · Next: [Editions](08-editions.md)

Open the settings with the gear in the pane's header. Changes apply from the next **New chat** unless the screen says otherwise.

## Instructions

![Settings › Instructions](images/settings-instructions.png)

1. **Instructions** — how you want the agent to work.
2. **Your instructions** — added after the built-in instructions, for example "Report lengths in millimetres."
3. **Replace the built-in instructions** (Advanced) — use your own text instead of the built-in instructions.
4. **Save**.

## Skills

![Settings › Skills](images/settings-skills.png)

1. **New skill** — write your own procedure or rules.
2. Turn a skill on or off.
3. **Edit** — editing a built-in skill saves your own copy; the built-in one comes back when you delete yours.

## MCP

![Settings › MCP](images/settings-mcp.png)

1. **Add server** — an MCP server gives the agent more tools (a local program started with a command). Every call of its tools asks for your approval.

## A2A

With an Unlimited key, **A2A** lets another agent — for example Claude Code on another computer — ask this agent. With other editions the tab is greyed out.

![Settings › A2A](images/settings-a2a.png)

1. Turn the server on — it listens on this computer only (`127.0.0.1`; another computer reaches it through an ssh tunnel).
2. **Port** — where it listens.
3. How another agent connects.

Conversations from another agent show in the pane, one at a time with yours, and their approvals come to you.

## Agent

![Settings › Agent](images/settings-agent.png)

1. **Compress long conversations** — older messages are summarized before the context is full, so a long conversation can go on.
2. **Show the model's thinking** — the Thinking rows in the pane ([Asking](05-asking.md)).
3. **Limits** — tool calls per chat and how long a script may run.
4. **Save**.

## About this extension

The product, its versions, the license agreement and third-party notices, and the License Key — see [License Key](03-license.md).

> **Built with the SDK** — the instructions are the SDK session's instructions; skills, MCP servers, A2A, compression and limits are SDK configuration (`kudos-agent.json` keys) that the add-in edits for you. See [Configuration](../../../CONFIGURATION.md), [Skills guide](../../../SKILLS-GUIDE.md), [Tools — MCP integration](../../../TOOLS.md#mcp-integration), [A2A](../../../A2A.md).
