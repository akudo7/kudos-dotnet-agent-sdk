# Kudos Agent for Autodesk® Revit® — User Manual

Version 1.0.0 · Autodesk Revit 2027 · [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md)

Kudos Agent is an AI agent inside Revit: you ask about the open model in a chat pane, the agent writes Revit API C# code, runs it after you approve it, and answers — often with a table.

[![Claude Code on another computer asks the agent inside Revit 2027 over A2A: its answer, marked "Sent to the A2A client", and the table Claude Code saved as CSV](images/revit-agent-a2a.png)](https://www.youtube.com/watch?v=JokgPIHajRs)

**Demo video (YouTube):** https://www.youtube.com/watch?v=JokgPIHajRs — Claude Code on another computer asks the agent inside Revit over A2A; a local LLM writes Revit API C# code, runs it inside Revit, and the table comes back ([A2A in Settings](07-settings.md)).

## Download

| What | Download | Then |
|---|---|---|
| The add-in | [KudosAgent-1.0.0-Revit2027.zip](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/download/revit-agent-v1.0.0/KudosAgent-1.0.0-Revit2027.zip) | [Installation](02-install.md) — extract it and run `Install.cmd` |
| The evaluation License Key (30 days) | [kudos-evaluation.license](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/download/revit-agent-v1.0.0/kudos-evaluation.license) | [License Key](03-license.md) — install it in the pane's settings |

Both are on the [release page](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/tag/revit-agent-v1.0.0) (with the SHA-256 of the zip and the key's last day). A new evaluation key is posted there before the current one ends — the link above stays the same.

## Contents

1. [Overview](01-overview.md) — the pane and what the agent can do
2. [Installation](02-install.md) — download, install, first start
3. [License Key](03-license.md) — the evaluation key and the About screen
4. [Models](04-models.md) — a local model, a llama.cpp server or a vendor's model
5. [Asking](05-asking.md) — questions, approvals, tables, undo, attachments, past questions, commands
6. [Fix the Skill](06-fix-the-skill.md) — a failed script: the attempt undone, a rule learned, the question asked again
7. [Settings](07-settings.md) — instructions, skills, MCP, A2A, agent options
8. [Editions](08-editions.md) — what Basic, Pro and Unlimited include
9. [Troubleshooting](09-troubleshooting.md)

Each chapter ends with **Built with the SDK**: the part of Kudos Agent SDK the feature comes from.

## Reporting a problem

Report problems with the Extension — an error, a wrong answer, an installation that fails — on [GitHub Issues](https://github.com/akudo7/kudos-dotnet-agent-sdk/issues) (a GitHub account is needed). Please include:

- the version (⚙ → About this extension) and your Revit version
- what you did, what you expected and what happened — the question you asked, and a screenshot of the pane if it helps
- the end of the add-in's log, `%LocalAppData%\Kudos\RevitAgent\addin.log`

Issues are public: never paste a License Key, an API key, or anything from your model you may not share.

## Contact

Questions about Kudos Agent for Revit, a commercial license (Basic, Pro or Unlimited) or a key after the evaluation: [Akira Kudo on LinkedIn](https://www.linkedin.com/in/akira-kudo-4b04163/).
