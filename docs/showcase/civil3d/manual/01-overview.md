# 1. Overview

[Manual](README.md) · Next: [Installation](02-install.md)

Kudos Agent adds a **Coding Agent** panel to Civil 3D's **Add-ins** tab and a **Kudos Agent** palette docked next to the drawing.

![The Add-ins tab with the Coding Agent panel](images/ribbon-addins.png)

1. The **Add-ins** tab.
2. The **kudos** button in the **Coding Agent** panel opens the palette. The command **`KUDOSAGENT`** does the same. **F1** with the pointer on the button opens a help page that leads to this manual.

![A terrain that the agent built from a survey plan, in Civil 3D with the Kudos Agent palette](images/civil3d-window.png)

1. What the agent built: the terrain of a hillside as a surface, above the survey plan it was made from. Here it has just said how high the terrain is. The request for the terrain and the drawing are in [Test Results](10-test-results.md#s1-ground-from-a-survey).
2. The **Kudos Agent** palette — you ask here, and the agent answers here.

## The pane

In the evaluation version, the pane first shows an advertisement in each Civil 3D session; close it after 5 seconds to use the pane (see [Editions](08-editions.md)).

![The pane next to the terrain: a request to change the color of contour lines, and the script that waits for approval](images/pane-modeling.png)

1. Your question.
2. The agent's work: each row is a tool it used — click a row to see what it sent and what came back.
3. A script that changes the drawing waits here for your decision: **Approve** runs it, **Reject** does not.
4. Type your question here. **Enter** sends it, **Shift+Enter** starts a new line, **↑** in an empty input lists your past questions, **/** starts a command.
5. Whether scripts need your approval (**Ask before running**), the model in use, and how much of the model's context the conversation uses.

The answer comes below the work, often with tables, as in the first picture. **Copy** copies it; when a table was listed, the button beside **Copy** saves every row ([Asking](05-asking.md#saving-every-row-of-a-table)).

The header shows the edition of your license and its owner (a warning appears there when the license is close to its last day), **New chat** and the settings (⚙).

## What the agent does

- Reads the active drawing with read-only tools: Civil 3D's own (the drawing's units, coordinate system and Civil 3D objects; every alignment with its length, stations and profiles; every surface with its elevations; one Civil 3D object's properties) and AutoCAD's (the drawing's file and layouts, its layers with their entities, entities by kind, layer or block, and one entity's properties).
- Answers about Civil 3D objects — for example the alignments of the drawing with their lengths and station ranges — by writing C# against the Civil 3D .NET API.
- Looks up the AutoCAD and Civil 3D .NET API before writing code — with Autodesk's descriptions once you get the API reference ([Installation](02-install.md#the-autocad-and-civil-3d-net-api-reference)).
- Writes C# and runs it inside Civil 3D. An approval card shows you the full code first, and the drawing changes *only after you approve* ([Asking](05-asking.md#approving-a-script)). Code that changes the drawing runs in one transaction — one step of Civil 3D's **Undo** — and is rolled back on an error; runaway scripts are stopped. After a failed script, the next one may be tried out before its card; the trial is always taken back.
- Inserts a block with a dedicated tool (after your approval), and undoes its own changes when you ask.
- Builds larger things step by step from one plan that you approve — for example contour lines into a surface, a road plan into an alignment and a corridor, a drainage plan into a pipe network ([Asking](05-asking.md#from-a-2d-civil-drawing-to-civil-3d-objects)). Its steps then run without a card each; a step that changes or deletes what was in the drawing before, or that reaches outside Civil 3D, still asks.
- Answers only from an attempt in which no script failed: a failed script's changes are undone, the skill is fixed and the question asked again ([Fix the Skill](06-fix-the-skill.md)).
- Answers in the pane, with tables you can copy to Excel or save with every row ([Asking](05-asking.md#saving-every-row-of-a-table)).

Before a larger piece of work the agent shows its plan ([Asking](05-asking.md#building-something-in-several-steps)):

![The card of a plan: an access road](images/plan-card.png)

1. The steps, with their sizes and what the agent assumed.
2. A place to write what should be different: the agent writes the plan again.
3. **Approve** covers the steps of the plan; **Reject** changes nothing.

> **Built with the SDK** — the pane is the add-in's own WPF window inside a Civil 3D palette; the conversation behind it is a `CodingAgentSession` from Kudos Agent SDK, and every row is an event of its stream. See [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md).
