# 7. Settings

[Manual](README.md) · Previous: [Fix the Skill](06-fix-the-skill.md) · Next: [Editions](08-editions.md)

Open the settings with the gear in the pane's header. Changes apply from the next **New chat** unless the screen says otherwise.

## Instructions

![Settings › Instructions](images/settings-instructions.png)

1. **Your instructions** — added after the built-in instructions, for example "Report lengths in millimetres." **Restore the default (none)** empties it.
2. **Replace the built-in instructions** (Advanced) — use your own text instead of the built-in instructions.
3. **Save**.

## Skills

![Settings › Skills](images/settings-skills.png)

1. The built-in skill `inventor-csharp` — how to write C# for the Inventor API. **Edit** on a built-in skill saves your own copy; the built-in one comes back when you delete yours.
2. Turn a skill on or off.
3. **New skill** — write your own procedure or rules.

**Restore built-in skills** puts every built-in skill back as shipped and turns them on — it asks first; your own skills are kept. The rules Fix the skill saved are in your own skill `inventor-csharp-learned` (it shows how many); **/clear-learned-skill** in the pane clears them (a copy is kept).

## MCP

![Settings › MCP](images/settings-mcp.png)

1. **Add server** — an MCP server gives the agent more tools (a local program started with a command). Every call of its tools asks for your approval.

## A2A

With an Unlimited key, **A2A** lets another agent — for example Claude Code on another computer — ask this agent. With other editions the tab is greyed out.

![Settings › A2A](images/settings-a2a.png)

1. Turn the server on — it listens on this computer only (`127.0.0.1`; another computer reaches it through an ssh tunnel, shown under **Connecting**).
2. **Port** — where it listens. Kudos Agent for Revit uses the same default port: if both serve A2A on one computer, give one of them another port.
3. **Connecting** — how another agent connects: on this computer, or from another one through the ssh tunnel shown there.

Conversations from another agent show in the pane, one at a time with yours, and their approvals come to you.

## Agent

![Settings › Agent](images/settings-agent.png)

1. **Compress long conversations** — older messages are summarized before the context is full, so a long conversation can go on.
2. **Show the model's thinking** — the Thinking rows in the pane ([Asking](05-asking.md)).
3. **Send API descriptions to vendors' models** (off by default): when the agent looks up the API, a local model or a llama.cpp server gets the descriptions of Autodesk's API documentation; Claude and the other vendors' models get the API's names and types only. The descriptions come from `Autodesk.Inventor.Interop.xml`, which is installed with Inventor (in its `Bin` folder) — the add-in does not include it. Sending Autodesk's documentation text to a model — a local model, a llama.cpp server, or a vendor's service with this switch on — is your responsibility: check that the documentation's license allows it before you turn this on.
4. **Limits** — **Script run time** — how long one script may run (Inventor waits meanwhile). **Tool calls per chat** limits a conversation. Scroll down for the rest — when a script fails ([Fix the Skill](06-fix-the-skill.md)): **Attempts per question** (1–5, default 3): a failed script stops the attempt and undoes it, then the question is asked again. **Fix the skill automatically** (on by default): a rule is looked for before the next attempt; off = the next attempt starts at once (the ✗ still fixes). **Fix the skill steps** (1–16, default 8): the API lookups and test scripts the fix may run. **Stop a repeated thought** (2–10, default 4): a model call that keeps coming back to the same line is stopped and the question asked again. **Fix the skill request** (folded) is the text the fix starts from — **Restore the built-in text** puts it back.
5. **Save**.

## About this extension

The product, its versions, the license agreement and third-party notices, and the License Key — see [License Key](03-license.md).

> **Built with the SDK** — the instructions are the SDK session's instructions; skills, MCP servers, A2A, compression and limits are SDK configuration (`kudos-agent.json` keys) that the add-in edits for you. See [Configuration](../../../CONFIGURATION.md), [Skills guide](../../../SKILLS-GUIDE.md), [Tools — MCP integration](../../../TOOLS.md#mcp-integration), [A2A](../../../A2A.md).
