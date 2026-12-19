# Kudos Agent for Autodesk® Civil 3D® (Evaluation)

An application built on Kudos Agent SDK: an AI agent add-in that runs **inside Autodesk Civil 3D 2027**. This page describes the add-in; it is available for evaluation.

## Download

| What | Download | Then |
|---|---|---|
| The add-in | `KudosAgent-1.0.0-Civil3D2027.zip` (coming soon) | [Installing for evaluation](INSTALL.md) — extract it, run `Install.cmd`, start Civil 3D 2027 |
| The evaluation license (14 days) | Click **Request by e-mail** in **⚙ Settings → About this extension** and send the message that opens — the license comes back by e-mail | [License](manual/03-license.md) — install it with **Install key…** in the same tab |

**Coming soon:** the Civil 3D add-in is not available for download yet. Its download and the evaluation license open when its release is published. The release page will list the zip with its SHA-256. The evaluation license includes every feature for 14 days, works only on the PC you registered, and also works for Kudos Agent for Autodesk® Revit®, Inventor® and AutoCAD®.

You need Windows 11, Civil 3D 2027 and a model: a local one on an NVIDIA GPU, a llama.cpp server or a model vendor's API key ([what you need](INSTALL.md#1-what-you-need)).

## Documentation

- [User manual](manual/README.md) (with screenshots) · [Installing for evaluation](INSTALL.md) · [Built with Kudos Agent SDK](BUILT-WITH-SDK.md) — which SDK part is behind each feature
- **Demo video:** https://www.youtube.com/watch?v=JokgPIHajRs — Claude Code on another computer asks the agent over A2A (shown with Kudos Agent for Autodesk® Revit® — the Civil 3D add-in has the same pane and A2A)

---

## What It Does

You ask in a palette docked in Civil 3D. The agent reads the open drawing, writes Civil 3D and AutoCAD .NET API C# code, runs it inside Civil 3D after you approve it, and reports the result.

For example, asked "List the alignments in this drawing with their length and station range. Show a table.":

1. The agent reads the drawing with read-only tools (the drawing's units and layouts, its layers, entities by kind, layer or block)
2. When the tools do not answer it — alignments are Civil 3D objects — it looks up the Civil 3D and AutoCAD .NET API and writes C#; only code that compiles reaches the approval card
3. The user reads the card and presses Approve; the code runs inside Civil 3D
4. The agent answers with a table of the alignments (on Civil 3D's tutorial drawing `Intro-1.dwg`: First Street and Second Street)

A change to the drawing is shown on an approval card first; each approved change is one step of Civil 3D's **Undo**, and "Undo that change." makes the agent undo it.
## Highlights

- **The LLM runs inside the Civil 3D process** (local model — the model data is not sent anywhere)
- **Every script runs only after the user approves it**; code that changes the drawing runs in one transaction — one Undo step — and is rolled back on error
- **Runaway scripts are stopped** (infinite loops, deep recursion) so Civil 3D does not crash
- **The agent checks the .NET API before writing code**: the types and members Civil 3D loaded, with no approval needed — and their descriptions once you get Autodesk's AutoCAD and Civil 3D .NET API reference from nuget.org with one button (Settings → About)
- **Answers render as Markdown** in the palette — tables with copy as Markdown / Excel
- The agent can look at the active view as an image (for models that accept images)

## The Chat Pane

- **Send / Stop on one button**: Esc also stops the answer. Questions typed while the agent works wait in a queue and are sent in turn; Stop puts them back in the input
- **Past questions**: ↑ in an empty input lists them (kept across Civil 3D sessions), Tab puts one back in the input
- **Images and PDF**: attach with the 📎 button or drop files on the pane; thumbnails show above the input (✕ removes one) and in the question. Images go to models that accept them; a PDF is given to the agent by its path
- **Slash commands**: `/new` (new conversation), `/compact [focus]` (summarize the conversation so far to free context), `/settings`, `/skills`, `/clear-learned-skill` (clear the rules Fix the skill learned — a copy is kept), `/help`
- **Under the input**: the model in use and the tokens of the conversation
- **Answers only from attempts without a failed script**: a failed script stops the attempt and undoes its changes; **Fix the skill** looks up the API, proposes a rule (you approve it) and the question is asked again — up to 3 attempts. The rule is saved to your own skill only after it worked
- **Approvals**: an approval card shows the full code before it runs. A bypass mode (shown in a warning colour) grants every approval without asking, for a trusted session

## Settings

- **Models**: local GGUF models in Civil 3D's process or remote models (Anthropic, OpenAI, Google Gemini, an OpenAI-compatible server such as llama.cpp). API keys are not entered in the add-in: they are read from the environment or the OS secret store. The add-in comes without a model: add one here
- **Instructions**: add to or replace the agent's instructions
- **Skills**: the bundled C# skill plus your own skills, each on or off (editing a bundled skill saves your own copy)
- **MCP**: your MCP servers (add, edit, test, on / off)
- **Agent**: conversation compression (when and how much to keep), loop guards, attachment limits and the script time limit — defaults follow the selected model
- **A2A**: let another agent (for example Claude Code on another computer, through an ssh tunnel) ask this agent over A2A. Off by default and on `127.0.0.1` only; its conversations show in the pane one at a time with yours, and its scripts wait for approval there like yours (Unlimited edition)
- **Editions**: Basic (everything with the in-process model and OpenAI-compatible servers — changing the drawing, images, Fix the skill, skills, bypass), Pro (+ Claude and the other vendors' models, and MCP servers) and Unlimited (+ A2A) — set by the license (the evaluation license has every feature for 14 days and also works in the other Kudos Agent products); what an edition lacks stays visible with the edition it needs
- **About this extension**: the product, its versions and copyright, the license agreement, the License Key in use — its last day and days left (the header warns from 30 days before it, from 7 days before for a key of a month or less, such as the evaluation key) — and the **API documentation**: Get… downloads Autodesk's AutoCAD and Civil 3D .NET API reference from nuget.org after you accept Autodesk's license. Install key… checks a key and keeps it in the Windows Credential Manager of your Windows user

## What the SDK Provides

The add-in passes its own tools (reading the drawing's alignments, surfaces and other Civil 3D objects, its layers, entities and their properties, inserting a block, looking up the .NET API, running C# in Civil 3D's application context, capturing the view) to the SDK in place of its general-purpose tools. The SDK handles the agent loop, approvals, the local LLM and the session records.

## Demo Setup

- Autodesk Civil 3D 2027 with its tutorial drawing `Intro-1.dwg` (alignments First Street and Second Street)
- Kudos Agent SDK 1.0.0
- Qwen4 35B-A3B (4-bit GGUF) through LLaMASharp / llama.cpp (CUDA) on 2 × NVIDIA GeForce RTX 3090
- .NET 10, C# scripting with Roslyn, Microsoft Agent Framework

---

Autodesk, AutoCAD and Civil 3D are registered trademarks or trademarks of Autodesk, Inc. in the USA and other countries. This add-in is not affiliated with or endorsed by Autodesk.
