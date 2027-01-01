# 1. Overview

[Manual](README.md) · Next: [Installation](02-install.md)

Kudos Agent adds a **Kudos Agent** command to Fusion's **ADD-INS** menu (the **UTILITIES** tab of the **Design** workspace) and a **Kudos Agent** palette docked on the right edge of Fusion's window, next to the design.

![The ADD-INS menu of the UTILITIES tab with the Kudos Agent command](images/ribbon-addins.png)

**Kudos Agent** in the **ADD-INS** menu opens the palette.

![An indexing unit of 23 parts that the agent built from its drawings, in Fusion with the Kudos Agent palette](images/fusion-window.png)

1. What the agent built: an indexing unit of 23 parts, from its assembly drawing and part drawings (DXF). The request and the drawing are in [Test Results](10-test-results.md#k3-assembly-of-23-parts).
2. The palette — you ask here, and the agent answers here. In a design it is docked on the window's right edge at full height, and the canvas becomes narrower; drag its edge to make it wider — the add-in keeps the width you leave it at. On Fusion's Home screen it floats, and it is docked again when you open a design.

## The pane

In the evaluation version, the pane first shows an advertisement in each Fusion session; close it after 5 seconds to use the pane (see [Editions](08-editions.md)).

![The pane next to a hydraulic manifold that the agent built from its drawing](images/pane-modeling.png)

1. Your question.
2. The answer, often with tables. The rows above it are the tools the agent used — click a row to see what it sent and what came back.
3. **Copy** copies the answer; the button beside it saves every row of its tables ([Asking](05-asking.md#saving-every-row-of-a-table)).
4. Type your question here. **Enter** sends it, **Shift+Enter** starts a new line, **↑** in an empty input lists your past questions, **/** starts a command.
5. Whether scripts need your approval (**Ask before running**), the model in use, and how much of the model's context the conversation uses.

The header shows the edition of your license and its owner (a warning appears there when the license is close to its last day), **New chat** and the settings (⚙).

## What the agent does

- Reads the active design by writing Python against Fusion's API (`execute_code`) and answers from what the script printed — it never guesses values. Fusion's API works in centimetres; the agent converts lengths to the design's units.
- Writes Python and runs it inside Fusion, on Fusion's main thread. An approval card shows you the full code first, and the design changes *only after you approve* ([Asking](05-asking.md#approving-a-script)). A script that changes the design runs as one Fusion command — one step of Fusion's **Undo**, named after the script's first comment — and is rolled back when it fails; runaway scripts are stopped. After a failed script, the next one may be tried out before its card; the trial is always taken back.
- Undoes and redoes its own changes when you ask (`fusion_undo` / `fusion_redo`), and never yours.
- Builds larger things step by step from one plan that you approve — for example a part drawing (DXF) into a part with parameters, or an assembly ([Asking](05-asking.md#from-a-2d-part-drawing-to-a-3d-model)). Its steps then run without a card each; a step that changes or deletes what was in the design before, or that reaches outside Fusion, still asks.
- Answers only from an attempt in which no script failed: a failed script's changes are undone, the skill is fixed and the question asked again ([Fix the Skill](06-fix-the-skill.md)).
- Answers in the pane, with tables you can save with every row as Excel or CSV ([Asking](05-asking.md#saving-every-row-of-a-table)).

Before a larger piece of work the agent shows its plan ([Asking](05-asking.md#building-something-in-several-steps)):

![The card of a plan: an indexing unit, part by part](images/plan-card.png)

1. The steps, with their sizes and what the agent assumed.
2. A place to write what should be different: the agent writes the plan again.
3. **Approve** covers the steps of the plan; **Reject** changes nothing.

> **Built with the SDK** — the pane is an HTML page in a Fusion palette; the conversation behind it is a `CodingAgentSession` from Kudos Agent SDK in the add-in's own .NET process, and every row is an event of its stream. See [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md).
