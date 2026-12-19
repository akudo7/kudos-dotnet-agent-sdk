# 5. Asking

[Manual](README.md) · Previous: [Models](04-models.md) · Next: [Fix the Skill](06-fix-the-skill.md)

Ask about the open drawing in plain words. The agent reads the drawing with its tools, and when it needs to compute or change something, writes C# and asks you before running it.

## A question and its answer

![The pane after a first answer](images/pane-overview.png)

1. A tool the agent used — click the row to see what it sent and what came back. Reading tools need no approval.
2. The answer as a table.
3. The input. **Enter** sends, **Shift+Enter** starts a new line.
4. The model in use, and **Ask before running**.
5. How much of the model's context the conversation uses.

A finished answer sits in a green frame. When you scroll back through a long answer, its question stays pinned at the top of the pane — click it to go to the question. **New chat** starts a new conversation with an empty pane.

## Approving a script

When the agent wants to run code inside Civil 3D, it stops and shows the code:

![An approval card](images/approval-card.png)

1. The approval card with the full code the agent wrote.
2. What it asks: **Approve running this code in Civil 3D?** — or **Approve a change to the drawing?** for a script that modifies the drawing or a block insertion.
3. **Approve** runs it; **Reject** tells the agent not to. Code that changes the drawing runs in one transaction and is rolled back if it fails.
4. While the agent works, the send button becomes **Stop** (or press **Esc**). Questions you type meanwhile wait in a queue and are sent in turn.

## Answers as tables

![An answer with a table](images/answer-table.png)

1. The script the agent ran (click to see the code and its output).
2. **Approved** — your decision is recorded in the conversation.
3. The answer as a table. Right-click a table to copy it as Markdown or for Excel.
4. **Copy** copies the whole answer.

## Undoing a change

Every change the agent makes is one step of Civil 3D's **Undo** — one approved script that modifies the drawing, or one inserted block. Press **Undo** in Civil 3D (`U` or Ctrl+Z) to take it back — or ask the agent. Civil 3D keeps no Redo for a change to its own objects (an alignment, a surface …) once it is undone; Redo brings back changes to AutoCAD objects (**Redo**, Ctrl+Y):

![A change, then "Undo that change."](images/undo-change.png)

1. The change: the agent inserted a block after you approved it.
2. You ask: "Undo that change."
3. The agent asks first — **Approve a change to the drawing?** — and lists the steps it will undo by name.
4. It tells you what was undone.

The agent undoes only its own changes of this conversation, newest first: one, several ("Undo the last two changes") or all of them ("Undo every change you made in this chat"). If your own work in Civil 3D is on top of its change, it refuses instead of undoing yours. "Redo it." brings an undone change to AutoCAD objects back — until another change is made; Civil 3D keeps no Redo for its own objects, so the agent tells you when nothing came back.

## Seeing how the agent thinks

Turn on **⚙ → Agent → Show the model's thinking** to see a **Thinking** row above each answer or tool call:

![Thinking rows opened](images/thinking-expanded.png)

1. A **Thinking** row, opened — the model's reasoning before it acts.
2. The next one, after the tool's result.
3. The answer.

## Attaching images and PDFs

Attach files with the 📎 button in the input, or drop them on the pane. Thumbnails show above the input (✕ removes one) and in your question.

![An image attached to a question](images/attachment-image.png)

1. The attached image in your question.
2. The answer, read from the image — the model in use has an **Image projector** ([Models](04-models.md)).
3. The 📎 button.

![A PDF attached to a question](images/attachment-pdf.png)

1. The attached file in your question.
2. The agent reads it with a tool.
3. The answer.

Images go to models that can see images (a local model with an **Image projector**, or a server started with one and **Image input** on). With a text-only model the pane tells you so — see [Troubleshooting](09-troubleshooting.md). PDFs work with any model: the agent reads them with a tool.

## Past questions and commands

- **↑** in an empty input lists your past questions (kept across Civil 3D sessions); **Tab** puts the selected one back in the input.
- **/** starts a command — **/new**, **/compact [focus]** (summarize the conversation so far to free context), **/settings**, **/skills**, **/clear-learned-skill** (clear the rules Fix the skill learned — a copy is kept), **/help**:

![/help lists the commands](images/slash-help.png)

1. The commands and what they do.

## Bypass mode

For a session you trust, bypass mode grants every approval without asking. It is shown in a warning colour; **Shift+Tab** or the mode button under the input turns it on and off.

![Bypass mode on](images/bypass-mode.png)

1. The warning while bypass mode is on.
2. The mode button under the input.

> **Built with the SDK** — the answer, the tool rows and the Thinking rows are the SDK's event stream (`RunTurnEventsAsync`); the approval card is the add-in's answer to the SDK's approval handler; attachments and `/compact` are SDK features. See [API — AgentEvent](../../../API.md#agentevent), [Safety](../../../SAFETY.md#the-approval-handler-contract), [Attachments](../../../ATTACHMENTS.md), [Sessions — Context compression](../../../SESSIONS.md#context-compression).
