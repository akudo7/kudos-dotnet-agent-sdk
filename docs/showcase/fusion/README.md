# Kudos Agent for Autodesk® Fusion® (Evaluation)

An application built on Kudos Agent SDK: an AI agent add-in that works **inside Autodesk Fusion on Windows**. This page describes the add-in; it will be available for evaluation.

**Windows only for now:** the add-in is for Autodesk Fusion on Windows. A version for Fusion on the Mac is under consideration.

## Download

| What | Download | Then |
|---|---|---|
| The add-in | coming soon | [Installing for evaluation](INSTALL.md) |
| The evaluation license (14 days) | Click **Request by e-mail** in **⚙ Settings → About this extension** and send the message that opens — the license comes back by e-mail | [License](manual/03-license.md) — install it with **Install key…** in the same tab |

**Coming soon:** the Fusion add-in is not available for download yet. The evaluation license includes every feature for 14 days, works only on the PC you registered, and also works for Kudos Agent for Autodesk® Revit®, Inventor®, AutoCAD® and Civil 3D®.

You need Windows 10 or 11, Autodesk Fusion and a model: a llama.cpp server on this or another computer, or a model vendor's API key ([what you need](INSTALL.md#1-what-you-need)).

## Documentation

- [User manual](manual/README.md) (with screenshots) · [Installing for evaluation](INSTALL.md) · [Built with Kudos Agent SDK](BUILT-WITH-SDK.md) — which SDK part is behind each feature
- **Demo video:** https://www.youtube.com/watch?v=JokgPIHajRs — Claude Code on another computer asks the agent over A2A (shown with Kudos Agent for Autodesk® Revit® — the Fusion add-in has the same pane and A2A)

---

## What It Does

You ask in a palette docked on the right edge of Fusion's window. The agent reads the open design, writes Python against Fusion's API, runs it inside Fusion after you approve it, and reports the result.

For example, asked "How many occurrences are placed at the top level of this design? Show them by component in a table.":

1. The agent reads the design with read-only tools (its units, components, bodies and parameters)
2. When the tools do not answer it, it looks up Fusion's API — the classes and members of the Fusion installed on this PC — and writes Python; the script reaches the approval card
3. The user reads the card and presses Approve; the script runs inside Fusion, on Fusion's main thread
4. The agent answers with a table (on Fusion's sample design BK2-12-ASSEMBLY: 13 occurrences of 10 components)

A change to the design is shown on an approval card first; each approved change runs as one Fusion command — one step of Fusion's **Undo**, named after the script — and "Undo that change." makes the agent undo it.

## Highlights

- **Every script runs only after the user approves it**; a script that changes the design runs as one Fusion command — one Undo step — and is rolled back on error
- **Runaway scripts are stopped** so Fusion does not hang
- **The agent checks Fusion's API before writing code**: the classes and members of the Fusion installed here (`adsk.core`, `adsk.fusion`, `adsk.cam`, `adsk.sim`), with no approval needed
- **Bundled skills** for Fusion's Python API — design, CAM, simulation and electronics
- **Answers render as Markdown** in the palette — tables with a Copy button
- The agent can look at the active view as an image (for models that accept images)
- **No model inside Fusion**: the model runs in a llama.cpp server next to Fusion (on this PC or on your network) or at a model vendor's service

## The Chat Pane

- **Send / Stop on one button**: Esc also stops the answer. Questions typed while the agent works wait in a queue and are sent in turn; Stop puts them back in the input
- **Past questions**: ↑ in an empty input lists them (kept across Fusion sessions), Tab puts one back in the input
- **Images and PDF**: attach with the 📎 button; chips show above the input (✕ removes one) and in the question. Images go to models that accept them; a PDF is given to the agent by its path
- **Slash commands**: `/new` (new conversation), `/compact [focus]` (summarize the conversation so far to free context), `/settings`, `/skills`, `/clear-learned-skill` (clear the rules Fix the skill learned — a copy is kept), `/help`
- **Under the input**: the model in use and the tokens of the conversation
- **Answers only from attempts without a failed script**: a failed script stops the attempt and undoes its changes; **Fix the skill** looks up the API, proposes a rule (you approve it) and the question is asked again — up to 3 attempts. The rule is saved to your own skill only after it worked
- **Approvals**: an approval card shows the full code before it runs. A bypass mode (shown in a warning colour) grants every approval without asking, for a trusted session
- **Home screen and designs**: Fusion closes palettes when you move between its Home screen and a design; the add-in opens the pane again by itself and the conversation goes on

## Settings

- **Models**: a llama.cpp server or another OpenAI-compatible server, or remote models (Anthropic, OpenAI, Google Gemini). API keys are not entered in the add-in: they are read from the environment or the OS secret store. The add-in comes without a model: add one here
- **Instructions**: add to or replace the agent's instructions
- **Skills**: the bundled Python skills plus your own skills, each on or off (editing a bundled skill saves your own copy)
- **MCP**: your MCP servers (add, edit, test, on / off) — the add-in is an MCP client only and comes with no server
- **Agent**: conversation compression, showing the model's thinking, and limits — how long one script may run, tool calls per chat, attempts per question when a script fails
- **A2A**: let another agent (for example Claude Code on another computer, through an ssh tunnel) ask this agent over A2A. Off by default and on `127.0.0.1` only; its conversations show in the pane one at a time with yours, and its scripts wait for approval there like yours (Unlimited edition)
- **Editions**: Basic (everything with a llama.cpp server and other OpenAI-compatible servers — changing the design, images, Fix the skill, skills, bypass), Pro (+ Claude and the other vendors' models, and MCP servers) and Unlimited (+ A2A) — set by the license (the evaluation license has every feature for 14 days and also works in the other Kudos Agent products); what an edition lacks stays visible with the edition it needs
- **About this extension**: the product, its versions and copyright, the license agreement, the License Key in use — its last day and days left (the header warns from 30 days before it, from 7 days before for a key of a month or less, such as the evaluation key). Install key… checks a key and keeps it in the Windows Credential Manager of your Windows user

## What the SDK Provides

The add-in is a Fusion add-in in Python that starts a .NET process with the SDK inside and connects the HTML pane to it over this computer only (`127.0.0.1`, with a token). The add-in passes its own tools (reading the design's units, components, bodies and parameters, setting a parameter, looking up Fusion's API, running Python in Fusion, undoing and redoing its own changes, capturing the view) to the SDK in place of its general-purpose tools. The SDK handles the agent loop, approvals, the model connection and the session records.

## Demo Setup

- Autodesk Fusion on Windows with its sample design BK2-12-ASSEMBLY (3D Scanned Suspension)
- Kudos Agent SDK 1.0.0
- Qwen4 35B-A3B (4-bit GGUF) in a llama.cpp server (CUDA) on 2 × NVIDIA GeForce RTX 3090
- .NET 10, Python in Fusion, Microsoft Agent Framework

---

Autodesk and Fusion are registered trademarks or trademarks of Autodesk, Inc. in the USA and other countries. This add-in is not affiliated with or endorsed by Autodesk.
