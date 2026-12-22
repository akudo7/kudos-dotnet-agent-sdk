# 1. Overview

[Manual](README.md) · Next: [Installation](02-install.md)

Kudos Agent adds a **Kudos Agent** button to Navisworks' **Tool add-ins 1** tab and a **Kudos Agent** pane docked on the right edge of Navisworks' window, next to the model.

![The Tool add-ins 1 tab with the Kudos Agent button](images/ribbon-tool-addins.png)

1. The **Kudos Agent** button opens the pane.
2. The pane — you ask here. The first time it opens it is docked on the window's right edge at full height, 540 pixels wide, and the view becomes narrower. It is one of Navisworks' docking windows: drag its edge to make it wider, or drag its title to dock it elsewhere or let it float — the add-in leaves it where you put it.

![The pane docked next to the enviro-dome sample, with an answer as a table](images/overview.png)

## The pane

In the evaluation version, the pane first shows an advertisement in each Navisworks session; close it after 5 seconds to use the pane (see [Editions](08-editions.md)).

![The pane after a first answer](images/pane-overview.png)

1. A tool the agent used — click a row to see what it sent and what came back.
2. The answer, often as a table.
3. Type your question. **Enter** sends it, **Shift+Enter** starts a new line, **↑** in an empty input lists your past questions, **/** starts a command.
4. The model in use. Left of it: whether scripts need your approval (**Ask before running**).
5. How much of the model's context the conversation uses.

The header shows the edition of your license and its owner (a warning appears there when the license is close to its last day), **New chat** and the settings (⚙).

## What the agent does

- Reads the open model with read-only tools, without asking: the model's overview (its files and units, how many items, the current selection, the saved selection sets and viewpoints — `nw_document_info`), items found by a property, a name or a type (`nw_find_items`), every property of items as in Navisworks' **Properties** window (`nw_get_properties`), and Clash Detective's tests with their saved results (`nw_list_clash_tests`).
- Answers anything else by writing C# against Navisworks' .NET API (`execute_code`) and answers from what the script printed — it never guesses values. Before writing code it looks up the API installed with Navisworks, with the descriptions of its documentation (`nw_api_lookup`).
- Runs C# inside Navisworks, on Navisworks' main thread, *only after you approve it*. A script that changes the model runs as one step of Navisworks' **Undo**, named after the script's first comment, and is rolled back when it fails; runaway scripts are stopped.
- Changes how items look — colour, transparency, hide or show, back to the file's colours — with a dedicated tool (`nw_set_appearance`): it counts the items first, asks you on an approval card, and makes the change as one Undo step.
- Looks at the view as an image (`capture_view`) when the model in use takes images — for example to check the result of a change.
- Undoes and redoes its own changes when you ask (`nw_undo` / `nw_redo`), and never yours.
- Answers only from an attempt in which no script failed: a failed script's changes are undone, the skill is fixed and the question asked again ([Fix the Skill](06-fix-the-skill.md)).
- Answers in the pane, with tables.

> **Built with the SDK** — the pane is an HTML page in a Navisworks docking window; the conversation behind it is a `CodingAgentSession` from Kudos Agent SDK in the add-in's own .NET process, and every row is an event of its stream. See [Built with Kudos Agent SDK](../BUILT-WITH-SDK.md).
