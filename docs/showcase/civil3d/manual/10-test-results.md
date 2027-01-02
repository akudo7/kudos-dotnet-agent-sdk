# 10. Test Results

[Manual](README.md) · Previous: [Troubleshooting](09-troubleshooting.md)

We gave Kudos Agent for Civil 3D four civil drawings and asked for the Civil 3D objects they show. This chapter shows what came out, with which model, and what it took in time and money. The messages we sent are printed in full, so you can copy one and change it for your own work.

## Results at a glance

| Task | Claude Opus 5.6 | [Opus 5.6 plans, Haiku 5.5 builds](05-asking.md#two-models-for-one-request) | Qwen4 35B-A3B |
|---|---|---|---|
| [S1: Ground from a survey](#s1-ground-from-a-survey) | Passed · 6 min · $1.35 | Not tested | Not passed · 34 min<br>Slopes not right |
| [S2: Road from its plan](#s2-road-from-its-plan) | Passed · 3 min · $1.08 | Not tested | Not passed · 15 min<br>Road too wide |
| [S3: Storm drain from its plan](#s3-storm-drain-from-its-plan) | Passed at the 2nd run · 4 min · $1.11 | Not tested | Not passed · 15 min<br>Nothing was made |
| [S4: Storm drains of a town](#s4-storm-drains-of-a-town) | All pipes right · 12 min · $2.07<br>Some manholes differ from the plan | Not tested | Not tested |

- Claude Opus 5.6 made all four, and it is the model we recommend for this work. S1 and S2 passed at the first run. S3 did not: it had one pipe too many. We corrected the add-in, and the second run passed. In S4, a plan about ten times as large as we had tried before, every pipe is right, but some manholes are not as on the plan.
- Qwen4 35B-A3B passed none of the first three. We ran S3 once more with it, with changes to the add-in that were meant to help it: it did not pass either.
- Reference data measured with large drawings, without a language model: [Reference: drawing size and processing time](#reference-drawing-size-and-processing-time).
- Each task ran only once to three times, so this is not a success rate: the same message can end differently the next time. Always check the result before you use it.

## How we tested

- The drawings of S1 to S3 were made for this test; S4 is drawn from the published data of a city. Each task is one message in a new chat. We approved the cards and did nothing by hand.
- A program of ours, not the agent, measured the finished Civil 3D objects against the sizes of the drawing. S1: 200 heights over the site, 100 more on the terraces, the road and the banks, and the area. S2: the length, the curves, the profile, and the width and the edges of the road at five cross-sections. S3: every structure and pipe with its name, place, heights, diameter and material. S4: the same, and for every pipe that was left out the reason in the table. Lines that only look like a surface or a pipe do not count.
- S1 to S3 ran from December 25 to 27, 2026, and S4 on January 1, 2027, with development builds of the add-in. Where a fault of the add-in stopped a run and we corrected it, this chapter says so.
- The time runs from sending the message to the end of the answer. The cost is calculated from the tokens used and Anthropic's prices in December 2026: for Opus 5.6, $4 per million input tokens and $20 per million output tokens, with other prices for cached input. Prices change. Qwen4 ran on our own PC, so it has no price per token.

| Setting | Claude Opus 5.6 | Qwen4 35B-A3B |
|---|---|---|
| Where the model runs | Anthropic's API | a llama.cpp server on our own PC with two NVIDIA RTX 3090 (24 GB each), model file IQ4_XS |
| Reasoning effort | Default (medium) | high |
| Max tokens per answer | 32,000 | 32,000 |
| Time per question, plan step, plan | 5, 5 and 30 minutes | 20, 15 and 90 minutes |
| Can look at pictures | yes | no |

The pictures of the results show the window of Civil 3D with the pane of Kudos Agent on the right, after the answer. The panels on the left are cut off, and the line with our test license is left blank. Below the window, in the pictures of Claude Opus 5.6, are the drawing that was given and the result at an angle. The pictures of Qwen4 show the result only. The small table at the top left of S1, S3 and S4 belongs to Civil 3D's event viewer; we left its column with the user's name blank.

## S1: Ground from a survey

A survey plan in metres with contours, spot heights, terraces and a road. The message:

```text
The drawing is open.
Please make a 3D model of the existing ground from this topographic survey, inside the limit of survey.
It should show the ground as it is today, with the ridge, the valley, the terraced field and its banks, and
the municipal road with its banks at the right heights.
Keep the survey coordinates and heights in metres, so that we can put our housing layout on it later.
Trees, the shed, poles and the culvert are not needed.
```

*Claude Opus 5.6: passed, 6 min, $1.35.* All 300 heights are right, with a largest difference of 8 cm, and the area is exact.

![Ground from a survey: the window of Civil 3D with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-s1-hillside.png)

*Qwen4 35B-A3B: not passed, 34 min.* 66 of the 100 heights on the terraces, the road and the banks are right: the edges of the slopes were not built in. The other checks passed.

![Ground from a survey: the window of Civil 3D with the pane and the result of Qwen4 35B-A3B](images/test-s1-hillside-qwen4.png)

## S2: Road from its plan

A site plan in metres with German and English texts, tables for the alignment and the vertical design, and a typical cross-section. The message:

```text
The drawing is open.
Please build a 3D model of the new access road shown on this site plan, at its real position and real heights
in metres.
We need the finished road surface from the start of works to the end of works: both lanes and both shoulders,
following the alignment, the vertical design and the typical cross-section.
The ditch, the side slopes, the pavement layers and the existing ground are not needed.
```

*Claude Opus 5.6: passed, 3 min, $1.08.* The alignment, the profile and the corridor follow the plan along the whole road.

![Road from its plan: the window of Civil 3D with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-s2-access-road.png)

*Qwen4 35B-A3B: not passed, 15 min.* The road is 10.00 m wide instead of 7.50 m. Its line and its heights passed. In the window the whole plan is very small, at the top; it is larger below.

![Road from its plan: the window of Civil 3D with the pane and the result of Qwen4 35B-A3B](images/test-s2-access-road-qwen4.png)

## S3: Storm drain from its plan

A drainage plan in feet with a table of the structures. The message:

```text
The drawing is open.
Please build the new storm drain system on this plan as a 3D model: every manhole, catch basin, yard drain,
the roof drain cleanout and the outfall, and all the pipes between them. Put everything at its real
coordinates and elevations, with the pipes at their true size and slope. Keep the structure and pipe names
from the plan, and the pipe material. We do not need the building, the parking, the street or the existing
utilities in the model.
```

*Claude Opus 5.6: passed at the 2nd run, 4 min, $1.11.* All 14 structures and 13 pipes are there, with their names, places, heights, diameters and material. The parts catalog has no 8-inch structure for the cleanout, so the agent took a 15-inch one and said so in the answer. In the first run it had added a vertical pipe instead: one pipe too many. A third run two days later passed again (5 min, $1.63).

![Storm drain from its plan: the window of Civil 3D with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-s3-storm-drain.png)

*Qwen4 35B-A3B: not passed, 15 min.* Nothing was made: the scripts of all three attempts did not compile.

## S4: Storm drains of a town

A plan of the storm drains of a part of Christchurch, New Zealand, in metres: 9,993 elements with 4,262 pipes. Most of the pipes have no complete levels in the city's data, so they must be left out, each one with its reason. The message:

```text
The drawing is open.
This drawing is the council's plan of the storm drain. Please make a 3D pipe network of the storm drain from
it, for the pipes that have complete levels: a diameter, an invert level at both ends, and a manhole with a
lid level at each end. Leave out the pipes that the plan shows as abandoned, removed, proposed or out of
service, and any pipe that would rise downstream. Put the pipes and manholes at their real coordinates and
levels, use the diameter and material from the pipe labels, and keep the pipe and manhole numbers from the
plan. Where the plan gives no size for a manhole, make it round, 1050 mm across. Where it gives no invert
for a manhole, use the lowest invert of the pipes you build into it. When you are done, tell me how many
pipes you built, how many you left out for each reason, and how many manholes got an assumed size or invert.
Please also give me the full list of the left-out pipes, with the reason for each, as a table I can save.
```

*Claude Opus 5.6: all pipes right, 12 min, $2.07.* It built 652 pipes as one network and left out 3,610. We checked the number, both invert levels, the diameter and the material of 644 of them: all are right. The other 8 end a little beside their manhole on the plan, so building them or leaving them out are both right. No pipe was built that should not be there, and the table gives the right reason for every pipe that was left out. All 799 manholes of the 644 pipes are in their places with their numbers. Not all of them are as on the plan: 30 lids are higher, 93 bottoms are lower and 78 have another size, mostly because Civil 3D needs room above a pipe, allows no pipe below the bottom of a manhole and has only the sizes of its parts catalog. The answer named these differences itself and asked us to check one lid.

![Storm drains of a town: the window of Civil 3D with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-s4-city-storm-drain.png)

*The plan is drawn from Sw Pipe (OpenData) and Sw Access (OpenData), Christchurch City Council, New Zealand, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It is the medium drawing of the next section.*

## Reference: drawing size and processing time

This section is reference material. It gives processing times and memory use, measured with drawings of three sizes. The figures apply to the conditions below and are not guaranteed values.

### Conditions

| Item | Condition |
|---|---|
| Method | The add-in's tools were run directly, without a language model. Every two seconds it was recorded whether Civil 3D answered. |
| Operations | The drawings are plans of real storm drains. The pipes were counted, each one was drawn as a cylinder (a plain solid), a table of all pipes was saved, and the cylinders were undone. |
| Date | December 31, 2026. Repeated on January 1, 2027, after a change to the 3D picture that the agent takes of a drawing; counting and building gave the same results. The times for the picture and the pipe networks are from the second day. The time without an answer (without the pipe networks) and the memory (with them) are the higher value of the two days. |
| Software | Development build of the add-in |
| Environment | Virtual machine with 10 processor cores and 24 GB of memory |
| Scope | The add-in and Civil 3D together. The times also depend on the speed of the PC and on the content of the drawing. |

### Results

|  | Small | Medium | Large | Plan with missing values |
|---|---|---|---|---|
| Drawing | 999 elements, 412 pipes | 9,993 elements, 4,262 pipes | a whole city, 200,517 elements, 88,348 pipes | 3,651 elements, 1,178 pipes |
| Counting the elements | 0.6 s, all found | 0.3 s, all found | 1.6 s, all found | 0.3 s, all found |
| Drawing each pipe as a cylinder | 0.8 s | 3.9 s | 24.8 s | 1.4 s |
| Undoing the cylinders | 0.1 s | 0.3 s | 3.9 s | 0.2 s |
| Saving a table of all pipes | 412 rows | 4,262 rows | 88,348 rows | 1,178 rows |
| Taking a picture of the drawing in 3D | under 0.1 s | 0.2 s | 5.2 s | 0.1 s |
| Longest time without an answer from Civil 3D | 9.2 s | 9.2 s | 20.5 s | 9.8 s |
| Most memory used | 4.6 GB | 4.7 GB | 5.4 GB | 5.9 GB |
| Changes left by a script that ran out of time | none | none | none | none |

### Notes

- Civil 3D did not crash. The drawing files were unchanged.
- Pipe networks: the agent builds a large network in parts of at most 150 pipes, area by area. On January 2, 2027, 150 pipes with their manholes were added to a Civil 3D network of 600 pipes. This took 11 s. The undo took 23 s, and Civil 3D did not answer for 20 s of it. The more pipes one step has, the longer its undo takes. A step with 6,430 pipes was stopped at the add-in's limit of 2 minutes and taken back; Civil 3D did not answer for almost 2 minutes meanwhile.
- Drawings with very much text: the agent's 3D picture leaves the texts out, because Civil 3D does not answer for a long time while it draws them. The texts stay in the drawing and on the screen.
- Check of the counts: the elements in the drawing files were also counted with another program. The numbers are the same. In the large drawing, three pipes are shorter than 1 cm and have no cylinder.
- Saved tables have up to 100,000 rows. A longer table is cut there, and its last row says so.

### Sources

*Small, medium and large plan: Sw Pipe (OpenData), Sw Access (OpenData), Christchurch City Council, New Zealand, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Plan with missing values: © South Waikato Council 2026. Stormwater Network. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Parts of the data were selected and drawn as plans.*

> **Built with the SDK** — the SDK recorded every run with a language model in this chapter: the messages, the scripts and what they returned. It does the same with your conversations, in the session folder under `%LocalAppData%\Kudos\Civil3DAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
