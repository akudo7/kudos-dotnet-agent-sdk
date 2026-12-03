# 1. Overview

[Manual](README.md) · Next: [Installation](02-install.md)

Kudos Agent adds a **Coding Agent** panel to AutoCAD's **Add-ins** tab and a **Kudos Agent** palette docked next to the drawing.

![The Add-ins tab with the Coding Agent panel](images/ribbon-addins.png)

1. The **Add-ins** tab.
2. The **kudos** button in the **Coding Agent** panel opens the palette. The command **`KUDOSAGENT`** does the same.

![AutoCAD with the Kudos Agent palette](images/autocad-window.png)

1. The **Kudos Agent** palette — you ask here.
2. The button that opens it.

## The pane

In the evaluation version, the pane first shows an advertisement in each AutoCAD session; close it after 5 seconds to use the pane (see [Editions](08-editions.md)).

![The pane after a first answer](images/pane-overview.png)

1. A tool the agent used — click a row to see what it sent and what came back.
2. The answer, here as a table.
3. Type your question. **Enter** sends it, **Shift+Enter** starts a new line, **↑** in an empty input lists your past questions, **/** starts a command.
4. The model in use. Left of it: whether scripts need your approval (**Ask before running**).
5. How much of the model's context the conversation uses.

The header shows the edition of your License Key and its owner (a warning appears there when the key is close to its last day), **New chat** and the settings (⚙).

## What the agent does

- Reads the active drawing with read-only AutoCAD tools (the drawing's file, units and layouts, its layers with their entities, entities by kind, layer or block, and one entity's properties).
- Looks up the AutoCAD .NET API before writing code — with Autodesk's descriptions once you get the API reference ([Installation](02-install.md#the-autocad-net-api-reference)).
- Writes C# and runs it inside AutoCAD *only after you approve it*. Code that changes the drawing runs in one transaction — one step of AutoCAD's **Undo** — and is rolled back on an error; runaway scripts are stopped.
- Inserts a block with a dedicated tool (after your approval), and undoes its own changes when you ask.
- Answers only from an attempt in which no script failed: a failed script's changes are undone, the skill is fixed and the question asked again ([Fix the Skill](06-fix-the-skill.md)).
- Answers in the pane, with tables you can copy to Excel.

> **Built with the SDK** — the pane is the add-in's own WPF window inside an AutoCAD palette; the conversation behind it is a `CodingAgentSession` from Kudos Agent SDK, and every row is an event of its stream. See [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md).
