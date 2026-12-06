# Kudos Agent for Autodesk® Revit® (Evaluation)

An application built on Kudos Agent SDK: an AI agent add-in that runs **inside Autodesk Revit 2027**. This page describes the add-in; it is available for evaluation.

## Download

| What | Download | Then |
|---|---|---|
| The add-in | [KudosAgent-1.0.0-Revit2027.zip](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/download/revit-agent-v1.0.0/KudosAgent-1.0.0-Revit2027.zip) | [Installing for evaluation](INSTALL.md) — extract it, run `Install.cmd`, start Revit 2027 |
| The evaluation License Key (30 days) | [kudos-evaluation.license](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/download/revit-agent-v1.0.0/kudos-evaluation.license) | [License Key](manual/03-license.md) — install it in **⚙ Settings → About this extension → Install key…** |

Both are on the [release page](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/tag/revit-agent-v1.0.0), with the SHA-256 of the zip and the key's last day. A new evaluation key is posted there before the current one ends — the links above stay the same. The key also works for Kudos Agent for Autodesk® Inventor® and AutoCAD®.

You need Windows 10 or 11, Revit 2027 and a model: a local one on an NVIDIA GPU, a llama.cpp server or a model vendor's API key ([what you need](INSTALL.md#1-what-you-need)).

## Documentation

- [User manual](manual/README.md) (with screenshots) · [Installing for evaluation](INSTALL.md) · [Built with Kudos Agent SDK](BUILT-WITH-SDK.md) — which SDK part is behind each feature
- **Demo video:** https://www.youtube.com/watch?v=JokgPIHajRs — Claude Code on another computer asks the agent inside Revit over A2A

---

## What It Does

You ask in a chat pane docked in Revit. The agent reads the open model, writes Revit API C# code, runs it inside Revit after you approve it, and answers with a table.

For example, asked "How many structural columns are on each level of this model? Answer with a Markdown table.":

1. The agent reads the model (levels, grids, element counts per category)
2. It writes C#. When a try uses a property the current Revit API no longer has, it fails to compile and the agent fixes it on its own
3. Only code that compiles reaches the approval card; the user reads it and presses Approve
4. The code runs inside Revit and the agent answers with a per-level table

## Highlights

- **The LLM runs inside the Revit process** (local model — the model data is not sent anywhere)
- **Every script runs only after the user approves it**; code that changes the model runs in one transaction — one step of Revit's **Undo**, which the agent also undoes when you ask — and is rolled back on error
- **Runaway scripts are stopped** (infinite loops, deep recursion) so Revit does not crash
- **The agent checks the Revit API on the computer before writing code**: types, members and their documentation, from the Revit installed there, with no approval needed
- **Answers render as Markdown** in the pane — tables with copy as Markdown / Excel
- The agent can look at the active view as an image (for models that accept images)

## The Chat Pane

- **Send / Stop on one button**: Esc also stops the answer. Questions typed while the agent works wait in a queue and are sent in turn; Stop puts them back in the input
- **Past questions**: ↑ in an empty input lists them (kept across Revit sessions), Tab puts one back in the input
- **Images and PDF**: attach with the 📎 button or drop files on the pane; thumbnails show above the input (✕ removes one) and in the question. Images go to models that accept them; a PDF is given to the agent by its path
- **Slash commands**: `/new` (new conversation), `/compact [focus]` (summarize the conversation so far to free context), `/settings`, `/skills`, `/clear-learned-skill` (clear the rules Fix the skill learned — a copy is kept), `/help`
- **Under the input**: the model in use and the tokens of the conversation
- **Answers only from attempts without a failed script**: a failed script stops the attempt and undoes its changes; **Fix the skill** looks up the API, proposes a rule (you approve it) and the question is asked again — up to 3 attempts. The rule is saved to your own skill only after it worked
- **Approvals**: an approval card shows the full code before it runs. A bypass mode (shown in a warning colour) grants every approval without asking, for a trusted session

## Settings

- **Models**: local GGUF models in Revit's process or remote models (Anthropic, OpenAI, Azure OpenAI, Google Gemini, Amazon Bedrock, an OpenAI-compatible server such as llama.cpp). API keys are not entered in the add-in: they are read from the environment or the OS secret store
- **Instructions**: add to or replace the agent's instructions
- **Skills**: the bundled Revit C# skill plus your own skills, each on or off (editing a bundled skill saves your own copy)
- **MCP**: your MCP servers (add, edit, test, on / off)
- **Agent**: conversation compression (when and how much to keep), loop guards, attachment limits and the script time limit — defaults follow the selected model
- **A2A**: let another agent (for example Claude Code on another computer, through an ssh tunnel) ask this agent over A2A. Off by default and on `127.0.0.1` only; its conversations show in the pane one at a time with yours, and its scripts wait for approval there like yours (Unlimited edition)
- **Editions**: Basic (everything with the in-process model and OpenAI-compatible servers — changing the model, images, Fix the skill, skills, bypass, MCP), Pro (+ Claude and the other vendors' models) and Unlimited (+ A2A) — set by the License Key; what an edition lacks stays visible with the edition it needs
- **About this extension**: the product, its versions and copyright, the license agreement, and the License Key in use — its last day and days left; the header warns from 30 days before it (from 7 days before for a key of a month or less, such as the evaluation key). Install key… checks a key and keeps it in the Windows Credential Manager of your Windows user

## What the SDK Provides

The add-in passes Revit-specific tools (reading the model, running C#, placing a column, capturing the view) to the SDK in place of its general-purpose tools. The SDK handles the agent loop, approvals, the local LLM and the session records.

## Demo Setup

- Autodesk Revit 2027, sample model "Snowdon Towers Sample Structural" (not saved)
- Kudos Agent SDK 1.0.0
- Qwen4 35B-A3B (4-bit GGUF) through LLaMASharp / llama.cpp (CUDA) on 2 × NVIDIA GeForce RTX 3090
  (the demo video was recorded with an earlier example model; the pictures on these pages use Qwen4)
- .NET 10, C# scripting with Roslyn, Microsoft Agent Framework

---

Autodesk and Revit are registered trademarks or trademarks of Autodesk, Inc. in the USA and other countries. This add-in is not affiliated with or endorsed by Autodesk.
