# 1. Overview

[Manual](README.md) · Next: [Installation](02-install.md)

Kudos Agent adds a **Coding Agent** panel to Revit's **Add-Ins** tab and a **Kudos Agent** pane docked next to the model.

![The Add-Ins tab with the Coding Agent panel](images/ribbon-addins.png)

1. The **Add-Ins** tab.
2. The **kudos** button in the **Coding Agent** panel opens the pane. **F1** with the pointer on the button opens this manual in your browser.

![A two-storey house that the agent built from its floor plan, in Revit with the Kudos Agent pane](images/revit-window.png)

1. What the agent built: a two-storey house with its garage, from a floor plan (DWG). The request and the drawing are in [Test Results](10-test-results.md#p2-house-two-storeys).
2. The **Kudos Agent** pane — you ask here, and the agent answers here.

## The pane

In the evaluation version, the pane first shows an advertisement in each Revit session; close it after 5 seconds to use the pane (see [Editions](08-editions.md)).

![The pane next to a clinic that the agent built from its floor plan](images/pane-modeling.png)

1. Your question.
2. The answer, often with tables. The rows above it are the tools the agent used — click a row to see what it sent and what came back.
3. **Copy** copies the answer; the button beside it saves every row of its tables ([Asking](05-asking.md#saving-every-row-of-a-table)).
4. Type your question here. **Enter** sends it, **Shift+Enter** starts a new line, **↑** in an empty input lists your past questions, **/** starts a command.
5. Whether scripts need your approval (**Ask before running**), the model in use, and how much of the model's context the conversation uses.

The header shows the edition of your license and its owner (a warning appears there when the license is close to its last day), **New chat** and the settings (⚙).

## What the agent does

- Reads the open model with read-only Revit tools (levels, grids, elements, parameters, types).
- Looks up the Revit API on your computer before writing code.
- Writes C# and runs it inside Revit. An approval card shows you the full code first, and the model changes *only after you approve* ([Asking](05-asking.md#approving-a-script)). Code that changes the model runs in one transaction — one step of Revit's **Undo** — and is rolled back on an error; runaway scripts are stopped. After a failed script, the next one may be tried out before its card; the trial is always taken back.
- Builds larger things step by step from one plan that you approve — for example a floor plan (DWG) into walls, doors, windows, floors and a roof ([Asking](05-asking.md#from-a-2d-floor-plan-to-a-3d-model)). Its steps then run without a card each; a step that changes or deletes what was in the model before, or that reaches outside Revit, still asks.
- Answers only from an attempt in which no script failed: a failed script's changes are undone, the skill is fixed and the question asked again ([Fix the Skill](06-fix-the-skill.md)).
- Undoes its own changes when you ask.
- Answers in the pane, with tables you can copy to Excel or save with every row ([Asking](05-asking.md#saving-every-row-of-a-table)).

Before a larger piece of work the agent shows its plan ([Asking](05-asking.md#building-something-in-several-steps)):

![The card of a plan: a two-storey house, from levels to roof](images/plan-card.png)

1. The steps, with their sizes and what the agent assumed.
2. A place to write what should be different: the agent writes the plan again.
3. **Approve** covers the steps of the plan; **Reject** changes nothing.

> **Built with the SDK** — the pane is the add-in's own WPF window; the conversation behind it is a `CodingAgentSession` from Kudos Agent SDK, and every row is an event of its stream. See [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md).
