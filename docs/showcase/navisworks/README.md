# Kudos Agent for Autodesk® Navisworks® (Evaluation)

An application built on Kudos Agent SDK: an AI agent add-in that works **inside Autodesk Navisworks Manage and Navisworks Simulate 2027 on Windows**. This page describes the add-in; it will be available for evaluation.

## Download

| What | Download | Then |
|---|---|---|
| The add-in | coming soon | [Installing for evaluation](INSTALL.md) |
| The evaluation license (14 days) | Click **Request by e-mail** in **⚙ Settings → About this extension** and send the message that opens — the license comes back by e-mail | [License](manual/03-license.md) — install it with **Install key…** in the same tab |

**Coming soon:** the Navisworks add-in is not available for download yet. The evaluation license includes every feature for 14 days, works only on the PC you registered, and also works for Kudos Agent for Autodesk® Revit®, Inventor®, AutoCAD®, Civil 3D® and Fusion®.

You need Windows 10 or 11, Navisworks Manage or Simulate 2027 and a model: a local model, a llama.cpp server on this or another computer, or a model vendor's API key ([what you need](INSTALL.md#1-what-you-need)).

## Documentation

- [User manual](manual/README.md) (with screenshots) · [Installing for evaluation](INSTALL.md) · [Built with Kudos Agent SDK](BUILT-WITH-SDK.md) — which SDK part is behind each feature
- **Demo video:** https://www.youtube.com/watch?v=JokgPIHajRs — Claude Code on another computer asks the agent over A2A (shown with Kudos Agent for Autodesk® Revit® — the Navisworks add-in has the same pane and A2A)

---

## What It Does

You ask in a pane docked on the right edge of Navisworks' window. The agent reads the open model with its own tools, writes C# against Navisworks' .NET API for anything else, runs it inside Navisworks after you approve it, and reports the result.

For example, asked "List the saved selection sets of this model with how many items each one holds. Show a table." on Navisworks' sample `enviro-dome.nwd`:

1. The agent reads the model's overview with a read-only tool (two saved selection sets), loads its skill for Navisworks' API and writes a C# script that counts the items of each set; the script reaches the approval card
2. The user reads the card and presses Approve; the script runs inside Navisworks, on Navisworks' main thread
3. The agent answers with a table of the sets and their items

A change to how the model looks — colours, transparency, hiding — is shown on an approval card first, with how many items it changes; each approved change runs as one step of Navisworks' **Undo**, named after the change — and "Undo that change." makes the agent undo it.

## Highlights

- **Every script runs only after the user approves it**; a script that changes the model runs as one Undo step and is rolled back on error
- **Read-only tools** answer common questions without a script: the model's overview, items found by a property, a name or a type, every property of items, and Clash Detective's tests and saved results
- **A tool for how the model looks**: colour, transparency, hide or show the items of a selection set, a property search or the current selection — after one approval card, as one Undo step
- **The agent looks at the view**: with a model that takes images, it sees the view as you do and checks the result of a change
- **Runaway scripts are stopped** so Navisworks does not hang
- **A bundled skill** for Navisworks' .NET API — the model tree, properties, searches, selection sets and viewpoints, colours / transparency / hiding, Clash Detective, units — whose examples are compiled against Navisworks 2027's API
- **Answers render as Markdown** in the pane — tables with a Copy button
- **Local models**: the model can run on this computer, in the add-in's own process next to Navisworks — nothing about your model leaves the computer

## The Chat Pane

- **Send / Stop on one button**: Esc also stops the answer. Questions typed while the agent works wait in a queue and are sent in turn; Stop puts them back in the input
- **Past questions**: ↑ in an empty input lists them (kept across Navisworks sessions), Tab puts one back in the input
- **Images and PDF**: attach with the 📎 button; chips show above the input (✕ removes one) and in the question. Images go to models that accept them; a PDF is given to the agent by its path
- **Slash commands**: `/new` (new conversation), `/compact [focus]` (summarize the conversation so far to free context), `/settings`, `/skills`, `/clear-learned-skill` (clear the rules Fix the skill learned — a copy is kept), `/help`
- **Under the input**: the model in use and the tokens of the conversation
- **Answers only from attempts without a failed script**: a failed script stops the attempt and undoes its changes; **Fix the skill** proposes a rule (you approve it) and the question is asked again — up to 3 attempts. The rule is saved to your own skill only after it worked
- **Approvals**: an approval card shows the full code before it runs. A bypass mode (shown in a warning colour) grants every approval without asking, for a trusted session

## Settings

- **Models**: local GGUF models (with the NVIDIA CUDA Toolkit 13 on NVIDIA GPUs, or on the CPU), a llama.cpp server or another OpenAI-compatible server, or remote models (Anthropic, OpenAI, Google Gemini). API keys are not entered in the add-in: they are read from the environment or the OS secret store
- **Instructions**: add to or replace the agent's instructions
- **Skills**: the bundled C# skill plus your own skills, each on or off (editing a bundled skill saves your own copy)
- **MCP**: your MCP servers (add, edit, test, on / off) — the add-in is an MCP client only and comes with no server
- **Agent**: conversation compression, showing the model's thinking, whether the API's descriptions go to vendors' models, and limits — how long one script may run, tool calls per chat, attempts per question when a script fails
- **A2A**: let another agent (for example Claude Code on another computer, through an ssh tunnel) ask this agent over A2A. Off by default and on `127.0.0.1` only; its conversations show in the pane one at a time with yours, and its scripts wait for approval there like yours (Unlimited edition)
- **Editions**: Basic (everything with local models and llama.cpp servers — changing how the model looks, images, Fix the skill, skills, bypass), Pro (+ Claude and the other vendors' models, and MCP servers) and Unlimited (+ A2A) — set by the license (the evaluation license has every feature for 14 days and also works in the other Kudos Agent products); what an edition lacks stays visible with the edition it needs
- **About this extension**: the product, its versions and copyright, the license agreement, the License Key in use — its last day and days left. Install key… checks a key and keeps it in the Windows Credential Manager of your Windows user

## What the SDK Provides

The add-in is a Navisworks plugin (.NET Framework 4.8) that starts a .NET 10 process with the SDK inside and connects the HTML pane — shown with Navisworks' own WebView2 — to it over this computer only (`127.0.0.1`, with a token). The add-in passes its own tools (reading the model, changing how it looks, looking up Navisworks' API, looking at the view, running C# in Navisworks, undoing and redoing its own changes) to the SDK in place of its general-purpose tools. The SDK handles the agent loop, approvals, the model connection and the session records.

## Demo Setup

- Autodesk Navisworks Manage 2027 on Windows with its sample model `enviro-dome.nwd`
- Kudos Agent SDK 1.0.0
- Qwen4 35B-A3B (4-bit GGUF) as a local model (LLamaSharp, CUDA) on 2 × NVIDIA GeForce RTX 3090
- .NET 10 and .NET Framework 4.8, Microsoft Agent Framework

---

Autodesk and Navisworks are registered trademarks or trademarks of Autodesk, Inc. in the USA and other countries. This add-in is not affiliated with or endorsed by Autodesk.
