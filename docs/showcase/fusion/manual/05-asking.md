# 5. Asking

[Manual](README.md) · Previous: [Models](04-models.md) · Next: [Fix the Skill](06-fix-the-skill.md)

Ask about the open design in plain words. The agent reads the design by writing Python against Fusion's API: it shows you the code and asks for your approval ([Approving a script](#approving-a-script)). You approve work in several steps once, as a plan; its steps then run without a card each, except those named in [Building something in several steps](#building-something-in-several-steps).

## A question and its answer

![The pane after a first answer](images/pane-overview.png)

1. A tool the agent used — click the row to see what it sent and what came back.
2. The answer, often as a table.
3. The input. **Enter** sends, **Shift+Enter** starts a new line.
4. **Ask before running**, **Two models** ([below](#two-models-for-one-request)) and the model in use.
5. How much of the model's context the conversation uses.

A finished answer sits in a green frame. When you scroll back through a long answer, its question stays pinned at the top of the pane. **New chat** starts a new conversation with an empty pane.

## Approving a script

When the agent wants to run code inside Fusion, it stops and shows the code:

![An approval card](images/approval-card.png)

1. The approval card with the full Python the agent wrote.
2. What it asks: **Approve running this code in Fusion?** — or **Approve a change to the design?** for a script that changes the design.
3. **Approve** runs it; **Reject** tells the agent not to. A script that changes the design runs as one Fusion command and is rolled back if it fails.
4. While the agent works, the send button becomes **Stop** (or press **Esc**). You can go on asking meanwhile: [Asking while the agent works](#asking-while-the-agent-works).

Before the card of a later attempt, the add-in first rehearses the script inside a Fusion command that is always rolled back, so a script that would fail is caught before you are asked.

### While a long script runs

When a script runs longer than 3 seconds, Fusion's own progress window opens over the design. It says what the agent does, how long the script has run and how long it may run at most:

![Fusion's progress window while the agent reads a large design](images/long-script.png)

- Fusion goes on drawing, but takes no other clicks until the script has ended, so nothing is changed in the middle of it.
- **Cancel** ends the script, and everything it made is taken back. The agent does not run it again; it asks how to go on.
- One single step of Fusion that takes long, such as a large import, cannot be interrupted: the window stands still until that step is done.

## Answers as tables

![An answer with a table](images/answer-table.png)

1. The script the agent ran (click to see the code and its output).
2. **Approved** — your decision is recorded in the conversation.
3. The answer as a table. **Copy** under the answer and **Copy code** on a code block are there to copy them.

### Saving every row of a table

The answer shows only the first rows of a long list. When a script or a tool listed two rows or more, a button under the answer saves **all** of them, also those the chat does not show — for example **Save table (1,234 rows)**:

![The button under an answer that saves its tables](images/save-tables.png)

1. Press the button and choose **Excel (.xlsx)** or **CSV (.csv)**. Several tables become one Excel file with a sheet each, or one CSV file each.
2. The file is saved to your Downloads folder, and its name appears next to the button. **Show in folder** opens the folder.

A file is only made when you press the button. Up to 100,000 rows are saved; the button says so when there are more.

## Asking about what is selected

Select bodies or components in the design, then ask about them: "What is the volume of these bodies?" or "Which material does the selected component have?" The agent reads what is selected at that moment, without an approval card. When nothing is selected, it says so.

![A question about the selected wheel, and its answer](images/ask-selected.png)

1. The selected component in the design.
2. The answer: which component it is, with its bodies and their materials.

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

For work that takes several changes — a machined part, a casting, an assembly — the agent first shows a plan: **Build this in Fusion?** with every step, the numbers and the sizes, and what it assumed.

![The card of a plan: an indexing unit, part by part](images/plan-card.png)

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
- A step that changes or deletes what was in your design before, or that reaches outside Fusion (files, network), still asks.
- When a step fails, only that step is written again. The steps before it stay. To correct a step, the agent may take back its own steps of the plan without another card; it never takes back your work that way.
- While the plan runs, the view moves only when the model has outgrown it, so that everything built is in sight. Between those moments it stays where you put it.
- Each step has 5 minutes and the whole plan 30. Without a plan, a question has 5 minutes. A model on your own computer writes more slowly: give it more time in **Settings** › **Agent** › **Limits** (**Time per question**, **Time per plan step**, **Time per plan**).
- When the plan stops before its end, the pane lists what was built and what is missing. Ask to go on from there, or press **Undo all** to take back every change of the plan.
- After it has answered, "Undo everything you made for this request." takes the bodies back too.

## From a 2D part drawing to a 3D model

The agent can read the drawing of a machine part and build it as a solid with parameters: turned and milled parts, castings with bosses and ribs, holes from any side. From an assembly drawing with its part drawings it makes the parts and puts them in their places.

We recommend Claude Opus 5.6 for this work ([Models](04-models.md#b-claude-or-another-vendors-model)); it needs a Pro or Unlimited license, or the evaluation license. In our tests it built all three test drawings, and the local model Qwen4 35B-A3B got none of them right. The [test results](10-test-results.md) show each drawing and what came out, with the time, the cost and the messages to copy.

![A gear reducer housing in the window of Fusion with the pane of Kudos Agent; below it the drawing that was given, and the part from above and from below](images/test-k1-housing.png)

1. Save the drawing as a DXF file in text form — a DWG file is not read; export it as DXF first. Several sheets may be in one file.
2. Open a new design and give the path of the file, or attach it with the 📎 button.
3. Say what to build, in which units, and which sizes you want to change later. What the drawing leaves open, the agent assumes and marks "(assumed)" in the plan.
4. Approve the plan.

For example: "The drawing is C:\Drawings\bracket.dxf. Make a solid model of this bracket in millimetres. I want to change its thickness and its width later as parameters."

After each step the add-in measures what was made, and the agent compares it with the drawing: sizes, holes, places.

Good to know:

- The agent reads the views, outlines, holes, hidden edges, sections, dimensions and notes. A number written on the drawing counts, also where the lines are not to scale.
- A thread on the drawing becomes a tapped hole without the turns of the thread; say so when you want plain holes. Tolerances and surface marks do not change the model.
- A part with many features, or an assembly, takes a while — about 5 to 15 minutes each in our tests with Claude Opus 5.6.
- Always check the result against the drawing before you use it.

## Beyond the Design workspace

The agent reads more than the design's bodies and parameters:

- *Manufacturing.* With a document open in the Manufacture workspace, it lists the setups and their operations — tool, spindle speed, cutting feed — and whether each toolpath is valid.

  ![The operations of a milling setup as a table](images/ask-manufacture.png)

- *Linked components.* It tells which components come from another file, which version of it they use and whether a newer one exists.

- *Electronics.* In a schematic it lists the parts with their packages and values, and the nets that join them.
- *Simulation.* Fusion's API does not give add-ins the loads, constraints or results of a simulation study, but the report that you save from Fusion does: see [The results of a simulation study](#the-results-of-a-simulation-study). Without a report the agent says so rather than guessing, and reports what the design itself shows — bodies, materials, volume.

## The results of a simulation study

Ask about a solved study: how high the stress gets, how far the part bends, how small the safety factor is, what each constraint carries. The agent reads the report that you save from Fusion and answers with a table. This needs a Pro or Unlimited license, or the evaluation license.

![The compressor fan of a jet engine in Fusion's results, coloured by how far each region moves, next to the message and the agent's answer](images/ask-simulation.png)

1. Fusion's result: blue hardly moves, red moves the most, here the tips of the blades.
2. The agent's answer from the saved report, with the numbers first. Below it: the load compared with the force at the support, and what the study does not cover.

The message:

```text
I solved a static stress study of this jet engine fan and saved its report. How far do the blade tips move, how high does the stress get, and do the bolt holes carry the whole load? Show a table.
```

How it goes:

1. In the **SIMULATION** workspace, open the solved study and press **RESULTS**.
2. Press **REPORT**. In the window, select the load case on the left, then tick **Show Min**, **Show Max** and, further down, **Reaction Forces**. Without the first two, the report's table of results stays empty. A shape optimization has no such boxes: leave everything as it is.
3. Press **Save Report**, keep **Save to my computer** ticked, choose Documents, Desktop, Downloads or Pictures, and press **Save**.
4. Ask your question. If the report is in another folder, write where.

Good to know:

- The agent does not set up or solve a study, and it never starts one: solving can send your design to Autodesk's cloud and can cost money.
- It uses only a report of the design that is open, and of several the newest. When you change the design, solve again and save a new report.
- The report gives the smallest and the largest value of each result, not the place. Fusion shows the place in its results.
- We checked this with static stress and shape optimization studies. Reports of other kinds of study may look different.
- The safety factor is a number, not a release. Whether a part may be used is for its designer to decide.

We compared the values with Fusion's screen: see [Test Results](10-test-results.md#simulation-reports-compared-with-the-screen).

## Asking while the agent works

You need not wait for the end of a long request. Type the next message and press **Enter**: the agent answers it at once, in a short conversation of its own, and the work goes on. Under such an answer stands "Answered beside the work" with its time.

![While the agent checks a design in four steps, a message was answered beside the work](images/beside-answer.png)

1. A message that was answered beside the work, with its time.
2. The input takes your next message; it says that it is answered beside the work.
3. How much runs and waits. The button opens the **Agent map**.

What becomes of a message:

- *How far is it?* — the agent tells what has been done and found so far, what runs now and for how long. It cannot tell how far a single script is.
- *What it can answer without the design* — how something is done in Fusion, advice, a picture or a PDF you attach.
- *What reads or changes the design*, or is about an attached drawing, waits: under it stands "Runs after the current work". When the work has ended, the waiting messages run one after the other, in their order.
- When the agent only answered what you wanted done, press **Run after the current work** under the answer (**Run it now** when the work has ended).
- **Stop** ends the work and puts the waiting messages back in the input.

While a script runs, Fusion itself is busy and the pane stands still: what you type then reaches it only when the script has ended. Write your message before or after it.

### What runs and what waits: the Agent map

While the agent works, a button next to the 📎 says how much runs and waits, for example "3 tasks". It opens the **Agent map**:

- the current work, with the tasks the agent has split off from it ([below](#several-parts-at-the-same-time));
- the messages answered beside the work;
- the messages that wait, in their order.

![The Agent map: on the left the request, on the right the four tasks split off from it](images/agent-map.png)

Click a card for its details, such as the answer; **Go to it in the chat** shows it in the pane. **✕** on a card ends only that one, or takes a waiting message out; the work itself ends with **Stop**. **Esc** closes the map.

### Several parts at the same time

The agent goes through a request with several parts one after the other. With **Work in parallel** on, it may split off parts that only read the design or a drawing — reports on different subjects, for example, or several drawings — into tasks that run at the same time, and puts the results together. The scripts of a plan's steps are written at the same time too, from the moment the plan's card is shown: while you read it, the work goes on. Nothing runs before you press **Approve**, and when you reject the plan, its scripts are thrown away — the tokens they took until then are used. In the picture of the [Agent map](#what-runs-and-what-waits-the-agent-map), the agent has split a request with four questions into four tasks: two run, and two wait for a free place, because this server has 5 slots. Changes to the design are still made one at a time, in the plan's order.

- The switch belongs to the model: **⚙ → Models → Edit** ([Models](04-models.md)). It is off at first and applies from the next **New chat**.
- With a vendor's model up to 4 tasks run at once. With a llama.cpp server its slots decide: 5 give 2 tasks at once, 6 give 3, and 7 or more give 4; with fewer than 5 the switch cannot be turned on. The other tasks wait for a free place.
- It is not always faster. Every task uses tokens of its own, which a vendor charges for; tasks on your own GPU share it, so each one becomes slower. The time the agent waits for its tasks does not count for **Time per question**; each task has the same time of its own. For large requests give such a model more ([Settings](07-settings.md#agent)), or the work may be stopped at its limit.

## Two models for one request

*Unlimited edition, and the evaluation.* The model in use plans the request and helps, and a second model, the **work model**, carries it out. For example, a strong model reads the drawing and writes down every size and number, and a fast, less expensive model writes and runs the scripts from that.

First choose the work model, once: open **⚙ → Models** and press **Use for work** on it ([Models](04-models.md)). The model that plans is always the one marked **In use**.

![The list of models: one in use, one marked Work model, and the Use for work button of another](images/models-use-for-work.png)

Then press the switch under the input box, next to **Ask before running**, before you send a request:

| Switch | What happens |
|---|---|
| **Two models: ON** | The model in use plans, the work model carries it out. When the work model gets stuck, the model in use helps: first with advice, then by doing that step itself — at most three times in a request. |
| **Two models: OFF** | The model in use does everything, as always. |

While the switch is on, a line under the input box names the two models and says where your request is sent. After you send the request the switch goes back to **OFF**.

![The switch on: claude-opus-5-6 plans, claude-haiku-5-5 builds](images/two-models-on.png)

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

Attach files with the 📎 button in the input: Fusion opens a dialog (**Attach images, PDF or drawings**). The files show as chips above the input (✕ removes one) and in your question. Dropping files on the pane does not work in Fusion — use the 📎 button.

![The dialog of the 📎 button](images/attachment-dialog.png)

Images go to models that can see images (for example a llama.cpp server started with an image projector, `--mmproj`, and **Image input** on). With a text-only model the pane tells you so — see [Troubleshooting](09-troubleshooting.md). PDFs work with any model: the agent reads them with a tool.

One file may have up to 20 MB, and one question up to 8 files; you can change both ([Settings](07-settings.md#limits-for-answers-and-attached-files)).

![An image attached to a question](images/attachment-image.png)

## Past questions and commands

- **↑** in an empty input lists your past questions (kept across Fusion sessions); **Tab** puts the selected one back in the input.
- **/** starts a command — **/new**, **/compact [focus]** (summarize the conversation so far to free context), **/settings**, **/skills**, **/clear-learned-skill** (clear the rules Fix the skill learned — a copy is kept), **/help**.

![/help lists the commands](images/slash-help.png)

## Bypass mode

For a session you trust, bypass mode grants every approval without asking. It is shown in a warning colour (the input's frame and the mode button turn red); **Shift+Tab** or the mode button under the input turns it on and off. Only the agent's own questions still wait for you ([When the agent asks you](#when-the-agent-asks-you)).

![Bypass mode on](images/bypass-mode.png)

> **Built with the SDK** — the answer, the tool rows and the Thinking rows are the SDK's event stream (`RunTurnEventsAsync`); the approval card is the add-in's answer to the SDK's approval handler; attachments and `/compact` are SDK features. See [API — AgentEvent](../../../API.md#agentevent), [Safety](../../../SAFETY.md#the-approval-handler-contract), [Attachments](../../../ATTACHMENTS.md), [Sessions — Context compression](../../../SESSIONS.md#context-compression).
