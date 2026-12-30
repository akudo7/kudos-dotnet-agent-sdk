# Kudos Agent for Autodesk® 3ds Max®

An application built on Kudos Agent SDK: an AI agent add-in that works **inside Autodesk 3ds Max 2027 on Windows**. This page describes the add-in.

**Made for AEC:** the add-in's skills — what the agent knows about working in 3ds Max — are written for architecture, engineering and construction: buildings from floor plans, models that come from Revit, and pictures of buildings. They are not written for games, film or character work.

## Download

| What | Download | Then |
|---|---|---|
| The add-in | coming soon | [Installation](INSTALL.md) |
| The evaluation license (14 days) | Click **Request by e-mail** in **⚙ Settings → About this extension** and send the message that opens — the license comes back by e-mail | [License](manual/03-license.md) — install it with **Install key…** in the same tab |

**Coming soon:** the 3ds Max add-in is not available for download yet. The evaluation license includes every feature for 14 days and works only on the PC you registered.

You need Windows 10 or 11, 3ds Max 2027 and a model: a local model, a llama.cpp server on this or another computer, or a model vendor's API key ([what you need](INSTALL.md#1-what-you-need)).

## Documentation

- [User manual](manual/README.md) (with screenshots) · [Installation](INSTALL.md) · [Built with Kudos Agent SDK](BUILT-WITH-SDK.md) — which SDK part is behind each feature
- **Demo video:** https://www.youtube.com/watch?v=JokgPIHajRs — Claude Code on another computer asks the agent over A2A (shown with Kudos Agent for Autodesk® Revit® — the 3ds Max add-in has the same pane and A2A)

---

## What It Does

You ask in a pane docked in 3ds Max's window. The agent reads the open scene with its own tools, writes a script — C#, MAXScript or Python — for anything else, runs it inside 3ds Max after you approve it, and reports the result.

![Autodesk's sample Snowdon Towers with a street and a lawn that the agent made, in 3ds Max with the Kudos Agent pane](manual/images/3dsmax-window.png)

For example, asked to make a 3D model from the floor plan (DXF) of a two-storey house:

1. The agent loads its skill for building work, reads the layers of the drawing and proposes a plan: floors, walls, doors, windows and roof, with every height it had to assume marked "(assumed)"
2. The user reads the plan on the approval card and presses Approve once
3. The agent builds step by step, then compares each storey with the drawing and corrects what differs
4. The agent answers with a table of what it made

A script that changes the scene runs as one step of 3ds Max's **Undo**, named after the change — and "Undo that change." makes the agent undo it.

## Highlights

- **Skills made for AEC**: walls with openings, storeys, slabs and roofs from a DXF floor plan; the materials of a model from Revit turned into materials the renderer can draw; pictures of buildings with sun, sky, lamps, ground and a level camera. **Not covered:** animation, rigging, characters, particles, and assets for games or film — the agent can write a script for them, but no bundled skill guides it there and it has not been tested. You can add a skill of your own
- **The scene changes only after the user approves**: an approval card shows the script's full code, or the plan of work in several steps. A script that changes the scene runs as one Undo step and is taken back on error. After a failed script, the next one may be tried out before its card — the trial is always taken back
- **One approval for work of several steps**: a building is approved once as a plan and then made step by step; a step that fails is written again and the steps before it stay. A step that changes what was in the scene before, or that writes a file, still asks — so a picture needs several more approvals
- **Three script languages**: C# (3ds Max's .NET API, the default), MAXScript or Python, each with its own bundled skill
- **Read-only tools** answer common questions without a script: the scene's overview, objects by name, type or selection, their properties, and the materials
- **What was made is measured**: sizes and places in metres, and what hangs in the air, is there twice or stands inside another object
- **The agent looks at the view and at its renderings**: with a model that takes images, it checks the result of a change
- **Runaway scripts are stopped** so 3ds Max does not hang
- **Answers render as Markdown** in the pane, tables included, with a **Copy** button for the whole answer

![The card of a plan: a picture of a room, with what the agent assumed](manual/images/plan-card.png)

## The Chat Pane

![The pane next to Snowdon Towers: a question, the agent's work, and a plan that waits for approval](manual/images/pane-modeling.png)

- **Send / Stop on one button**: Esc also stops the answer. What you ask while the agent works is answered at once, beside the work; what reads or changes the scene runs after it. Stop puts the waiting messages back in the input
- **Past questions**: ↑ in an empty input lists them (kept across 3ds Max sessions), Tab puts one back in the input
- **Images and PDF**: attach with the 📎 button; chips show above the input (✕ removes one) and in the question. Images go to models that accept them; a PDF is given to the agent by its path
- **Slash commands**: `/new` (new conversation), `/compact [focus]` (summarize the conversation so far to free context), `/settings`, `/skills`, `/clear-learned-skill` (clear the rules Fix the skill learned — a copy is kept), `/help`
- **Under the input**: the model in use and the tokens of the conversation
- **Answers only from attempts without a failed script**: a failed script stops the attempt and undoes its changes; **Fix the skill** proposes a rule (you approve it) and the question is asked again — up to 3 attempts. The rule is saved to your own skill only after it worked. Inside an approved plan, only the failed step is written again
- **Approvals**: an approval card shows the full code before it runs, or the plan of work in several steps. A bypass mode (shown in a warning colour) grants every approval without asking, for a trusted session

## Settings

![Settings › Models: one model in use, one marked Work model](manual/images/models-use-for-work.png)

- **Models**: local GGUF models, a llama.cpp server or another OpenAI-compatible server, or remote models (Anthropic, OpenAI, Google Gemini). API keys are not entered in the add-in: they are read from the environment or the OS secret store
- **Instructions**: add to or replace the agent's instructions
- **Skills**: the bundled AEC skills plus your own skills, each on or off (editing a bundled skill saves your own copy)
- **MCP**: your MCP servers (add, edit, test, on / off) — the add-in is an MCP client only and comes with no server
- **Agent**: the script language (C#, MAXScript or Python), conversation compression, showing the model's thinking, whether the API's descriptions go to vendors' models, and limits — how long one script may run, tool calls per chat, attempts per question when a script fails
- **A2A**: let another agent (for example Claude Code on another computer, through an ssh tunnel) ask this agent over A2A. Off by default and on `127.0.0.1` only; its conversations show in the pane, and its scripts wait for approval there like yours (Unlimited edition)
- **Two models in one request**: on or off with a switch under the input box — on, the model in use plans and helps, and a second, less expensive model carries the request out (Unlimited edition)
- **Editions**: Basic (everything with local models and llama.cpp servers — changing the scene, images, Fix the skill, skills, bypass), Pro (+ Claude and the other vendors' models, and MCP servers) and Unlimited (+ A2A, and two models in one request) — set by the license; what an edition lacks stays visible with the edition it needs
- **About this extension**: the product, its versions and copyright, the license agreement, the License Key in use — its last day and days left. Install key… checks a key and keeps it in the Windows Credential Manager of your Windows user

## What the SDK Provides

The add-in runs in 3ds Max's own process on .NET 10, with the SDK inside, and shows the HTML pane in a docked window. The add-in passes its own tools (reading the scene, making a simple object, looking up 3ds Max's API, looking at the view, running scripts in 3ds Max, undoing and redoing its own changes) to the SDK in place of its general-purpose tools. The SDK handles the agent loop, approvals, the model connection and the session records.

## Demo Setup

- Autodesk 3ds Max 2027 on Windows with Revit's sample model Snowdon Towers, brought in as FBX
- Kudos Agent SDK 1.0.0
- Claude Opus 5.6 (Anthropic) or Qwen4 35B-A3B (4-bit GGUF) on a llama.cpp server with 2 × NVIDIA GeForce RTX 3090
- .NET 10, Microsoft Agent Framework

---

Autodesk, 3ds Max and Revit are registered trademarks or trademarks of Autodesk, Inc. in the USA and other countries. This add-in is not affiliated with or endorsed by Autodesk.
