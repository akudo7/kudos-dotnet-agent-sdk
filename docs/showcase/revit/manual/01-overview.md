# 1. Overview

[Manual](README.md) · Next: [Installation](02-install.md)

Kudos Agent adds a **Coding Agent** panel to Revit's **Add-Ins** tab and a **Kudos Agent** pane docked next to the model.

![The Add-Ins tab with the Coding Agent panel](images/ribbon-addins.png)

1. The **Add-Ins** tab.
2. The **kudos** button in the **Coding Agent** panel opens the pane.

![Revit with the Kudos Agent pane](images/revit-window.png)

1. The **Kudos Agent** pane — you ask here.
2. The button that opens it.

## The pane

In the evaluation version, the pane first shows an advertisement in each Revit session; close it after 5 seconds to use the pane (see [Editions](08-editions.md)).

![The pane after a first answer](images/pane-overview.png)

1. The edition of your License Key and its owner. A warning appears here when the key is close to its last day.
2. **New chat** starts a new conversation; the gear opens the settings.
3. A tool the agent used — click a row to see what it sent and what came back.
4. Type your question. **Enter** sends it, **Shift+Enter** starts a new line, **↑** in an empty input lists your past questions, **/** starts a command.
5. Under the input: whether scripts need your approval (**Ask before running**), the model in use, and how much of the model's context the conversation uses.

## What the agent does

- Reads the open model with read-only Revit tools (levels, grids, elements, parameters, types).
- Looks up the Revit API on your computer before writing code.
- Writes C# and runs it inside Revit *only after you approve it*. Code that changes the model runs in one transaction — one step of Revit's **Undo** — and is rolled back on an error; runaway scripts are stopped.
- Answers only from an attempt in which no script failed: a failed script's changes are undone, the skill is fixed and the question asked again ([Fix the Skill](06-fix-the-skill.md)).
- Undoes its own changes when you ask.
- Answers in the pane, with tables you can copy to Excel.

> **Built with the SDK** — the pane is the add-in's own WPF window; the conversation behind it is a `CodingAgentSession` from Kudos Agent SDK, and every row is an event of its stream. See [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md).
