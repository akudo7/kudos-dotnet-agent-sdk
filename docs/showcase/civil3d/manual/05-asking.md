# 5. Asking

[Manual](README.md) · Previous: [Models](04-models.md) · Next: [Fix the Skill](06-fix-the-skill.md)

Ask about the open drawing in plain words. The agent reads the drawing with its tools, and when it needs to compute or change something, writes C#, shows you the code and asks for your approval ([Approving a script](#approving-a-script)). You approve work in several steps once, as a plan; its steps then run without a card each, except those named in [Building something in several steps](#building-something-in-several-steps).

## A question and its answer

![The pane after a first answer](images/pane-overview.png)

1. A tool the agent used — click the row to see what it sent and what came back. Reading tools need no approval.
2. The answer as a table.
3. The input. **Enter** sends, **Shift+Enter** starts a new line.
4. **Ask before running**, **Two models** ([below](#two-models-for-one-request)) and the model in use.
5. How much of the model's context the conversation uses.

A finished answer sits in a green frame. When you scroll back through a long answer, its question stays pinned at the top of the pane — click it to go to the question. **New chat** starts a new conversation with an empty pane.

## Approving a script

When the agent wants to run code inside Civil 3D, it stops and shows the code:

![An approval card](images/approval-card.png)

1. The approval card with the full code the agent wrote.
2. What it asks: **Approve running this code in Civil 3D?** — or **Approve a change to the drawing?** for a script that modifies the drawing or a block insertion.
3. **Approve** runs it; **Reject** tells the agent not to. Code that changes the drawing runs in one transaction and is rolled back if it fails.
4. While the agent works, the send button becomes **Stop** (or press **Esc**). You can go on asking meanwhile: [Asking while the agent works](#asking-while-the-agent-works).

## Answers as tables

![An answer with a table](images/answer-table.png)

1. The script the agent ran (click to see the code and its output).
2. **Approved** — your decision is recorded in the conversation.
3. The answer as a table. Right-click a table to copy it as Markdown or for Excel.
4. **Copy** copies the whole answer. **Save table** beside it saves every row of its tables ([below](#saving-every-row-of-a-table)).

### Saving every row of a table

The answer shows only the first rows of a long list. When a script or a tool listed two rows or more, a button under the answer saves **all** of them, also those the chat does not show — for example **Save table (1,234 rows)**:

![The button under an answer that saves its tables](images/save-tables.png)

1. Press the button and choose **Excel (.xlsx)** or **CSV (.csv)**. Several tables become one Excel file with a sheet each, or one CSV file each.
2. The file is saved to your Downloads folder, and its name appears next to the button. **Show in folder** opens the folder.

A file is only made when you press the button. Up to 100,000 rows are saved; the button says so when there are more. The list of layers is not in the file, because the agent always reads it whole: use **Copy** for it.

## Asking about what is selected

Select objects in the drawing, then ask about them: "What is the total length of these lines?" or "On which layers are the selected objects?" The agent reads what is selected at that moment, without an approval card. When nothing is selected, it says so.

![A question about the selected surface, and its answer](images/ask-selected.png)

1. The selected surface; Civil 3D shows its triangles.
2. The answer: which object it is, and between which elevations it lies.

## When the agent asks you

A short request leaves things open. A size, a type or a place that has a usual value does not stop the agent: it takes a usual one and marks it "(assumed)". When it is open **what** to build, and a wrong guess would mean doing it again, the agent asks first, on a card with up to four questions.

The card, here in Revit, after the request "We need somewhere to keep our bicycles at the office. Please model it.":

![The card with the agent's questions about a bicycle shelter, here in Revit](../../revit/manual/images/question-card.png)

1. Choose an answer to each question. The first one is what the agent recommends.
2. Or write your own under **Other**, in any language. It can have several lines: Enter starts a new one.
3. Press **Continue**. For what you left open, the agent takes the answer it recommends and marks it "(assumed)". **You decide** does that for every question.

- The card comes in bypass mode, too: it asks what you want, not whether something may run.
- The time the card waits for you is not counted. Your answers stand in the chat, and they hold when the agent has to start again.
- When another agent asks over [A2A](07-settings.md#a2a), no card shows: it gets the questions back as the answer and answers them in its next message of the same conversation.
- How often the agent may ask during one request: **Settings** › **Agent** › **Limits** › **Questions per request**. Empty = no limit; 0 = it never asks and goes on with usual values.

## Building something in several steps

For work that takes several changes — a road from its plan, a pipe network, the ground of a site — the agent first shows a plan: **Build this in Civil 3D?** with every step, the numbers and the sizes, and what it assumed.

![The card of a plan: an access road](images/plan-card.png)

1. The steps, with their sizes and what the agent assumed. Scroll to see all of them.
2. What should be different, when you want to change the plan.
3. Your decision.

To change the plan, write what should be different under **Change something**. **Approve** then becomes **Send changes**. Here, in Revit, the roof of a clinic was to be lower:

```text
The underside of the roof should be at 3000 mm, not 3300 mm.
```

![A change written on the card of a plan, here in Revit: a lower roof](../../revit/manual/images/plan-change.png)

1. What should be different. Write all changes at once: every new plan costs time and tokens.
2. **Send changes**. The agent writes the whole plan again, and nothing runs until you approve it. In the new plan of this clinic, the walls and the columns were lower, too; the doors and windows stayed as they were.

- **Approve** covers all steps of the plan: they run one after the other without a card each. **Reject** builds nothing.
- With [two models for one request](#two-models-for-one-request) the card has no field for a change: press **Reject** and ask again.
- A step that changes or deletes what was in your drawing before, or that reaches outside Civil 3D (files, network), still asks.
- When a step fails, only that step is written again. The steps before it stay. To correct a step, the agent may take back its own steps of the plan without another card; it never takes back your work that way.
- While the plan runs, the view moves only when the model has outgrown it, so that everything built is in sight. Between those moments it stays where you put it.
- Each step has 5 minutes and the whole plan 30. Without a plan, a question has 5 minutes. A model on your own computer writes more slowly: give it more time in **Settings** › **Agent** › **Limits** (**Time per question**, **Time per plan step**, **Time per plan**).
- When the plan stops before its end, the pane lists what was built and what is missing. Ask to go on from there, or press **Undo all** to take back every change of the plan.
- After it has answered, "Undo everything you made for this request." takes the objects back too.

## From a 2D civil drawing to Civil 3D objects

The agent can turn a flat drawing — lines, texts and tables — into Civil 3D's own objects, which keep stations, slopes and volumes:

- *The ground.* A surface from the contour lines and spot heights of a survey.
- *A road.* An alignment, its design profile and a corridor, from the plan and its tables.
- *Pipes.* A pipe network with its structures, from a drainage plan.

We recommend Claude Opus 5.6 for this work ([Models](04-models.md#c-claude-or-another-vendors-model)); it needs a Pro or Unlimited license, or the evaluation license. In our tests it built all four test drawings — three at the first run, the storm drain at the second, after a correction of the add-in. The local model Qwen4 35B-A3B got none of the three we gave it right. The [test results](10-test-results.md) show each drawing and what came out, with the time, the cost and the messages to copy.

![An access road in the window of Civil 3D with the pane of Kudos Agent; below it the site plan that was given, and the road at an angle](images/test-s2-access-road.png)

1. Open the drawing.
2. Say what you want made, and what the drawing cannot tell. What you leave out, the agent assumes and marks "(assumed)" in the plan.
3. Approve the plan.

For example: "Make a ground surface from the contour lines and the spot heights in this drawing, and tell me its lowest and its highest point."

Good to know:

- A number in a table or a label counts more than what the lines measure. The answer says where the two differ.
- A contour whose height the agent cannot read is reported, not guessed.
- Your 2D lines and texts stay as they are.
- The agent reads the warnings and errors that Civil 3D adds to its Event Viewer while a script runs — a breakline that was left out, a height that was changed — also while that window is closed. It cannot read them when the window is closed and the drawing's setting **Show Event Viewer** is off; it is on in a new drawing.
- Always check the result: compare the lengths, stations and heights in the answer with your drawing.

## Asking while the agent works

You need not wait for the end of a long request. Type the next message and press **Enter**: the agent answers it at once, in a short conversation of its own, and the work goes on. Under such an answer stands "Answered beside the work" with its time.

- *How far is it?* — the agent tells what has been done and found so far, what runs now and for how long. It cannot tell how far a single script is.
- *What it can answer without the drawing* — how something is done in Civil 3D, advice, a picture or a PDF you attach.
- *What reads or changes the drawing*, or is about an attached drawing, waits: under it stands "Runs after the current work". When the work has ended, the waiting messages run one after the other, in their order.
- When the agent only answered what you wanted done, press **Run after the current work** under the answer (**Run it now** when the work has ended).
- **Stop** ends the work and puts the waiting messages back in the input.

While a script runs, Civil 3D itself is busy and the pane takes no input: write your message before or after it.

A local model does this only when it holds two or more conversations: set its **Sequences** (under **Advanced**) to 2 or more ([Models](04-models.md)). With 1, the default, every message waits for the current work. The empty input says which it is: "Ask anything — answered beside the work" or "Ask anything — sent after the current work".

![While the agent checks a drawing in four steps, a message was answered beside the work](images/beside-answer.png)

1. A message that was answered beside the work, with its time.
2. The input takes your next message; it says that it is answered beside the work.
3. How much runs and waits. The button opens the **Agent map**.

### What runs and what waits: the Agent map

While the agent works, a button next to the 📎 says how much runs and waits, for example "3 tasks". It opens the **Agent map**:

- the current work, with the tasks the agent has split off from it ([below](#several-parts-at-the-same-time));
- the messages answered beside the work;
- the messages that wait, in their order.

![The Agent map: on the left the request, on the right the four tasks split off from it](images/agent-map.png)

Click a card for its details, such as the answer; **Go to it in the chat** shows it in the pane. **✕** on a card ends only that one, or takes a waiting message out; the work itself ends with **Stop**. **Esc** closes the map.

### Several parts at the same time

The agent goes through a request with several parts one after the other. With **Work in parallel** on, it may split off parts that only read the drawing or a drawing — reports on different subjects, for example, or several drawings — into tasks that run at the same time, and puts the results together. The scripts of a plan's steps are written at the same time too, from the moment the plan's card is shown: while you read it, the work goes on. Nothing runs before you press **Approve**, and when you reject the plan, its scripts are thrown away — the tokens they took until then are used. In the picture of the [Agent map](#what-runs-and-what-waits-the-agent-map), the agent has split a request with four questions into four tasks: two run, and two wait for a free place, because this server has 5 slots. Changes to the drawing are still made one at a time, in the plan's order.

- The switch belongs to the model: **⚙ → Models → Edit** ([Models](04-models.md)). It is off at first and applies from the next **New chat**.
- With a vendor's model up to 4 tasks run at once. With a llama.cpp server its slots decide, with a local model its **Sequences**: 5 give 2 tasks at once, 6 give 3, and 7 or more give 4; with fewer than 5 the switch cannot be turned on. The other tasks wait for a free place.
- It is not always faster. Every task uses tokens of its own, which a vendor charges for; tasks on your own GPU share it, so each one becomes slower. The time the agent waits for its tasks does not count for **Time per question**; each task has the same time of its own. For large requests give such a model more ([Settings](07-settings.md#agent)), or the work may be stopped at its limit.

## Two models for one request

*Unlimited edition, and the evaluation.* The model in use plans the request and helps, and a second model, the **work model**, carries it out. For example, a strong model reads the drawing and writes down every size and number, and a fast, less expensive model writes and runs the scripts from that.

First choose the work model, once: open **⚙ → Models** and press **Use for work** on it ([Models](04-models.md)). The model that plans is always the one marked **In use**.

![The Use for work button, and the message after it was pressed on claude-haiku-5-5](../../revit/manual/images/models-use-for-work.png)

Then press the switch under the input box, next to **Ask before running**, before you send a request:

| Switch | What happens |
|---|---|
| **Two models: ON** | The model in use plans, the work model carries it out. When the work model gets stuck, the model in use helps: first with advice, then by doing that step itself — at most three times in a request. |
| **Two models: OFF** | The model in use does everything, as always. |

While the switch is on, a line under the input box names the two models and says where your request is sent. After you send the request the switch goes back to **OFF**.

![The switch on: claude-opus-5-6 plans, claude-haiku-5-5 builds](../../revit/manual/images/two-models-on.png)

In the picture, bypass mode is on: the button on the left says **Bypass permissions** instead of **Ask before running**.

Good to know:

- Both models get your request and the attached files, and the model that plans also gets what was said in this chat before (the last six questions and answers). With models of two companies, both companies receive what is sent.
- What changes something still asks you first, as with one model. The plan of the first model shows as a row in the chat; click the row to read it.
- The model in use also looks at the result when the add-in could not compare it with a drawing.
- After such a request the model in use starts a new conversation in the same chat. It gets the last six questions and answers, not the scripts and pictures from before.
- Planning uses tokens of its own. For a small change, leave the switch **OFF**.
- Such a request may take longer: at least 15 minutes for each step and 90 for the whole plan, or your own limits when they are longer.
- At the end a line says what each model did, how long it took and how many tokens it used.

## Undoing a change

Every change the agent makes is one step of Civil 3D's **Undo** — one approved script that modifies the drawing, or one inserted block. Press **Undo** in Civil 3D (`U` or Ctrl+Z) to take it back — or ask the agent. Civil 3D keeps no Redo for a change to its own objects (an alignment, a surface …) once it is undone; Redo brings back changes to AutoCAD objects (**Redo**, Ctrl+Y):

![A change, then "Undo that change."](images/undo-change.png)

1. The change: the agent wrote the description of an alignment after you approved it.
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

One file may have up to 20 MB, and one question up to 8 files; you can change both ([Settings](07-settings.md#limits-for-answers-and-attached-files)).

## Past questions and commands

- **↑** in an empty input lists your past questions (kept across Civil 3D sessions); **Tab** puts the selected one back in the input.
- **/** starts a command — **/new**, **/compact [focus]** (summarize the conversation so far to free context), **/settings**, **/skills**, **/clear-learned-skill** (clear the rules Fix the skill learned — a copy is kept), **/help**:

![/help lists the commands](images/slash-help.png)

1. The commands and what they do.

## Bypass mode

For a session you trust, bypass mode grants every approval without asking. It is shown in a warning colour; **Shift+Tab** or the mode button under the input turns it on and off. Only the agent's own questions still wait for you ([When the agent asks you](#when-the-agent-asks-you)).

![Bypass mode on](images/bypass-mode.png)

1. The warning while bypass mode is on.
2. The mode button under the input.

> **Built with the SDK** — the answer, the tool rows and the Thinking rows are the SDK's event stream (`RunTurnEventsAsync`); the approval card is the add-in's answer to the SDK's approval handler; attachments and `/compact` are SDK features. See [API — AgentEvent](../../../API.md#agentevent), [Safety](../../../SAFETY.md#the-approval-handler-contract), [Attachments](../../../ATTACHMENTS.md), [Sessions — Context compression](../../../SESSIONS.md#context-compression).
