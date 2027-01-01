# 7. Settings

[Manual](README.md) · Previous: [Fix the Skill](06-fix-the-skill.md) · Next: [Editions](08-editions.md)

Open the settings with the gear in the pane's header. The tabs are **Instructions**, **Skills**, **MCP**, **A2A**, **Models** ([Models](04-models.md)), **Agent** and **About this extension**. Changes apply from the next **New chat** unless the screen says otherwise; **Save** keeps them, **Cancel** leaves the tab without saving.

## Instructions

![Settings › Instructions](images/settings-instructions.png)

1. **Your instructions** — added after the built-in instructions, for example "Report lengths in millimetres." **Restore the default (none)** empties it.
2. **Replace the built-in instructions** (Advanced) — use your own text instead of the built-in instructions (how the agent reads the scene, writes its scripts, names its changes on the Undo list, and answers with tables). An add-in update does not change your text.
3. **Save**.

## Skills

The bundled skills are made for **AEC** — architecture, engineering and construction. They do not cover animation, rigging, characters, particles, or game and film assets; for such work, write a skill of your own.

| Built-in skill | What it is for |
|---|---|
| `3dsmax-csharp`, `3dsmax-maxscript`, `3dsmax-python` | How to write scripts for 3ds Max in each language: objects, sizes, modifiers, materials, layers, lights and cameras, changes as one Undo step. Only the one of your script language is used; the others say so ([Agent](#agent)) |
| `3dsmax-build` | Building parts, whole buildings from a floor plan (DXF), materials, light, cameras and pictures |

1. Turn a skill on or off with the box in front of it.
2. **Edit** on a built-in skill saves your own copy; the built-in one comes back when you delete yours. **Restore built-in skills** puts all of them back.
3. **New skill** — write your own procedure or rules: a **Name** (for example `material-report`), a **Description** that tells the agent when to read it, and the steps. A skill is plain text: your office's layer names, your camera heights, the materials you prefer.

![Settings › Skills](images/settings-skills.png)

Below them stands the skill Fix the skill writes its rules to, for example `3dsmax-csharp-learned`, once it has saved one. **/clear-learned-skill** in the pane clears those rules (a copy is kept).

## MCP

Kudos Agent is an MCP **client** only: it does not come with an MCP server, does not install or run one by itself, and does not offer its own tools to other programs. You choose the servers it connects to — it starts or reaches a server only after you add it here and switch it on.

![Settings › MCP with a server added](images/settings-mcp.png)

An MCP server gives the agent more tools. It is a program on this computer, or a service at a web address. Every call of its tools asks for your approval. MCP servers need a Pro or Unlimited license; with a Basic license the tab is greyed out and the servers you added before are kept but not started. **Add server** opens the editor; **Test** starts the server and shows its tools, whether it connected and the MCP version in use.

In the editor, leave **MCP version** on *Auto* for most servers; **Test** there tries the values before you save them.

![Settings › MCP › Add server](images/settings-mcp-edit.png)

The box on a server's card — **Start this server in new chats** — is on at first. Turn it off to keep a server in the list without starting it.

### Which MCP version does a server use?

You do not need to know it: *Auto* works for almost every server, and the other fields are the same for every version. To find out — also for another company's server:

1. Add the server as its documentation says, leave **MCP version** on *Auto* and press **Test**. The result names the version in use, for example "MCP 2025-11-25".
2. To check that it supports the newest version, choose *2026-07-28* and press **Test** again: it connects, or says why not. (With *Auto*, a server that takes more than 5 seconds to answer can end up on an earlier version.)

   ![A server that does not support the chosen MCP version](../../fusion/manual/images/settings-mcp-version.png)

   This server supports only 2025-11-25: press **Edit** and set **MCP version** back to *Auto*.

Before you install a server:

- Look in its documentation, README or release notes for a date such as `2026-07-28` or `2025-11-25` — MCP versions are dates ("MCP 2.0" is an informal name for 2026-07-28).
- If its source is public, see which MCP library it uses (for example in `package.json` or `pyproject.toml`) and look up in that library's release notes which MCP versions it supports.
- Otherwise ask its vendor which MCP protocol version it supports.

The server's own version number is something else: a server "v2.0" does not necessarily support the newest MCP version. For an older server that starts slowly, choose *2025-11-25*: the add-in then does not try the newest version first.

### A server on the internet (a web address)

A service on the internet gives you an MCP address (`https://…`). How you add it depends on how the service knows who you are — its documentation says which.

#### With a token, or without a sign-in

![Settings › MCP › Add server with a web address](images/settings-mcp-web.png)

1. Press **Add server** and set **Connection** to *A web address*.
2. **Web address**: the MCP address from the service's documentation. It starts with `https://`; `http://` is accepted only for this computer and your own network.
3. **Headers**: what the documentation asks for, one per line. Do not type the token itself: write a name of your choice in its place, for example `Authorization: Bearer ${TICKETS_TOKEN}`. Leave **Headers** empty if the service needs none.
4. **Token**: says whether a token is registered under that name. If not, open **Command Prompt** (or PowerShell) as yourself — not as administrator — run the command shown there, paste the token at the password prompt (nothing is shown) and press Enter.
5. Press **Test**, then **Save**, and start a new chat.

The token is kept like a vendor's API key ([Registering the API key](04-models.md#registering-the-api-key)): in the **Windows Credential Manager** of your Windows user, or in an environment variable with the same name — never in the add-in's files.

- To change the token, run the same command again.
- To remove it, run `cmdkey /delete:kudos-dotnet-agent/TICKETS_TOKEN` (with your name), or remove the entry in **Control Panel → Credential Manager → Windows Credentials**.
- 3ds Max reads environment variables when it starts: restart it after you set one.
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

![Settings › A2A](images/settings-a2a.png)

1. Turn the server on — it listens on this computer only (`127.0.0.1`; another computer reaches it through an ssh tunnel, shown under **Connecting**). It introduces itself as `kudos-3dsmax`.
2. **Port** — where it listens. Kudos Agent for Revit, Inventor, AutoCAD, Civil 3D, Fusion, Navisworks and 3ds Max use the same default port: if more than one serves A2A on one computer, give each another port.
3. **Connecting** — how another agent connects: on this computer, or from another one through the ssh tunnel shown there.

Conversations from another agent show in the pane — the question is marked **A2A Client request** — and their approvals come to you. A question that comes while the agent works is answered beside the work, like a message of your own; what reads or changes the scene waits until the work has ended ([Asking](05-asking.md#asking-while-the-agent-works)). A question from another agent runs like your own: a failed script is undone, the skill is fixed (you approve the rule) and the question is asked again ([Fix the Skill](06-fix-the-skill.md)). The other agent gets one reply — the answer, or why there is none, so it can ask in other words.

## Agent

![Settings › Agent, the upper part](images/settings-agent.png)

![Settings › Agent, further down: the API documentation](images/settings-api.png)

![Settings › Agent, further down: the limits](images/settings-limits.png)

1. **Script language** — what the agent writes its scripts in: C# (the default), MAXScript or Python. Choose the one you can read, or want to keep. Each language has its own bundled skill and its own learned rules. The choice applies from the next new chat; a conversation keeps its language.
2. **Compress long conversations** — older messages are summarized before the context is full, so a long conversation can go on.
3. **Show the model's thinking** — the Thinking rows in the pane ([Asking](05-asking.md#seeing-how-the-agent-thinks)).
4. **Send API descriptions to vendors' models** (off by default): when the agent looks up 3ds Max's API (`max_api_lookup`, for C#), a local model or a llama.cpp server gets the descriptions of the installed API documentation; Claude and the other vendors' models get the API's names and types only. Before turning it on, check that the documentation's license allows sending its text to that service. From the next new chat.
5. **Limits** — **Script run time** — how long one script may run (30 seconds at first; 3ds Max waits meanwhile). Rendering a picture has its own limit of 30 minutes. **Tool calls per chat** limits a conversation. **Time per question** (5–60 minutes, default 5), **Time per plan step** (5–60, default 5) and **Time per plan** (30–240, default 30) — how long the agent may work before it is stopped; give a model on your own computer more. **Questions per request** — how often the agent may ask you something before it goes on (empty = no limit, 0 = never; [When the agent asks you](05-asking.md#when-the-agent-asks-you)). Further down — when a script fails ([Fix the Skill](06-fix-the-skill.md)): **Attempts per question** (1–5, default 3), **Fix the skill automatically** (on by default), **Fix the skill steps** (1–16, default 8), **Stop a repeated thought** (2–10, default 4) and the **Fix the skill request** (folded) — **Restore the built-in text** puts it back.
6. **Reset to defaults** puts the tab's values back; **Save** keeps them.

### When a long conversation is compressed

The defaults fit most work. The box above the fields shows what they mean for the model in use.

![Settings › Agent: the fields for compressing a conversation](images/settings-compression.png)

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

![About this extension with an evaluation license](images/about-evaluation.png)

The product and its version, then four buttons — **User manual** (this manual), **License agreement**, **Privacy policy** (what leaves this computer and when; opens in your browser) and **Third-party notices** — the trademark notice, and the license: see [License](03-license.md).

1. The edition and the owner of the license, as in the pane's header.
2. The last day of the license and the days left.
3. The edition; what it includes is listed below it.
4. Where the license is kept.

> **Built with the SDK** — the instructions are the SDK session's instructions; skills, MCP servers, A2A, compression and limits are SDK configuration (`kudos-agent.json` keys) that the add-in edits for you. See [Configuration](../../../CONFIGURATION.md), [Skills guide](../../../SKILLS-GUIDE.md), [Tools — MCP integration](../../../TOOLS.md#mcp-integration), [A2A](../../../A2A.md).
