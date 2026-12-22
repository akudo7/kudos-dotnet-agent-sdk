# 5. Asking

[Manual](README.md) · Previous: [Models](04-models.md) · Next: [Fix the Skill](06-fix-the-skill.md)

Ask about the open model in plain words. The agent reads the model with its read-only tools, writes C# against Navisworks' API for anything else, and asks you before running each script or making a change.

## A question and its answer

1. A tool the agent used — click the row to see what it sent and what came back.
2. The answer, often as a table.
3. The input. **Enter** sends, **Shift+Enter** starts a new line.
4. The model in use, and **Ask before running**.
5. How much of the model's context the conversation uses.

A finished answer sits in a green frame. When you scroll back through a long answer, its question stays pinned at the top of the pane. **New chat** starts a new conversation with an empty pane.

![The saved selection sets of the enviro-dome sample as a table](images/ask-sets.png)

## Approving a script

When the agent wants to run code inside Navisworks or change the model, it stops and asks:

1. The approval card: the full C# the agent wrote — or, for a change of how items look (`nw_set_appearance`), the change, how many items it touches and their names, as in "Change how 66 items look: hide".
2. What it asks: **Approve running this code in Navisworks?** — or **Approve a change to the model?** for a script or a tool that changes the model.
3. **Approve** runs it; **Reject** tells the agent not to. A change runs as one step of Navisworks' Undo, and a script that fails is rolled back.
4. While the agent works, the send button becomes **Stop** (or press **Esc**). Questions you type meanwhile wait in a queue and are sent in turn; **✕** takes one out of the queue.

Before the card of a later attempt, the add-in first rehearses the script and takes back what it did, so a script that would fail is caught before you are asked.

![A change on the approval card: hiding the 66 items of the selection set Glazing to hide](images/ask-change-card.png)

## What the agent can read and change

- *The model tree.* The files of the model, their items by type, the items with geometry, the hidden ones — from the whole model or from the current selection. The overview (`nw_document_info`) needs no approval.
- *Properties.* Every property of an item, as in Navisworks' **Properties** window, and items found by a property (a layer, a material, a level), a name or a type (`nw_get_properties`, `nw_find_items` — no approval). Property names differ between file formats (Revit, AutoCAD, IFC …): the agent reads one item's properties first.
- *Selection sets and viewpoints.* The saved selection and search sets with the items each one finds, and the saved viewpoints.
- *Clash Detective.* The clash tests, their status and their saved results by status (New, Active, Reviewed, Approved, Resolved) (`nw_list_clash_tests` — no approval). The agent runs a clash test only when you ask it to.
- *How the model looks.* It colours items, makes them transparent, hides them, shows them again or puts back the file's colours — for example "Hide the items of the set Glazing to hide." Each change is one Undo step. It does not change the geometry of the files.
- *The view.* With a model that takes images, the agent looks at the view (`capture_view` — no approval), for example to check a change.

## Undoing a change

Every change the agent makes is one step of Navisworks' **Undo**, named after the change — for example "Kudos Agent: Hide for 66 items" — or after the first comment of a script. Press **Undo** in Navisworks (Ctrl+Z) to take it back, and **Redo** (Ctrl+Y) to put it back — or ask the agent:

![A change, then "Undo that change."](images/undo-change.png)

1. You ask: "Undo that change."
2. The agent asks first — **Approve a change to the model?** — and lists the steps it will undo by name.
3. It tells you what was undone.

![The card before an undo lists the step by name](images/undo-card.png)

The agent undoes only its own changes of this conversation, newest first: one, several ("Undo the last two changes") or all of them ("Undo every change you made in this chat"). If your own work in Navisworks is on top of its change, it refuses instead of undoing yours. "Redo it." puts an undone change back — until another change is made.

## Seeing how the agent thinks

Turn on **⚙ → Agent → Show the model's thinking** to see a **Thinking** row above each answer or tool call. Click a row to open it.

![A Thinking row and a tool row opened](images/thinking-expanded.png)

## Attaching images and PDFs

Attach files with the 📎 button in the input: a dialog opens (**Attach images or PDF**). The files show as chips above the input (✕ removes one) and in your question.

![The dialog of the 📎 button](images/attachment-dialog.png)

Images go to models that can see images (for example a local model with an **Image projector**, or a llama.cpp server started with `--mmproj` and **Image input** on). With a text-only model the pane tells you so — see [Troubleshooting](09-troubleshooting.md). PDFs work with any model: the agent reads them with a tool.

![An image attached to a question](images/attachment-image.png)

## Past questions and commands

- **↑** in an empty input lists your past questions (kept across Navisworks sessions); **Tab** puts the selected one back in the input.
- **/** starts a command — **/new**, **/compact [focus]** (summarize the conversation so far to free context), **/settings**, **/skills**, **/clear-learned-skill** (clear the rules Fix the skill learned — a copy is kept), **/help**.

![/help lists the commands](images/slash-help.png)

## Bypass mode

For a session you trust, bypass mode grants every approval without asking. It is shown in a warning colour (the input's frame and the mode button turn red); **Shift+Tab** or the mode button under the input turns it on and off.

![Bypass mode on](images/bypass-mode.png)

> **Built with the SDK** — the answer, the tool rows and the Thinking rows are the SDK's event stream (`RunTurnEventsAsync`); the approval card is the add-in's answer to the SDK's approval handler; attachments and `/compact` are SDK features. See [API — AgentEvent](../../../API.md#agentevent), [Safety](../../../SAFETY.md#the-approval-handler-contract), [Attachments](../../../ATTACHMENTS.md), [Sessions — Context compression](../../../SESSIONS.md#context-compression).
