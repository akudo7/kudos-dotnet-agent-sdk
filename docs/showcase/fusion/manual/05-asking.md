# 5. Asking

[Manual](README.md) · Previous: [Models](04-models.md) · Next: [Fix the Skill](06-fix-the-skill.md)

Ask about the open design in plain words. The agent reads the design by writing Python against Fusion's API, and asks you before running each script.

## A question and its answer

![The pane after a first answer](images/pane-overview.png)

1. A tool the agent used — click the row to see what it sent and what came back.
2. The answer, often as a table.
3. The input. **Enter** sends, **Shift+Enter** starts a new line.
4. The model in use, and **Ask before running**.
5. How much of the model's context the conversation uses.

A finished answer sits in a green frame. When you scroll back through a long answer, its question stays pinned at the top of the pane. **New chat** starts a new conversation with an empty pane.

## Approving a script

When the agent wants to run code inside Fusion, it stops and shows the code:

![An approval card](images/approval-card.png)

1. The approval card with the full Python the agent wrote.
2. What it asks: **Approve running this code in Fusion?** — or **Approve a change to the design?** for a script that changes the design.
3. **Approve** runs it; **Reject** tells the agent not to. A script that changes the design runs as one Fusion command and is rolled back if it fails.
4. While the agent works, the send button becomes **Stop** (or press **Esc**). Questions you type meanwhile wait in a queue and are sent in turn; **✕** takes one out of the queue.

Before the card of a later attempt, the add-in first rehearses the script inside a Fusion command that is always rolled back, so a script that would fail is caught before you are asked.

## Answers as tables

![An answer with a table](images/answer-table.png)

1. The script the agent ran (click to see the code and its output).
2. **Approved** — your decision is recorded in the conversation.
3. The answer as a table. **Copy** under the answer and **Copy code** on a code block are there to copy them.

## Beyond the Design workspace

The agent reads more than the design's bodies and parameters:

- *Manufacturing.* With a document open in the Manufacture workspace, it lists the setups and their operations — tool, spindle speed, cutting feed — and whether each toolpath is valid.

  ![The operations of a milling setup as a table](images/ask-manufacture.png)

- *Linked components.* It tells which components come from another file, which version of it they use and whether a newer one exists.

  ![The linked components of an assembly](images/ask-linked-components.png)

- *Electronics.* In a schematic it lists the parts with their packages and values, and the nets that join them.
- *Simulation.* Fusion's API does not give add-ins the loads, constraints or results of a simulation study. The agent says so rather than guessing, and reports what the design itself shows — bodies, materials, volume.

  ![The answer to a question about a simulation study](images/ask-simulation.png)

## Undoing a change

Every change the agent makes is one step of Fusion's **Undo**, named after the first comment of the script (for example "Set the thickness to 5 mm"). Press **Undo** in Fusion (Ctrl+Z) to take it back, and **Redo** (Ctrl+Y) to put it back — or ask the agent:

![A change, then "Undo that change."](images/undo-change.png)

1. You ask: "Undo that change."
2. The agent asks first — **Approve a change to the design?** — and lists the steps it will undo by name.
3. It tells you what was undone.

![The card before an undo lists the step by name](images/undo-card.png)

The agent undoes only its own changes of this conversation, newest first: one, several ("Undo the last two changes") or all of them ("Undo every change you made in this chat"). If your own work in Fusion is on top of its change, it refuses instead of undoing yours. "Redo it." puts an undone change back — until another change is made.

## Seeing how the agent thinks

Turn on **⚙ → Agent → Show the model's thinking** to see a **Thinking** row above each answer or tool call. Click a row to open it.

![A Thinking row and a tool row opened](images/thinking-expanded.png)

## Attaching images and PDFs

Attach files with the 📎 button in the input: Fusion opens a dialog (**Attach images or PDF**). The files show as chips above the input (✕ removes one) and in your question. Dropping files on the pane does not work in Fusion — use the 📎 button.

![The dialog of the 📎 button](images/attachment-dialog.png)

Images go to models that can see images (for example a llama.cpp server started with an image projector, `--mmproj`, and **Image input** on). With a text-only model the pane tells you so — see [Troubleshooting](09-troubleshooting.md). PDFs work with any model: the agent reads them with a tool.

![An image attached to a question](images/attachment-image.png)

## Past questions and commands

- **↑** in an empty input lists your past questions (kept across Fusion sessions); **Tab** puts the selected one back in the input.
- **/** starts a command — **/new**, **/compact [focus]** (summarize the conversation so far to free context), **/settings**, **/skills**, **/clear-learned-skill** (clear the rules Fix the skill learned — a copy is kept), **/help**.

![/help lists the commands](images/slash-help.png)

## Bypass mode

For a session you trust, bypass mode grants every approval without asking. It is shown in a warning colour (the input's frame and the mode button turn red); **Shift+Tab** or the mode button under the input turns it on and off.

![Bypass mode on](images/bypass-mode.png)

> **Built with the SDK** — the answer, the tool rows and the Thinking rows are the SDK's event stream (`RunTurnEventsAsync`); the approval card is the add-in's answer to the SDK's approval handler; attachments and `/compact` are SDK features. See [API — AgentEvent](../../../API.md#agentevent), [Safety](../../../SAFETY.md#the-approval-handler-contract), [Attachments](../../../ATTACHMENTS.md), [Sessions — Context compression](../../../SESSIONS.md#context-compression).
