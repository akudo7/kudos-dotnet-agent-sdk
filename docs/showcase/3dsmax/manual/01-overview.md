# 1. Overview

[Manual](README.md) · Next: [Installation](02-install.md)

Kudos Agent adds a **Kudos Agent** menu to 3ds Max's main menu bar, before **Help**, and a **Kudos Agent** pane docked on the right side of 3ds Max's window, next to the viewports.

![3ds Max with the pane docked on the right, next to Autodesk's sample Snowdon Towers with a street and a lawn that the agent made](images/3dsmax-window.png)

1. **Kudos Agent** in the **Kudos Agent** menu shows the pane; choosing it again hides it. A check mark says that the pane is open. Hiding the pane does not end the conversation.
2. The pane — you ask here. The first time it opens it is docked on the right side, 540 pixels wide, and the viewports become narrower. You can dock it elsewhere or let it float: 3ds Max keeps the place you gave it, and opens the pane again at the next start if it was open when you closed 3ds Max.

In the picture the agent was asked for a photorealistic picture of the building on a sunny day. It has made the street and the lawn around the building, and asks before it renders a small check picture. The finished picture is below; the whole request is in [Test Results](10-test-results.md#v1-picture-from-outside-by-day).

![The scene that came from Revit, and the picture that the agent made of it in this conversation](images/test-v1-day.png)

## Made for AEC

The bundled skills — what the agent knows about working in 3ds Max — are written for **AEC**: architecture, engineering and construction. They cover:

- building parts and whole buildings from a floor plan (DXF)
- the materials of a model that comes from Revit
- pictures of buildings: sun, sky, ground, lamps, camera and rendering

**Not covered:** animation, rigging, characters, particles, and assets for games or film. The agent can write a script for such work, but no bundled skill guides it there and we have not tested it. You can add a skill of your own ([Settings](07-settings.md#skills)).

## The pane

In the evaluation version, the pane first shows an advertisement in each 3ds Max session; close it after 5 seconds to use the pane (see [Editions](08-editions.md)).

![The pane next to Autodesk's sample Snowdon Towers: a question, the agent's work, and a plan that waits for approval](images/pane-modeling.png)

1. The edition of your license and its owner (a warning appears there when the license is close to its last day), **New chat** and the settings (⚙).
2. Your question, and the tools the agent used — click a row to see what it sent and what came back.
3. The answer, often as a table, or a card that waits for your approval.
4. The input. **Enter** sends, **Shift+Enter** starts a new line, **↑** in an empty input lists your past questions, **/** starts a command.
5. Whether scripts need your approval (**Ask before running**), the model in use, and how much of the model's context the conversation uses.

While you type in the pane, your keys are not 3ds Max shortcuts. While 3ds Max shows a dialog, is in the middle of an operation or renders, the agent waits, and the pane says what it waits for.

## What the agent does

- Reads the open scene with read-only tools, without asking: the scene's overview — file, units, renderer, objects by type, layers, the selection (`max_scene_info`) —, objects by name, type, layer, material or selection (`max_find_nodes`), their position, size and settings (`max_get_properties`), and the materials with their pictures and the objects that use them (`max_list_materials`).
- Answers anything else by writing a script (`execute_code`) and answers from what the script printed — it never guesses values. The script is C#, MAXScript or Python, as you choose in the settings ([Script language](07-settings.md#agent)). For C# it looks up 3ds Max's API before writing (`max_api_lookup`).
- Runs scripts inside 3ds Max. An approval card shows you the full code first, and the scene changes *only after you approve* ([Asking](05-asking.md#approving-a-script)). A script that changes the scene runs as one step of 3ds Max's **Undo**, named after the script's first comment, and is taken back when it fails. A script that runs too long is stopped. After a failed script, the next one may be tried out before its card; the trial is always taken back.
- Makes a simple box, cylinder or sphere with a tool of its own (`max_create_object`), which asks in the same way.
- Builds larger things step by step from one plan that you approve, such as a building or a picture ([Asking](05-asking.md#building-something-in-several-steps)). Its steps then run without a card each; a step that changes or deletes what was in the scene before, or that writes a file or reaches outside the scene in another way, still asks.
- Looks at the viewport as an image (`capture_view`) when the model in use takes images — for example to check the result of a change.
- Undoes and redoes its own changes when you ask (`max_undo` / `max_redo`), and never yours.
- Answers only from an attempt in which no script failed: a failed script's changes are undone, the skill is fixed and the question asked again ([Fix the Skill](06-fix-the-skill.md)).
- Answers in the pane, with tables you can save with every row as Excel or CSV ([Asking](05-asking.md#saving-every-row-of-a-table)).

The agent does not save your scene. After a change, save it yourself when you are happy with the result — and save it before you ask for large changes.

Before a larger piece of work the agent shows its plan ([Asking](05-asking.md#building-something-in-several-steps)):

![The card of a plan: a picture of a building from the street, with what the agent assumed](images/plan-card.png)

> **Built with the SDK** — the pane is an HTML page in a docked window of 3ds Max; the conversation behind it is a `CodingAgentSession` from Kudos Agent SDK in 3ds Max's own process, and every row is an event of its stream. See [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md).
