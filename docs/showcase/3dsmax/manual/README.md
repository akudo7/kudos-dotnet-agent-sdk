# Kudos Agent for Autodesk® 3ds Max® — User Manual

Version 1.0.0 · Autodesk 3ds Max 2027 · Windows · [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md)

Kudos Agent is an AI agent inside 3ds Max: you tell it in a chat pane what to do with the open scene, the agent writes a script (C#, MAXScript or Python), runs it after you approve it, and reports the result — often with a table. Its bundled skills are made for AEC — architecture, engineering and construction ([what that covers](01-overview.md#made-for-aec)).

**Demo video (YouTube):** https://www.youtube.com/watch?v=JokgPIHajRs — Claude Code on another computer asks the agent over A2A; a local LLM writes code, runs it inside the host application, and the table comes back. The video shows Kudos Agent for Revit: the 3ds Max add-in has the same pane and the same A2A ([A2A in Settings](07-settings.md#a2a)).

## Download

| What | Download | Then |
|---|---|---|
| The add-in | coming soon | [Installation](02-install.md) |
| The evaluation license (14 days) | Request it by e-mail from the pane's settings — the license comes back by e-mail | [License](03-license.md) — install it in the pane's settings |

**Coming soon:** the 3ds Max add-in is not available for download yet. The evaluation license is issued for one PC: the pane's settings make the request with the PC's registration code, after installing ([License](03-license.md)).

## Contents

1. [Overview](01-overview.md) — the pane, what the agent can do, and what its skills are made for
2. [Installation](02-install.md) — requirements, first start, opening the pane
3. [License](03-license.md) — the evaluation license, commercial licenses and the About screen
4. [Models](04-models.md) — a local model, a llama.cpp server or a vendor's model
5. [Asking](05-asking.md) — questions, approvals, tables, plans of several steps, buildings from floor plans, pictures, undo, attachments, commands
6. [Fix the Skill](06-fix-the-skill.md) — a failed script: the attempt undone, a rule learned, the question asked again
7. [Settings](07-settings.md) — instructions, skills, MCP, A2A, agent options and the script language
8. [Editions](08-editions.md) — what Basic, Pro and Unlimited include
9. [Troubleshooting](09-troubleshooting.md)
10. [Test Results](10-test-results.md) — what came out of our tests, with which model, time and cost, and the messages to copy

Each chapter ends with **Built with the SDK**: the part of Kudos Agent SDK the feature comes from.

## Reporting a problem

Report problems with the add-in — an error, a wrong answer, an installation that fails — on [GitHub Issues](https://github.com/akudo7/kudos-dotnet-agent-sdk/issues) (a GitHub account is needed). Please include:

- the version (⚙ → About this extension) and your 3ds Max version
- what you did, what you expected and what happened — the question you asked, and a screenshot of the pane if it helps
- the end of the add-in's log, `%LocalAppData%\Kudos\3dsMaxAgent\addin.log`

Issues are public: never paste a license file, an API key, or anything from your scenes you may not share.

## Contact

Questions about Kudos Agent for Autodesk® 3ds Max®, a commercial license (Basic, Pro or Unlimited), a license after the evaluation, or anything you do not want to post publicly: write to [akirakudo911@gmail.com](mailto:akirakudo911@gmail.com).
