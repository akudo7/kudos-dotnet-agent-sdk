# Kudos Agent for Autodesk® Inventor® — User Manual

Version 1.0.0 · Autodesk Inventor 2027 · [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md)

Kudos Agent is an AI agent inside Inventor: you tell it in a chat pane what to do with the open part, assembly or drawing, the agent writes Inventor API C# code, runs it after you approve it, and reports the result — often with a table.

[![Inventor with the Kudos Agent pane: an assembly and the agent's answer as a table](images/inventor-window.png)](https://www.youtube.com/watch?v=JokgPIHajRs)

**Demo video (YouTube):** https://www.youtube.com/watch?v=JokgPIHajRs — Claude Code on another computer asks the agent over A2A; a local LLM writes C# code, runs it inside the host application, and the table comes back. The video shows Kudos Agent for Revit: the Inventor add-in has the same pane and the same A2A ([A2A in Settings](07-settings.md)).

## Download

| What | Download | Then |
|---|---|---|
| The add-in | [KudosAgent-1.0.0-Inventor2027.zip](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/download/inventor-agent-v1.0.0/KudosAgent-1.0.0-Inventor2027.zip) | [Installation](02-install.md) — extract it, run `Install.cmd`, unblock it once in Inventor |
| The evaluation license (14 days) | Request it by e-mail from the pane's settings — the license comes back by e-mail | [License](03-license.md) — install it in the pane's settings |

The add-in is on the [release page](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/tag/inventor-agent-v1.0.0) with the SHA-256 of the zip. The evaluation license is issued for one PC: the pane's settings make the request with the PC's registration code, after installing ([License](03-license.md)). The key also works for Kudos Agent for Revit.

## Contents

1. [Overview](01-overview.md) — the pane and what the agent can do
2. [Installation](02-install.md) — download, install, unblock, first start
3. [License](03-license.md) — the evaluation license, buying licenses, licenses for several PCs and the About screen
4. [Models](04-models.md) — a local model, a llama.cpp server or a vendor's model
5. [Asking](05-asking.md) — questions, approvals, tables, undo, attachments, past questions, commands
6. [Fix the Skill](06-fix-the-skill.md) — a failed script: the attempt undone, a rule learned, the question asked again
7. [Settings](07-settings.md) — instructions, skills, MCP, A2A, agent options
8. [Editions](08-editions.md) — what Basic, Pro and Unlimited include
9. [Troubleshooting](09-troubleshooting.md)

Each chapter ends with **Built with the SDK**: the part of Kudos Agent SDK the feature comes from.

## Reporting a problem

Report problems with the add-in — an error, a wrong answer, an installation that fails — on [GitHub Issues](https://github.com/akudo7/kudos-dotnet-agent-sdk/issues) (a GitHub account is needed). Please include:

- the version (⚙ → About this extension) and your Inventor version
- what you did, what you expected and what happened — the question you asked, and a screenshot of the pane if it helps
- the end of the add-in's log, `%LocalAppData%\Kudos\InventorAgent\addin.log`

Issues are public: never paste a license file, an API key, or anything from your documents you may not share.

## Contact

Questions about Kudos Agent for Autodesk® Inventor®, a commercial license (Basic, Pro or Unlimited), a license after the evaluation, or anything you do not want to post publicly: write to [akirakudo911@gmail.com](mailto:akirakudo911@gmail.com) (Akira Kudo).
