# 1. Overview

[Manual](README.md) · Next: [Installation](02-install.md)

Kudos Agent adds a **Coding Agent** panel to Inventor's **Add-Ins** tab and a **Kudos Agent** pane docked next to the document.

![The Add-Ins tab with the Coding Agent panel](images/ribbon-addins.png)

1. The **Add-Ins** tab.
2. The **kudos** button in the **Coding Agent** panel opens the pane.

![Inventor with the Kudos Agent pane](images/inventor-window.png)

1. The **Kudos Agent** pane — you ask here.
2. The button that opens it.

## The pane

In the evaluation version, the pane first shows an advertisement in each Inventor session; close it after 5 seconds to use the pane (see [Editions](08-editions.md)).

![The pane after a first answer](images/pane-overview.png)

1. A tool the agent used — click a row to see what it sent and what came back.
2. The answer, here as a table.
3. Type your question. **Enter** sends it, **Shift+Enter** starts a new line, **↑** in an empty input lists your past questions, **/** starts a command.
4. The model in use. Left of it: whether scripts need your approval (**Ask before running**).
5. How much of the model's context the conversation uses.

The header shows the edition of your license and its owner (a warning appears there when the license is close to its last day), **New chat** and the settings (⚙).

## What the agent does

- Reads the open document with read-only Inventor tools (the document's kind and units, occurrences, parts per part number, parameters and iProperties).
- Looks up the Inventor API on your computer before writing code.
- Writes C# and runs it inside Inventor *only after you approve it*. Code that changes the document runs in one transaction — one step of Inventor's **Undo** — and is rolled back on an error; runaway scripts are stopped.
- Changes a parameter with a dedicated tool (after your approval), and undoes its own changes when you ask.
- Answers only from an attempt in which no script failed: a failed script's changes are undone, the skill is fixed and the question asked again ([Fix the Skill](06-fix-the-skill.md)).
- Answers in the pane, with tables you can copy to Excel.

> **Built with the SDK** — the pane is the add-in's own WPF window inside an Inventor dockable window; the conversation behind it is a `CodingAgentSession` from Kudos Agent SDK, and every row is an event of its stream. See [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md).
