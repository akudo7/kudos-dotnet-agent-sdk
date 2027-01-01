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

1. **New skill** — write your own procedure or rules.
2. Turn a skill on or off.
3. **Edit** — editing a built-in skill saves your own copy; the built-in one comes back when you delete yours.

The built-in skills are `civil3d-csharp` (how to write C# for the Civil 3D and AutoCAD .NET APIs: alignments, profiles, surfaces, points, corridors, and everything of the drawing AutoCAD has) and `civil3d-build` (how to make surfaces, roads and pipe networks from 2D civil drawings; the agent reads it only when it builds).

**Restore built-in skills** puts every built-in skill back as shipped and turns them on — it asks first; your own skills are kept. The rules Fix the skill saved are in your own skill `civil3d-csharp-learned` (it shows how many); **/clear-learned-skill** in the pane clears them (a copy is kept).

## MCP

Kudos Agent is an MCP **client** only: it does not come with an MCP server, does not install or run one by itself, and does not offer its own tools to other programs. You choose the servers it connects to — it starts or reaches a server only after you add it here and switch it on.

![Settings › MCP](../../revit/manual/images/settings-mcp.png)

1. **Add server** — an MCP server gives the agent more tools. It is a program on this computer, or a service at a web address. Every call of its tools asks for your approval. MCP servers need a Pro or Unlimited license; with a Basic license the tab is greyed out and the servers you added before are kept but not started.
2. **Test** — starts the server and shows its tools. For a server that asks you to sign in, see [A server on the internet](#a-server-on-the-internet-a-web-address).
3. The result: connected, how many tools, and the MCP version in use.

![Settings › MCP › Add server](../../revit/manual/images/settings-mcp-edit.png)

1. **MCP version** — *Auto* for most servers ([Which MCP version does a server use?](#which-mcp-version-does-a-server-use)).
2. **Test** tries the values before you save them.

The switch on a server's card — **Start this server in new chats** — is on at first. Turn it off to keep a server in the list without starting it.

### Which MCP version does a server use?

You do not need to know it: *Auto* works for almost every server, and the other fields are the same for every version. To find out — also for another company's server:

1. Add the server as its documentation says, leave **MCP version** on *Auto* and press **Test**. The result names the version in use, for example "MCP 2025-11-25".
2. To check that it supports the newest version, choose *2026-07-28* and press **Test** again: it connects, or says why not. (With *Auto*, a server that takes more than 5 seconds to answer can end up on an earlier version.)

   ![A server that does not support the chosen MCP version](../../revit/manual/images/settings-mcp-version.png)

   This server supports only 2025-11-25: press **Edit** and set **MCP version** back to *Auto*.

Before you install a server:

- Look in its documentation, README or release notes for a date such as `2026-07-28` or `2025-11-25` — MCP versions are dates ("MCP 2.0" is an informal name for 2026-07-28).
- If its source is public, see which MCP library it uses (for example in `package.json` or `pyproject.toml`) and look up in that library's release notes which MCP versions it supports.
- Otherwise ask its vendor which MCP protocol version it supports.

The server's own version number is something else: a server "v2.0" does not necessarily support the newest MCP version. For an older server that starts slowly, choose *2025-11-25*: the add-in then does not try the newest version first.

### A server on the internet (a web address)

A service on the internet gives you an MCP address (`https://…`). How you add it depends on how the service knows who you are — its documentation says which.

#### With a token, or without a sign-in

![Settings › MCP › Add server with a web address](../../revit/manual/images/settings-mcp-web.png)

1. Press **Add server** and set **Connection** to *A web address*.
2. **Web address**: the MCP address from the service's documentation. It starts with `https://`; `http://` is accepted only for this computer and your own network.
3. **Headers**: what the documentation asks for, one per line. Do not type the token itself: write a name of your choice in its place, for example `Authorization: Bearer ${TICKETS_TOKEN}`. Leave **Headers** empty if the service needs none.
4. **Token**: says whether a token is registered under that name. If not, open **Command Prompt** (or PowerShell) as yourself — not as administrator — run the command shown there, paste the token at the password prompt (nothing is shown) and press Enter.
5. Press **Test**, then **Save**, and start a new chat.

The token is kept like a vendor's API key ([Registering the API key](04-models.md#registering-the-api-key)): in the **Windows Credential Manager** of your Windows user, or in an environment variable with the same name — never in the add-in's files.

- To change the token, run the same command again.
- To remove it, run `cmdkey /delete:kudos-dotnet-agent/TICKETS_TOKEN` (with your name), or remove the entry in **Control Panel → Credential Manager → Windows Credentials**.
- Civil 3D reads environment variables when it starts: restart Civil 3D after you set one.
- If a chat says "MCP server '…' was not started: … is not registered on this computer", the token is missing: press **Edit** on that server and register it as in step 4.

A program on this computer that needs a token gets it the same way: in **Environment**, write for example `API_TOKEN=${API_TOKEN}`. A token that an earlier version of the add-in saved in the file keeps working; write its name instead when you next edit that server.

#### With a sign-in in the browser

This goes through **mcp-remote**, a free program from another publisher that passes the calls on and handles the sign-in. It needs [Node.js](https://nodejs.org/) on this computer.

1. Press **Add server** and leave **Connection** on *A program on this computer*. **Command**: `npx`. **Arguments**, one per line — the address is the one from the service's documentation:

   ```text
   -y
   mcp-remote@0.18.3
   https://<the service's MCP address>
   ```

2. Save it and press **Test**. If the service asks you to sign in, your web browser opens and the row says "Waiting for your sign-in in the browser window that opened…". You have 3 minutes; if they run out, press **Test** again.
3. Start a new chat. The sign-in is kept, so chats connect without asking again.

Good to know:

- With mcp-remote, sign in with **Test** first. A chat waits only one minute for a server to start, and then goes on without it.
- A sign-in can end while you are chatting. The browser opens again at the next call: sign in there. A call that gets no answer ends after 3 minutes; you can also press Stop. If calls keep failing, press **New chat**.
- mcp-remote keeps the sign-in in the folder `.mcp-auth` in your Windows user folder. Anyone who can read that folder can use the service as you. Delete the folder to remove every sign-in it keeps.
- What the agent sends to the server leaves your computer. Each call still asks for your approval and shows what is sent.

## A2A

With an Unlimited license (or the evaluation license), **A2A** lets another agent — for example Claude Code on another computer — ask this agent. With other editions the tab is greyed out.

![Settings › A2A](../../revit/manual/images/settings-a2a.png)

1. Turn the server on — it listens on this computer only (`127.0.0.1`; another computer reaches it through an ssh tunnel, shown under **Connecting**).
2. **Port** — where it listens. Kudos Agent for Revit, Inventor, AutoCAD and Civil 3D use the same default port: if more than one serves A2A on one computer, give each another port.
3. **Connecting** — how another agent connects: on this computer, or from another one through the ssh tunnel shown there.

Conversations from another agent show in the pane, and their approvals come to you. A question that comes while the agent works is answered beside the work, like a message of your own; what reads or changes the drawing waits until the work has ended ([Asking](05-asking.md#asking-while-the-agent-works)). A question from another agent runs like your own: a failed script is undone, the skill is fixed (you approve the rule) and the question is asked again ([Fix the Skill](06-fix-the-skill.md)). The other agent gets one reply — the answer, or why there is none, so it can ask in other words.

## Agent

![Settings › Agent](../../revit/manual/images/settings-agent.png)

![Settings › Agent, further down (shown in AutoCAD)](../../autocad/manual/images/settings-limits.png)

1. **Compress long conversations** — older messages are summarized before the context is full, so a long conversation can go on.
2. **Show the model's thinking** — the Thinking rows in the pane ([Asking](05-asking.md)).
3. **Send API descriptions to vendors' models** (off by default): when the agent looks up the API, a local model or a llama.cpp server gets the descriptions of Autodesk's API documentation; Claude and the other vendors' models get the API's names and types only. The descriptions come from the API reference you get in **About this extension** ([API documentation](#api-documentation)) — the add-in does not include it. Sending Autodesk's documentation text to a model — a local model, a llama.cpp server, or a vendor's service with this switch on — is your responsibility: check that the documentation's license allows it before you turn this on.
4. **Limits** — **Script run time** — how long one script may run (Civil 3D waits meanwhile). **Tool calls per chat** limits a conversation. **Time per question** (5–60 minutes, default 5), **Time per plan step** (5–60, default 5) and **Time per plan** (30–240, default 30) — how long the agent may work before it is stopped; give a model on your own computer more. **Questions per request** — how often the agent may ask you something before it goes on (empty = no limit, 0 = never; [When the agent asks you](05-asking.md#when-the-agent-asks-you)). Scroll down for the rest — when a script fails ([Fix the Skill](06-fix-the-skill.md)): **Attempts per question** (1–5, default 3): a failed script stops the attempt and undoes it, then the question is asked again. **Fix the skill automatically** (on by default): a rule is looked for before the next attempt; off = the next attempt starts at once (the ✗ still fixes). **Fix the skill steps** (1–16, default 8): the API lookups and test scripts the fix may run. **Stop a repeated thought** (2–10, default 4): a model call that keeps coming back to the same line is stopped and the question asked again. **Fix the skill request** (folded) is the text the fix starts from — **Restore the built-in text** puts it back.
5. **Save**.

### When a long conversation is compressed

The defaults fit most work. The box above the fields shows what they mean for the model in use.

![Settings › Agent: the fields for compressing a conversation](../../revit/manual/images/settings-compression.png)

| Field | What it sets |
|---|---|
| **Compress at (%)** | How full the context may get, after the reserved tokens (default 70) |
| **Keep recent messages** | How many of the latest messages stay as they are (default 6; a tool call and its result count too). `/compact` keeps the last question instead |
| **Who compresses** (Advanced) | **Agent decides + automatic** (default): the agent may also compress when a task is done. **Automatic only**: only at the point above |
| **Reserved tokens** (Advanced) | Room for the instructions, the tools and the answer. Empty = a quarter of the context, at most 45,000 |
| **Kept messages budget** (Advanced) | Kept messages longer than this are shortened (default 20,000 tokens; 0 = no budget) |
| **Tokens per image** (Advanced) | How much one image counts in the conversation. Empty = the model's own value, else 1,500 |

### Limits for answers and attached files

| Field | What it sets |
|---|---|
| **Retry an answer that was cut off** | On (default): an answer that reached **Max tokens per answer** is written again once. Off: it is shown as it is |
| **Tool call size (KB)** (Advanced) | The most one tool call may send, for example a script (default 64) |
| **Largest file (MB)** | The size one attached file may have (default 20); a larger one is not sent |
| **Files per message** | How many files one question may have (default 8); more are not sent |

## About this extension

![About this extension with a license](images/about-evaluation.png)

The product and its versions, then four buttons — **User manual**, **License agreement**, **Privacy policy** (what leaves this computer and when; opens in your browser) and **Third-party notices** — and the license: see [License](03-license.md). Below them, the **API documentation**.

1. The edition and the owner of the license, as in the pane's header.
2. The last day of the license and the days left.
3. The edition; what it includes is listed below it.

### API documentation

When the agent writes code, it looks up the AutoCAD and Civil 3D .NET API (`acad_api_lookup`). Civil 3D's installation has the API's types and members but not their descriptions, and the add-in does not include Autodesk's: get them here once.

![About this extension: API documentation](images/about-api-docs.png)

1. Where the API reference is now — **Not installed** at first: the agent then sees the API's names and types only.
2. **Get…** names Autodesk's license for the packages `AutoCAD.NET`, `AutoCAD.NET.Core` and `AutoCAD.NET.Model` 26.0.0 and `Civil3D.NET` 13.9.628 (the Civil 3D .NET API: `AeccDbMgd`, `AeccDataShortcutMgd`, `AeccPressurePipesMgd`, `AeccDrainageDesignMgd`) and asks first. After **OK** the add-in downloads them from nuget.org, checks that they are Autodesk's (the expected file, owner and version) and keeps only their documentation and the license in `%LocalAppData%\Kudos\Civil3DAgent\apidocs`. It is used from the next lookup on — no restart.
3. **Its license** opens Autodesk's license page on nuget.org. **Remove** deletes the downloaded copy.

Parts of the descriptions go with the agent's lookups to a local model or a llama.cpp server; a vendor's model (Claude and others) gets them only when **Send API descriptions to vendors' models** is on (the **Agent** tab above). Sending them to a model is your responsibility under Autodesk's license (**Its license**).

> **Built with the SDK** — the instructions are the SDK session's instructions; skills, MCP servers, A2A, compression and limits are SDK configuration (`kudos-agent.json` keys) that the add-in edits for you. See [Configuration](../../../CONFIGURATION.md), [Skills guide](../../../SKILLS-GUIDE.md), [Tools — MCP integration](../../../TOOLS.md#mcp-integration), [A2A](../../../A2A.md).
