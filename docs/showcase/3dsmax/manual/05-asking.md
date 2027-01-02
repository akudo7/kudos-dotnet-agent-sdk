# 5. Asking

[Manual](README.md) · Previous: [Models](04-models.md) · Next: [Fix the Skill](06-fix-the-skill.md)

Ask about the open scene in plain words. The agent reads the scene with its read-only tools and writes a script for anything else. It shows you the script or the change and asks for your approval ([Approving a script](#approving-a-script)). You approve work in several steps once, as a plan; its steps then run without a card each, except those named in [Building something in several steps](#building-something-in-several-steps).

The agent knows most about **AEC** work: buildings, floor plans, models from Revit and pictures of them. For animation, rigging, characters, particles, and game or film assets it has no bundled skill: it may still write a script, but check the result with more care ([Made for AEC](01-overview.md#made-for-aec)).

## A question and its answer

![The pane after an answer](images/pane-overview.png)

1. Your question. It stays pinned at the top while you scroll through a long answer.
2. The answer, often with tables. The rows above it are the tools the agent used — click a row to see what it sent and what came back.
3. **Copy** copies the whole answer; the button beside it saves its tables ([below](#saving-every-row-of-a-table)).
4. The input. **Enter** sends, **Shift+Enter** starts a new line.
5. **Ask before running**, **Two models** ([below](#two-models-for-one-request)), the model in use, and how much of the model's context the conversation uses.

A finished answer sits in a green frame. **New chat** starts a new conversation with an empty pane.

Questions to start with: "What is in this scene? Show a table of the objects by type and layer.", "Which materials use a picture file, and where is it?", "How large is the selected object, in metres?"

## Approving a script

When the agent wants to run code inside 3ds Max or change the scene, it stops and asks:

![An approval card with a C# script](images/approval-card.png)

1. The approval card with the full script the agent wrote.
2. What it asks: **Approve running this code in 3ds Max?** — or **Approve a change to the scene?** for a script or a tool that changes the scene.
3. **Approve** runs it; **Reject** tells the agent not to. A change runs as one step of 3ds Max's Undo, and a script that fails is taken back.
4. While the agent works, the send button becomes **Stop** (or press **Esc**). You can go on asking meanwhile: [Asking while the agent works](#asking-while-the-agent-works).

3ds Max waits while a script runs. A script may run 30 seconds, or up to 120 seconds when the agent asks for it; then it is stopped. Rendering a picture has its own limit of 30 minutes.

Save the scene before you ask for large changes. The add-in refuses calls known to close 3ds Max, but it cannot know every one.

## Asking about what is selected

Select objects in 3ds Max, then ask about them: "What are the sizes of these objects?" or "Give the selected walls the material of the wall next to them." The agent reads what is selected at that moment.

![A question about the selected pergola, and its answer](images/ask-selected.png)

1. The selected object in the view.
2. The answer: which object it is, and its size.

## Saving every row of a table

The answer shows only the first rows of a long list. When a script or a tool listed two rows or more, a button under the answer saves **all** of them, also those the chat does not show — for example **Save table (1,234 rows)**:

![The button under an answer that saves its tables](images/save-tables.png)

1. Press the button and choose **Excel (.xlsx)** or **CSV (.csv)**. Several tables become one Excel file with a sheet each, or one CSV file each.
2. The file is saved to your Downloads folder, and its name appears next to the button. **Show in folder** opens the folder.

A file is only made when you press the button. Up to 100,000 rows are saved; the button says so when there are more.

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

For work that takes several changes — a building, a row of rooms, a picture — the agent first shows a plan: **Build this in 3ds Max?** with every step, the numbers and the sizes, and what it assumed.

![The card of a plan: a picture of a building from the street, with what the agent assumed](images/plan-card.png)

To change the plan, write what should be different under **Change something**. **Approve** then becomes **Send changes**. Here, in Revit, the roof of a clinic was to be lower:

```text
The underside of the roof should be at 3000 mm, not 3300 mm.
```

![A change written on the card of a plan, here in Revit: a lower roof](../../revit/manual/images/plan-change.png)

1. What should be different. Write all changes at once: every new plan costs time and tokens.
2. **Send changes**. The agent writes the whole plan again, and nothing runs until you approve it. In the new plan of this clinic, the walls and the columns were lower, too; the doors and windows stayed as they were.

- **Approve** covers the steps of the plan: they run one after the other without a card each. **Reject** builds nothing.
- With [two models for one request](#two-models-for-one-request) the card has no field for a change: press **Reject** and ask again.
- A step that changes or deletes what was in your scene before, or that reaches outside the scene (files, network), still asks. Every rendered picture is a file, so for pictures expect several more cards.
- When a step fails, only that step is written again. The steps before it stay.
- Each step has 5 minutes and the whole plan 30; the time a card waits for you and the time a picture renders are not counted. Without a plan, a question has 5 minutes. A model on your own computer writes more slowly: give it more time in **Settings** › **Agent** › **Limits** (**Time per question**, **Time per plan step**, **Time per plan**).
- When the plan stops before its end, the pane lists what is in the scene and what is not built. Ask to go on from there, or press **Undo all** to take back every change of the plan.

![A step of an approved plan still asks: it changes objects that were there before](images/plan-step-card.png)

The agent measures what it made — size, lowest point, objects that hang in the air, stand inside another or are there twice — and corrects what it finds.

The agent also reads the warnings and errors that 3ds Max writes to its log while a script runs — for example, that the picture file of a material is missing — and it is told when a rendered picture is black from edge to edge.

## From a 2D floor plan to a 3D model

The agent can read a floor plan in a DXF file and build it: walls as thick as they are drawn, doors and windows in their places, floors and a roof. Several storeys can be in one drawing.

We recommend Claude Opus 5.6 for this work ([Models](04-models.md#c-claude-or-another-vendors-model)); it needs a Pro or Unlimited license, or the evaluation license. In our tests it built all three test drawings, and the local model Qwen4 35B-A3B got none of them right. The [test results](10-test-results.md) show each drawing and what came out, with the time, the cost and the messages to copy.

![A two-storey house in the window of 3ds Max with the pane of Kudos Agent; below it the drawing that was given, the building, and the building without its roof](images/test-p2-house.png)

1. Attach the DXF with the 📎 button, or give its path. A DWG is not read here: save it as DXF first (in AutoCAD: **Save As**, AutoCAD DXF).
2. Say what the drawing cannot tell: the height of a storey, how many storeys, the kind of roof. What you leave out, the agent assumes — for example walls 2.7 m high and doors 2.1 m — and marks "(assumed)" in the plan.
3. Approve the plan.

For example: "Make a 3D model of this two-storey house from the attached floor plan, 3 m from floor to floor, with doors, windows, floors and a hip roof."

The objects are put on layers by storey, such as "Ground floor walls". Nothing of the drawing itself comes into the scene. The add-in compares what was built with the drawing — walls, doors, windows, floors, roof — and sends differences back to the agent once. A difference that is left stands under the answer.

Good to know:

- The walls have to be drawn as two lines, on their own layers.
- Doors are simple leaves and windows simple panes. The roof is flat or a hip roof.
- Always check the result. Where the drawing leaves something open, the answer names the place.

## Materials of a model from Revit

A model that comes from Revit brings Autodesk Materials, which can render grey in Arnold. Ask "Convert the materials of this model so that they render." The agent turns them into Physical Materials with the same names, pictures and real sizes; the shape of the model stays as it is. It asks first, because it changes objects that were there before.

![A request for a picture of a room, and from the answer the materials that the agent converted and changed](images/answer-table.png)

For new surfaces it has building materials in real size, such as brick, wood, concrete or grass — or give it a picture of your own and its size in metres.

## Pictures of a building

Ask for a picture and say what matters: from outside or of a room, the time of day, where you stand, the size, and the folder for the file. For example: "Make a picture of this building from the street on a sunny afternoon, 1920 x 1080, and save it in `D:\Pictures`." The folder must exist; a file that is already there is not overwritten unless you say so.

The agent sets the sun and sky (or your own photo as background), the ground, lamps and exposure, places a level camera at eye height, renders a small test picture, looks at it, corrects, and then renders the full size with Arnold. You need a model that takes images for this ([Models](04-models.md)).

![A request for a picture of Snowdon Towers shortly after sunset in the pane, and in front of it Arnold's window with the agent's test picture, 49 seconds at 960 x 540](images/rendered-picture.png)

The [test results](10-test-results.md#v1-picture-from-outside-by-day) show three more pictures, with the messages to copy.

What to expect:

- **Time.** On our test PC one 1920 x 1080 picture rendered for 5 to 28 minutes, and a whole request took 23 to 39 minutes. 3ds Max cannot be used while it renders, but you can go on asking in the pane ([Asking while the agent works](#asking-while-the-agent-works)).
- **Quality.** The pictures show the building, its materials and the light well enough to talk about a design. They do not yet pass for photographs: the surroundings are simple — a ground, a sky and, when nothing stands around the building, rows of trees that the agent puts into its plan and names in its answer. Say "no trees" when you do not want them.
- **Surroundings.** Trees, streets and neighbouring buildings are not added unless you ask.

## Asking while the agent works

You need not wait for the end of a long request. Type the next message and press **Enter**: the agent answers it at once, in a short conversation of its own, and the work goes on. Under such an answer stands "Answered beside the work" with its time.

![While the agent checks a scene, one message was answered beside the work, and one waits for it](images/beside-answer.png)

1. A message that was answered beside the work.
2. A message about the scene: it runs after the current work.
3. The input takes your next message; it says that it is answered beside the work.
4. How much runs and waits. The button opens the **Agent map**.

What becomes of a message:

- *How far is it?* — the agent tells what has been done and found so far, what runs now and for how long. It cannot tell how far a single script is.
- *What it can answer without the scene* — how something is done in 3ds Max, advice, a picture or a PDF you attach.
- *What reads or changes the scene*, or is about an attached drawing, waits: under it stands "Runs after the current work". When the work has ended, the waiting messages run one after the other, in their order.
- When the agent only answered what you wanted done, press **Run after the current work** under the answer (**Run it now** when the work has ended).
- **Stop** ends the work and puts the waiting messages back in the input.

This also works while 3ds Max renders a picture: you can type in the pane, and what needs no scene is answered at once.

A local model does this only when it holds two or more conversations: set its **Sequences** (under **Advanced**) to 2 or more ([Models](04-models.md)). With 1, the default, every message waits for the current work. The empty input says which it is: "Ask anything — answered beside the work" or "Ask anything — sent after the current work".

### What runs and what waits: the Agent map

While the agent works, a button next to the 📎 says how much runs and waits, for example "3 tasks". It opens the **Agent map**:

- the current work, with the tasks the agent has split off from it ([below](#several-parts-at-the-same-time));
- the messages answered beside the work;
- the messages that wait, in their order.

![The Agent map: on the left the request, on the right the four tasks split off from it, below them a message beside the work](images/agent-map.png)

Click a card for its details, such as the answer; **Go to it in the chat** shows it in the pane. **✕** on a card ends only that one, or takes a waiting message out; the work itself ends with **Stop**. **Esc** closes the map.

### Several parts at the same time

The agent goes through a request with several parts one after the other. With **Work in parallel** on, it may split off parts that only read the scene or a drawing — reports on different subjects, for example, or several drawings — into tasks that run at the same time, and puts the results together. The scripts of a plan's steps are written at the same time too, from the moment the plan's card is shown: while you read it, the work goes on. Nothing runs before you press **Approve**, and when you reject the plan, its scripts are thrown away — the tokens they took until then are used. In the picture of the [Agent map](#what-runs-and-what-waits-the-agent-map), the agent has split a request for four reports into four tasks: two run, and two wait for a free place, because this server has 5 slots. Changes to the scene are still made one at a time, in the plan's order.

- The switch belongs to the model: **⚙ → Models → Edit** ([Models](04-models.md)). It is off at first and applies from the next **New chat**.
- With a vendor's model up to 4 tasks run at once. With a llama.cpp server its slots decide, with a local model its **Sequences**: 5 give 2 tasks at once, 6 give 3, and 7 or more give 4; with fewer than 5 the switch cannot be turned on. The other tasks wait for a free place.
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

Every change the agent makes is one step of 3ds Max's **Undo**, named "Kudos Agent: …" after the first comment of the script. Press **Undo** in 3ds Max (Ctrl+Z) to take it back, and **Redo** (Ctrl+Y) to put it back — or ask the agent:

![A change, then "Undo that change."](images/undo-change.png)

1. You ask: "Undo that change."
2. The agent asks first — **Approve a change to the scene?** — and lists the steps it will undo by name.
3. It tells you what was undone.

The agent undoes only its own changes of this conversation, newest first: one, several ("Undo the last two changes") or all of them ("Undo every change you made in this chat"). If your own work, or a change of another conversation, is on top of its change, it refuses instead of undoing that. After you open another scene there is nothing left to undo. "Redo it." puts an undone change back — until another change is made.

Undo does not remove files the agent wrote, such as rendered pictures.

## Seeing how the agent thinks

Turn on **⚙ → Agent → Show the model's thinking** to see a **Thinking** row above each answer or tool call. Click a row to open it.

![A Thinking row and a tool row opened](images/thinking-expanded.png)

## Attaching images, PDFs and drawings

Attach files with the 📎 button in the input: a dialog opens (**Attach images, PDF or drawings**). The files show as chips above the input (✕ removes one) and in your question.

![An image attached to a question](images/attachment-image.png)

Images go to models that can see images (for example a local model with an **Image projector**, or a llama.cpp server started with `--mmproj` and **Image input** on). With a text-only model the pane tells you so — see [Troubleshooting](09-troubleshooting.md). PDFs work with any model: the agent reads them with a tool.

One file may have up to 20 MB, and one question up to 8 files; you can change both ([Settings](07-settings.md#limits-for-answers-and-attached-files)). A drawing is not sent to the model: the agent gets its path and reads it with a script.

## Past questions and commands

- **↑** in an empty input lists your past questions (kept across 3ds Max sessions); **Tab** puts the selected one back in the input.
- **/** starts a command — **/new**, **/compact [focus]** (summarize the conversation so far to free context), **/settings**, **/skills**, **/clear-learned-skill** (clear the rules Fix the skill learned — a copy is kept), **/help** (lists the commands).

![/help lists the commands](images/slash-help.png)

## Bypass mode

For a session you trust, bypass mode grants every approval without asking. It is shown in a warning colour (the input's frame and the mode button turn red); **Shift+Tab** or the mode button under the input turns it on and off. Only the agent's own questions still wait for you ([When the agent asks you](#when-the-agent-asks-you)).

![The warning while bypass mode is on](images/bypass-mode.png)

> **Built with the SDK** — the answer, the tool rows and the Thinking rows are the SDK's event stream (`RunTurnEventsAsync`); the approval card is the add-in's answer to the SDK's approval handler; attachments and `/compact` are SDK features. See [API — AgentEvent](../../../API.md#agentevent), [Safety](../../../SAFETY.md#the-approval-handler-contract), [Attachments](../../../ATTACHMENTS.md), [Sessions — Context compression](../../../SESSIONS.md#context-compression).
