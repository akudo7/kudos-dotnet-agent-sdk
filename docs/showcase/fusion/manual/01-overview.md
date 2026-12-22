# 1. Overview

[Manual](README.md) · Next: [Installation](02-install.md)

Kudos Agent adds a **Kudos Agent** command to Fusion's **ADD-INS** menu (the **UTILITIES** tab of the **Design** workspace) and a **Kudos Agent** palette docked on the right edge of Fusion's window, next to the design.

![The ADD-INS menu of the UTILITIES tab with the Kudos Agent command](images/ribbon-addins.png)

![Fusion with the Kudos Agent palette docked on the right, next to the BK2-12-ASSEMBLY sample](images/fusion-window.png)

1. **Kudos Agent** in the **ADD-INS** menu opens the palette.
2. The palette — you ask here. In a design it is docked on the window's right edge at full height, and the canvas becomes narrower; drag its edge to make it wider — the add-in keeps the width you leave it at. On Fusion's Home screen it floats, and it is docked again when you open a design.

## The pane

In the evaluation version, the pane first shows an advertisement in each Fusion session; close it after 5 seconds to use the pane (see [Editions](08-editions.md)).

![The pane after a first answer](images/pane-overview.png)

1. A tool the agent used — click a row to see what it sent and what came back.
2. The answer, often as a table.
3. Type your question. **Enter** sends it, **Shift+Enter** starts a new line, **↑** in an empty input lists your past questions, **/** starts a command.
4. The model in use. Left of it: whether scripts need your approval (**Ask before running**).
5. How much of the model's context the conversation uses.

The header shows the edition of your license and its owner (a warning appears there when the license is close to its last day), **New chat** and the settings (⚙).

## What the agent does

- Reads the active design by writing Python against Fusion's API (`execute_code`) and answers from what the script printed — it never guesses values. Fusion's API works in centimetres; the agent converts lengths to the design's units.
- Writes Python and runs it inside Fusion, on Fusion's main thread, *only after you approve it*. A script that changes the design runs as one Fusion command — one step of Fusion's **Undo**, named after the script's first comment — and is rolled back when it fails; runaway scripts are stopped.
- Undoes and redoes its own changes when you ask (`fusion_undo` / `fusion_redo`), and never yours.
- Answers only from an attempt in which no script failed: a failed script's changes are undone, the skill is fixed and the question asked again ([Fix the Skill](06-fix-the-skill.md)).
- Answers in the pane, with tables.

> **Built with the SDK** — the pane is an HTML page in a Fusion palette; the conversation behind it is a `CodingAgentSession` from Kudos Agent SDK in the add-in's own .NET process, and every row is an event of its stream. See [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md).
