# 1. Overview

[Manual](README.md) · Next: [Installation](02-install.md)

Kudos Agent adds a **Coding Agent** panel to Inventor's **Add-Ins** tab and a **Kudos Agent** pane docked next to the document.

![The Add-Ins tab with the Coding Agent panel](images/ribbon-addins.png)

1. The **Add-Ins** tab.
2. The **kudos** button in the **Coding Agent** panel opens the pane. **F1** with the pointer on the button opens this manual in your browser.

![A gear reducer housing that the agent built from its drawing, in Inventor with the Kudos Agent pane](images/inventor-window.png)

1. What the agent built: the housing of a gear reducer, from a part drawing (DXF). The request and the drawing are in [Test Results](10-test-results.md#k1-gear-reducer-housing).
2. The **Kudos Agent** pane — you ask here, and the agent answers here.

## The pane

In the evaluation version, the pane first shows an advertisement in each Inventor session; close it after 5 seconds to use the pane (see [Editions](08-editions.md)).

![The pane next to an indexing unit that the agent built from its drawings](images/pane-modeling.png)

1. Your question.
2. The answer, often with tables. The rows above it are the tools the agent used — click a row to see what it sent and what came back.
3. **Copy** copies the answer; the button beside it saves every row of its tables ([Asking](05-asking.md#saving-every-row-of-a-table)).
4. Type your question here. **Enter** sends it, **Shift+Enter** starts a new line, **↑** in an empty input lists your past questions, **/** starts a command.
5. Whether scripts need your approval (**Ask before running**), the model in use, and how much of the model's context the conversation uses.

The header shows the edition of your license and its owner (a warning appears there when the license is close to its last day), **New chat** and the settings (⚙).

## What the agent does

- Reads the open document with read-only Inventor tools (the document's kind and units, occurrences, parts per part number, parameters and iProperties).
- Looks up the Inventor API on your computer before writing code.
- Writes C# and runs it inside Inventor. An approval card shows you the full code first, and the document changes *only after you approve* ([Asking](05-asking.md#approving-a-script)). Code that changes the document runs in one transaction — one step of Inventor's **Undo** — and is rolled back on an error; runaway scripts are stopped. After a failed script, the next one may be tried out before its card; the trial is always taken back.
- Changes a parameter with a dedicated tool (after your approval), and undoes its own changes when you ask.
- Builds larger things step by step from one plan that you approve — for example a part drawing (DXF) into a part with parameters, or an assembly ([Asking](05-asking.md#from-a-2d-part-drawing-to-a-3d-model)). Its steps then run without a card each; a step that changes or deletes what was in the document before, or that reaches outside Inventor, still asks.
- Works out the stress and the bending of a part with Inventor's own **Stress Analysis**: it sets up the analysis, you approve the conditions and press **OK** and **Run** in Inventor's windows, and it answers with a table and two checks of the result ([Asking](05-asking.md#stress-analysis-of-a-part); Pro and Unlimited).
- Calculates how an assembly moves with Inventor's own **Dynamic Simulation**: torque of a motor, speeds, forces in the joints, on a copy of the assembly ([Asking](05-asking.md#motion-of-an-assembly); Pro and Unlimited).
- Answers only from an attempt in which no script failed: a failed script's changes are undone, the skill is fixed and the question asked again ([Fix the Skill](06-fix-the-skill.md)).
- Answers in the pane, with tables you can copy to Excel or save with every row ([Asking](05-asking.md#saving-every-row-of-a-table)).

Before a larger piece of work the agent shows its plan ([Asking](05-asking.md#building-something-in-several-steps)):

![The card of a plan: an indexing unit, part by part](images/plan-card.png)

1. The steps, with their sizes and what the agent assumed.
2. A place to write what should be different: the agent writes the plan again.
3. **Approve** covers the steps of the plan; **Reject** changes nothing.

> **Built with the SDK** — the pane is the add-in's own WPF window inside an Inventor dockable window; the conversation behind it is a `CodingAgentSession` from Kudos Agent SDK, and every row is an event of its stream. See [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md).
