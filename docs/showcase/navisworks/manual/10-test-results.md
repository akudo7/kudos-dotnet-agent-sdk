# 10. Test Results

[Manual](README.md) · Previous: [Troubleshooting](09-troubleshooting.md)

We gave Kudos Agent for Navisworks the IFC models of three buildings and asked for work that comes up in coordination: bringing models together and counting, a clash check, and viewpoints for a review. This chapter shows what came out, with which model, and what it took in time and money. The messages we sent are printed in full, so you can copy one and change it for your own work.

## Results at a glance

| Task | Claude Opus 5.6 | [Opus 5.6 plans, Haiku 5.5 builds](05-asking.md#two-models-for-one-request) | Qwen4 35B-A3B |
|---|---|---|---|
| [N1: Clinic, models merged and counted](#n1-clinic-models-merged-and-counted) | Passed · 3 min · $0.46 | Not tested | Passed · 7 min |
| [N2: House, clash check of the services](#n2-house-clash-check-of-the-services) | Passed · 3 min · $0.45 | Not tested | Passed · 6 min |
| [N3: Kindergarten, viewpoints for the review](#n3-kindergarten-viewpoints-for-the-review) | Passed at the 2nd run · 8 min · $4.52 | Not tested | Not passed · 21 min<br>5 of 8 viewpoints right |

- Claude Opus 5.6 passed all three. N1 and N2 passed at the first run. N3 did not: the time for a question ran out before the file was saved. We corrected the add-in, and the second run passed.
- Qwen4 35B-A3B passed N1 and N2, but not reliably. When we ran them once more on another development build, neither passed: one of the 18 search sets held 49 beams instead of 29, and the clash check found 15 of the 16 clashes. N3 did not pass in two runs.
- Reference data measured with large models, without a language model: [Reference: model size and processing time](#reference-model-size-and-processing-time).
- Each task ran only once to three times, so this is not a success rate: the same message can end differently the next time. Always check the result before you use it.

## How we tested

- The models were made for this test. Each task is one message in a new chat. We approved the cards and did nothing by hand.
- A program of ours, not the agent, compared the saved file with the answer we had written down before: the elements in each search set, the clashes that are in the models, and for each viewpoint its name, its comment, its colours and what the camera shows.
- For N3 our measuring program was wrong at first. We corrected it and measured the same result again.
- The tests ran from December 25 to 27, 2026, with development builds of the add-in. Where a fault of the add-in stopped a run and we corrected it, this chapter says so.
- The time runs from sending the message to the end of the answer. The cost is calculated from the tokens used and Anthropic's prices in December 2026: for Opus 5.6, $4 per million input tokens and $20 per million output tokens, with other prices for cached input. Prices change. Qwen4 ran on our own PC, so it has no price per token.

| Setting | Claude Opus 5.6 | Qwen4 35B-A3B |
|---|---|---|
| Where the model runs | Anthropic's API | a llama.cpp server on our own PC with two NVIDIA RTX 3090 (24 GB each), model file IQ4_XS |
| Reasoning effort | Default (medium) | high |
| Max tokens per answer | 32,000 | 32,000 |
| Time per question, plan step, plan | 5, 5 and 30 minutes | 20, 15 and 90 minutes |
| Can look at pictures | yes | no |

The pictures of the results show the window of Navisworks with the pane of Kudos Agent on the right, after the answer. A strip on the left is cut off, and the line with our test license is left blank.

## N1: Clinic, models merged and counted

Three IFC models: architecture, structure and services. The message:

```text
In C:\Plans\n1-clinic there are three models of our clinic: clinic-architecture.ifc, clinic-structure.ifc and
clinic-services.ifc. Please bring them together in one file and save it as
C:\Plans\n1-clinic\coordination.nwf.
In that file I need a saved search set for each of the kinds below, with exactly these names, and then a table
with the name of each set and how many there are.

From the architecture model:
- Exterior walls
- Partition walls
- Swing doors
- Sliding doors (the ones moved by hand)
- Automatic doors
- Exterior windows (the windows in the exterior walls)
- Suspended ceilings

From the structure model:
- Concrete columns
- Pad footings
- Ground beams
- Roof beams (main and secondary beams)

From the services model:
- Supply air ducts (straight pieces only, no fittings)
- Exhaust air ducts (straight pieces only, no fittings)
- Drain pipes (straight pieces only, no fittings)
- Cable trays (straight pieces only, no fittings)
- Air outlets (supply diffusers and exhaust grilles together)
- Light fittings
- Outdoor units (the air conditioning units outside, each unit counts as one)
```

*Claude Opus 5.6: passed, 3 min, $0.46.* The three models are in one saved file, and the 18 search sets hold the right 412 elements. The picture shows the merged model and, in the pane, the end of the answer.

![Clinic, models merged and counted: the window of Navisworks with the pane and the result of Claude Opus 5.6](images/test-n1-clinic.png)

*Qwen4 35B-A3B: passed, 7 min.* The three models and all 18 search sets are right.

![Clinic, models merged and counted: the window of Navisworks with the pane and the result of Qwen4 35B-A3B](images/test-n1-clinic-qwen4.png)

## N2: House, clash check of the services

Two IFC models: the house with its structure, and the services. The message:

```text
The two models of the house are in C:\Plans\n2-house: house-architecture-structure.ifc and house-services.ifc.
Please bring them together in one file and run a clash check of all ducts and pipes (water, gas and drains)
against the walls, the floors and the beams. Hard clashes, with a tolerance of 10 mm. The other parts of the
models are not in this check, we look at them later.
Then give me a table of the clashes, grouped by the building element that is hit: for each wall, floor or beam
that is hit its name, which ducts and pipes run into it, and where that is (storey, and the X, Y and Z
position in metres).
Save the file with the clash test in it as C:\Plans\n2-house\coordination.nwf.
```

*Claude Opus 5.6: passed, 3 min, $0.45.* The clash test found all 16 clashes and none too many. The picture shows the merged model and, in the pane, the end of the answer.

![House, clash check of the services: the window of Navisworks with the pane and the result of Claude Opus 5.6](images/test-n2-house.png)

*Qwen4 35B-A3B: passed, 6 min.* The clash test found all 16 clashes and none too many, but a sentence under the table counts them wrongly.

![House, clash check of the services: the window of Navisworks with the pane and the result of Qwen4 35B-A3B](images/test-n2-house-qwen4.png)

## N3: Kindergarten, viewpoints for the review

Two IFC models with German names: architecture and structure. The message:

```text
The two models of our kindergarten are in C:\Plans\n3-kindergarten: kita-architektur.ifc and
kita-tragwerk.ifc. Please prepare the file for our review meeting: both models in one file, saved as
C:\Plans\n3-kindergarten\review.nwf, with these eight saved viewpoints. Use exactly these names, and write a
comment on each viewpoint as described.

01 Storeys: the whole building from outside, coloured by storey as the parts are assigned in the models:
ground floor blue (RGB 0, 112, 192), upper floor green (0, 176, 80), roof red (192, 0, 0), foundations grey
(128, 128, 128). Comment: which colour is which storey.
02 Building parts: the whole building from outside, coloured by the property "Bauteil" that every part
carries: A orange (255, 153, 0), B purple (112, 48, 160). Comment: which colour is which building part.

The other six show the models in their own colours. Walls, slabs or the roof may be hidden or cut away where
they are in front.
03 Main entrance: the double door from outside into 0.01 Windfang, seen from outside. Comment: width and
height of this door.
04 Staircase 2: the stair in 0.20 Treppenhaus 2 with its railing. Comment: the height of the railing has to be
checked; say which height it has in the model.
05 Multi-purpose room: the room 0.09 Mehrzweckraum with its door to the outside. Comment: which floor finish
the room has.
06 Lift upper floor: the lift door on the upper floor. Comment: the fire rating of this door.
07 Kitchen door: the door between 0.07 Speiseraum and 0.08 Küche. Comment: the fire rating of this door.
08 Foyer column: the concrete column in 0.02 Foyer on the ground floor. Comment: its concrete grade.
```

*Claude Opus 5.6: passed at the 2nd run, 8 min, $4.52.* All eight viewpoints show what was asked for, with their colours and comments. About $2.90 of the cost came from a false warning of the add-in about taking pictures. We have corrected it since, but have not measured the cost again. Below the window are the eight viewpoints in their order.

![Kindergarten, viewpoints for the review: the window of Navisworks with the pane and the result of Claude Opus 5.6](images/test-n3-kindergarten.png)

*Qwen4 35B-A3B: not passed, 21 min.* Five of the eight viewpoints are right. In 01 two of 310 elements have no colour, 02 has no colours at all, and 03 looks at the entrance from the inside.

![Kindergarten, viewpoints for the review: the window of Navisworks with the pane and the result of Qwen4 35B-A3B](images/test-n3-kindergarten-qwen4.png)

## Reference: model size and processing time

This section is reference material. It gives processing times and memory use, measured with models of three sizes. The figures apply to the conditions below and are not guaranteed values.

### Conditions

| Item | Condition |
|---|---|
| Method | The add-in's tools were run directly, without a language model. Every two seconds it was recorded whether Navisworks answered. |
| Operations | The models are samples that come with Navisworks. They were searched, a clash test was run, and a table of every item was saved. |
| Date | January 2, 2027. This is the repeat of a test of December 31, 2026, after the add-in was made faster. |
| Software | Development build of the add-in |
| Environment | Virtual machine with 10 processor cores and 24 GB of memory |
| Scope | The add-in and Navisworks together. The times also depend on the speed of the PC and on the content of the model. |

### Results

|  | Small | Medium | Large |
|---|---|---|---|
| Model | enviro-dome, 11,411 items | architecture of a hospital, 53,763 items | architecture and structure of that hospital with seven more samples, 155,953 items |
| Reading the facts about the model | 0.4 s | 0.7 s | 3.4 s |
| Searching by name, first 500 rows | 0.4 s | 2.1 s | 8.0 s |
| Clash test | 853 clashes | 3,696 clashes | 7,177 clashes in 14.5 s, 40,561 items against each other |
| Saving a table of every item | 11,411 rows | 53,763 rows | 100,000 rows, the most a table can have |
| Longest time without an answer from Navisworks | 10.1 s | 9.4 s | 22.6 s |
| Most memory used | 1.0 GB | 1.2 GB | 1.2 GB |
| Changes left by a script that ran out of time | none | none | none |

### Notes

- Navisworks did not crash with these models. Their files were unchanged.
- Not tested: one more sample, `north.nwd` in the folder `Samples\bathcity`. It closes Navisworks 2027 when it is opened or appended. The add-in is not the cause: with the add-in removed, Navisworks closed as well, when the file was appended by hand on December 31, 2026, and when it was opened by hand on January 2, 2027. Autodesk lists an issue with opening this file as fixed in Navisworks 2026.3 (NW-63045, see [Fixes in Navisworks 2026.3](https://help.autodesk.com/cloudhelp/2026/ENU/Navisworks-Release-Notes/files/Navisworks_2026.3_fixes.htm)). On January 2, 2027, neither [Fixes in Navisworks 2027](https://help.autodesk.com/cloudhelp/2027/ENU/Navisworks-Release-Notes/files/Navisworks_2027_fixes.htm) nor [Known Issues in Navisworks 2027](https://help.autodesk.com/cloudhelp/2027/ENU/Navisworks-Release-Notes/files/Navisworks_2027_known_issues.htm) named it.
- Very large models: Navisworks does not answer while the add-in goes through every item. With 156,000 items this took 6 seconds in a search by name, 10 seconds for counting the items of each type, and up to 23 seconds for a table of every item. A question about a part of the model is recommended, for example one level or one file.
- Saved tables have up to 100,000 rows. A longer table is cut there, and its last row gives the full number.

> **Built with the SDK** — the SDK recorded every run with a language model in this chapter: the messages, the scripts and what they returned. It does the same with your conversations, in the session folder under `%LocalAppData%\Kudos\NavisworksAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
