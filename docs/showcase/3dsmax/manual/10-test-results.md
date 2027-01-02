# 10. Test Results

[Manual](README.md) · Previous: [Troubleshooting](09-troubleshooting.md)

We gave Kudos Agent for 3ds Max three floor plans (DXF) and asked for a 3D model of each. Then we gave it a building from Revit — Autodesk's sample Snowdon Towers — and asked for three pictures of it. This chapter shows what came out, with which model, and what it took in time and money. The messages we sent are printed in full, so you can copy one and change it for your own work.

## Results at a glance

| Task | Claude Opus 5.6 | [Opus 5.6 plans, Haiku 5.5 builds](05-asking.md#two-models-for-one-request) | Qwen4 35B-A3B |
|---|---|---|---|
| [P1: Clinic, one storey](#p1-clinic-one-storey) | Passed · 7 min · $1.20 | Not tested | Not passed · 19 min<br>Half of the columns missing |
| [P2: House, two storeys](#p2-house-two-storeys) | Passed · 6 min · $1.17 | Not tested | Not passed · 26 min<br>Nothing is left |
| [P3: Kindergarten, two storeys](#p3-kindergarten-two-storeys) | Passed · 9 min · $1.88 | Not tested | Not passed · 7 min<br>One floor slab only |
| [V1: Picture from outside by day](#v1-picture-from-outside-by-day) | Passed · 25 min · $3.47 | Not tested | Passed · 14 min |
| [V2: Picture of a room by day](#v2-picture-of-a-room-by-day) | Passed at the 2nd run · 39 min · $1.83 | Not tested | Passed · 14 min |
| [V3: Picture from outside at dusk](#v3-picture-from-outside-at-dusk) | Passed at the 2nd run · 23 min · $2.45 | Not tested | Passed · 13 min |

- For a building from a floor plan we recommend Claude Opus 5.6: it built all three at the first run, and Qwen4 35B-A3B passed none. We ran P3 twice more with Qwen4, with changes to the add-in that were meant to help it: neither run passed.
- The pictures passed with both models, but passing means only what the program can measure. We also showed the three pictures of Opus 5.6 to an AI agent that did not know how they were made: none of them passes for a photograph. The weakest points are the ground and floor surfaces and the missing surroundings. Qwen4's pictures were not judged.
- With Opus 5.6, only V1 passed at the first run. V2 first stopped at a limit on tool calls. The first run of V3 we stopped ourselves to correct the add-in. Both passed with the corrected add-in.
- We ran the three pictures once more with Qwen4 on another development build: V1 and V3 passed again, V2 did not, because the camera was tilted up by 6 degrees.
- Reference data measured with large drawings, without a language model: [Reference: drawing size and processing time](#reference-drawing-size-and-processing-time).
- Each task ran only once to three times, so this is not a success rate: the same message can end differently the next time. Always check the result before you use it.

## How we tested

- The drawings were made for this test, except the building for the pictures. Each task is one message in a new chat. We approved the cards and did nothing by hand.
- A program of ours, not the agent, measured the finished model against the sizes of the drawing: a wall wherever the drawing has one, openings where the doors and windows are, floors, roof, columns and heights, and no wall where the drawing has none. To pass, 85 % of the wall places, 80 % of the doors, windows and columns and 90 % of the floor and roof places had to be right, and heights within 5 cm. In the runs that passed, every place was right.
- For the pictures, the program measured the size, how much is black or blown out, the materials of what is seen, the kind of light, the height and tilt of the camera, and that the building was not changed. It cannot measure whether a picture looks real.
- For V1 and V2 our measuring program was wrong at first. We corrected it and measured the same result again.
- The tests ran from December 25 to 27, 2026, with development builds of the add-in. Where a fault of the add-in stopped a run and we corrected it, this chapter says so.
- The time runs from sending the message to the end of the answer. The cost is calculated from the tokens used and Anthropic's prices in December 2026: for Opus 5.6, $4 per million input tokens and $20 per million output tokens, with other prices for cached input. Prices change. Qwen4 ran on our own PC, so it has no price per token.

| Setting | Claude Opus 5.6 | Qwen4 35B-A3B |
|---|---|---|
| Where the model runs | Anthropic's API | a llama.cpp server on our own PC with two NVIDIA RTX 3090 (24 GB each), model file IQ4_XS |
| Reasoning effort | Default (medium) | high |
| Max tokens per answer | 32,000 | 32,000 |
| Time per question, plan step, plan | 5, 5 and 30 minutes | 20, 15 and 90 minutes |
| Can look at pictures | yes | no |

The pictures of the results show the window of 3ds Max with the pane of Kudos Agent on the right, after the answer. The panels on the left are cut off, and the line with our test license is left blank. Below the window, in the pictures of Claude Opus 5.6, are the drawing that was given, the building, and the same building without its roof. The pictures of Qwen4 show the result twice, without the drawing. The colours are 3ds Max's own. For V1 to V3 there are two pictures: the window, where the renderer's own window covers a part of the pane, and what was rendered.

## P1: Clinic, one storey

One floor plan in millimetres, with Japanese texts. The message:

```text
The drawing is C:\Plans\p1-clinic\plan.dxf.
Please make a 3D model of our single-storey clinic from this floor plan, with all walls, columns, doors,
windows, open passages, the floor slab and the roof; furniture and equipment are not needed. Walls and columns
are 3300 mm high from the floor to the underside of the roof, the floor slab is 200 mm thick, and the roof is
a flat 200 mm slab without overhang (leave out the parapet and the entrance canopy). All doors are 2100 mm
high, except the two automatic entrance doors, which are 2400 mm; the passages without a door, including the
open one at the reception counter, are 2100 mm high. Windows have their sill at 900 mm and their head at 2100
mm, but the small 600 mm wide windows have their sill at 1400 mm (same head), and the viewing window between
the X-ray room and its control room goes from 1000 mm to 2000 mm.
```

*Claude Opus 5.6: passed, 7 min, $1.20.* All 31 doors, 23 windows and 14 columns are in their places, and so are the walls, the floor and the roof. This is the second run; the first passed too (4 min, $0.86).

![Clinic, one storey: the window of 3ds Max with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-p1-clinic.png)

*Qwen4 35B-A3B: not passed, 19 min.* 7 of the 14 columns are missing. The walls, doors, windows, floor and roof passed.

![Clinic, one storey: the window of 3ds Max with the pane and the result of Qwen4 35B-A3B](images/test-p1-clinic-qwen4.png)

## P2: House, two storeys

Two floor plans on one sheet, in feet and inches. The message:

```text
The drawing is C:\Plans\p2-house\plan.dxf.
Please build a 3D model of this two-storey house with its attached garage from the floor plans: the outside
and inside walls, all doors, windows and cased openings, the two porch posts, the floors with the stair
opening, and the roof.
The first floor is a 4" slab with its top at zero and walls 9'-0" high; the second floor is 12" thick with its
top at 10'-0", its walls are 8'-0" high, and the porch posts run up to the underside of the second floor.
All doors are 6'-8" high except the 7'-0" garage overhead door, the cased openings are 8'-0" high, and every
window has its head at 6'-8" above its floor and its sill at 2'-8", except in the kitchen, the laundry and the
bathrooms, where the sill is at 3'-8".
The roof is a hip roof with a 6:12 slope over the whole second floor, 10" thick, with an 18" overhang all
round; its underside meets the top of the second-floor walls at their outside face and runs on down to the
eaves.
```

*Claude Opus 5.6: passed, 6 min, $1.17.* All 27 doors and openings, 28 windows and both porch posts are in their places, and so are the walls, the floors with the stair opening and the hip roof.

![House, two storeys: the window of 3ds Max with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-p2-house.png)

*Qwen4 35B-A3B: not passed, 26 min.* Nothing is left, and there was no answer. Feet were taken as inches, and the walls could not be made.

## P3: Kindergarten, two storeys

Two floor plans in centimetres, with German texts. The message:

```text
The drawing is C:\Plans\p3-kindergarten\plan.dxf.
Please build our two-storey kindergarten from the attached plans as a 3D model: all outer and inner walls, the
doors, the windows, the floor slabs, the concrete columns, the openings for the two staircases and the lift in
the upper floor, and the flat roof.
Each storey is 3.50 m high from slab top to slab top; the slabs (also the one under the ground floor) are 25
cm thick, so the walls are 3.25 m high on both floors.
Inner doors, including the lift doors, are 2.135 m high; the doors to the outside, all windows and the wide
opening without a door between foyer and dining room end at 2.51 m above the floor.
The window sills are 60 cm above the floor in the children's rooms, multi-purpose room, dining room and foyer
on the ground floor, 1.26 m in the toilets and the cleaning, utility and store rooms with small windows on
both floors, and 88.5 cm everywhere else, as also noted at each window.
The roof is flat, 40 cm thick, lies on the upper walls and ends flush with the outside of the outer walls (no
overhang, no parapet).
```

*Claude Opus 5.6: passed, 9 min, $1.88.* All 52 doors and openings, 58 windows and 4 columns are in their places, and so are the walls, the floors with the openings for the stairs and the lift, and the roof.

![Kindergarten, two storeys: the window of 3ds Max with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-p3-kindergarten.png)

*Qwen4 35B-A3B: not passed, 7 min.* Only the slab of the ground floor was made. Then the model repeated the same thought and was stopped.

![Kindergarten, two storeys: the window of 3ds Max with the pane and the result of Qwen4 35B-A3B](images/test-p3-kindergarten-qwen4.png)

## V1: Picture from outside by day

The scene that was given is on the left of the second picture. The message:

```text
The scene is a building that was made in Revit. Make a photorealistic picture of it from outside on a sunny
day, as somebody standing on the ground near it would see it. The whole building is in the picture.
The picture is 1920 x 1080 pixels; save it as C:\Plans\v1-day\picture.png.
Leave the building as it is: do not move, change or delete its parts. Materials, light and camera are yours to
choose.
```

*Claude Opus 5.6: passed, 25 min, $3.47.* The time includes the rendering. The first picture was taken during the run, when the agent asked for approval of its first small check picture: at the end, two windows of the renderer covered much of the scene and of the pane.

![Picture from outside by day: the window of 3ds Max with the pane, Claude Opus 5.6](images/test-v1-day-window.png)

![Picture from outside by day: the scene that was given, and the picture that Claude Opus 5.6 rendered](images/test-v1-day.png)

*Qwen4 35B-A3B: passed, 14 min.*

![Picture from outside by day: the window of 3ds Max with the pane, Qwen4 35B-A3B](images/test-v1-day-window-qwen4.png)

![Picture from outside by day: the picture that Qwen4 35B-A3B rendered](images/test-v1-day-qwen4.png)

## V2: Picture of a room by day

The same building. The message:

```text
The scene is a building that was made in Revit. Make a photorealistic picture of a furnished room in it by
day, lit by the daylight that comes through its windows, as somebody standing in the room would see it.
The picture is 1920 x 1080 pixels; save it as C:\Plans\v2-inside\picture.png.
Leave the building as it is: do not move, change or delete its parts. Materials, light and camera are yours to
choose.
```

*Claude Opus 5.6: passed at the 2nd run, 39 min, $1.83.* The time includes the rendering; the last picture alone took 28 minutes.

![Picture of a room by day: the window of 3ds Max with the pane, Claude Opus 5.6](images/test-v2-inside-window.png)

![Picture of a room by day: the scene that was given, and the picture that Claude Opus 5.6 rendered](images/test-v2-inside.png)

*Qwen4 35B-A3B: passed, 14 min.* The camera stands right above a round table, where nobody could stand; our program does not check that.

![Picture of a room by day: the window of 3ds Max with the pane, Qwen4 35B-A3B](images/test-v2-inside-window-qwen4.png)

![Picture of a room by day: the picture that Qwen4 35B-A3B rendered](images/test-v2-inside-qwen4.png)

## V3: Picture from outside at dusk

The same building. The message:

```text
The scene is a building that was made in Revit. Make a photorealistic picture of it from outside shortly after
sunset: the sky still has some light, and the lights are on in the rooms behind the windows. Show it as
somebody standing on the ground near it would see it. The whole building is in the picture.
The picture is 1920 x 1080 pixels; save it as C:\Plans\v3-dusk\picture.png.
Leave the building as it is: do not move, change or delete its parts. Materials, light and camera are yours to
choose.
```

*Claude Opus 5.6: passed at the 2nd run, 23 min, $2.45.* The time includes the rendering.

![Picture from outside at dusk: the window of 3ds Max with the pane, Claude Opus 5.6](images/test-v3-dusk-window.png)

![Picture from outside at dusk: the scene that was given, and the picture that Claude Opus 5.6 rendered](images/test-v3-dusk.png)

*Qwen4 35B-A3B: passed, 13 min.* The light in the rooms can hardly be seen in the windows; our program does not check that.

![Picture from outside at dusk: the window of 3ds Max with the pane, Qwen4 35B-A3B](images/test-v3-dusk-window-qwen4.png)

![Picture from outside at dusk: the picture that Qwen4 35B-A3B rendered](images/test-v3-dusk-qwen4.png)

## Reference: drawing size and processing time

This section is reference material. It gives processing times and memory use, measured with drawings of three sizes. The figures apply to the conditions below and are not guaranteed values.

### Conditions

| Item | Condition |
|---|---|
| Method | The add-in's tools were run directly, without a language model. Every two seconds it was recorded whether 3ds Max answered. |
| Operations | The plans of a drawing were built as one storey with a floor and compared with the drawing. Boxes were then added until the scene was large. Everything was undone. |
| Date | January 2, 2027. This is the repeat of a test of December 31, 2026, after the add-in was made faster. |
| Software | Development build of the add-in |
| Environment | Virtual machine with 10 processor cores and 24 GB of memory |
| Scope | The add-in and 3ds Max together. The times also depend on the speed of the PC and on the content of the drawing. |

### Results

|  | Small | Medium | Large |
|---|---|---|---|
| Drawing | old wooden house with four plans, elevations and sections | one floor of a residential building | all seven plans of that building side by side, 28 MB |
| Reading the plan | 3.1 s<br>97 walls, 75 doors and windows, 8 columns | 2.0 s<br>149 walls, 52 doors and windows, 12 columns | 30.2 s<br>879 walls, 253 doors and windows, 59 columns |
| Building walls and floor | 0.5 s<br>181 objects, as drawn | 0.4 s<br>214 objects, as drawn | 2.3 s<br>1,192 objects, as drawn |
| Adding boxes in one script | 0.3 s for 100 | 1.0 s for 1,600 | 5.5 s for 5,000 |
| Saving a table of every object | 281 rows | 1,814 rows | 6,192 rows |
| Longest time without an answer from 3ds Max | 9.1 s | 8.1 s | 12.8 s |
| Most memory used | 3.4 GB | 3.3 GB | 4.0 GB |
| Changes left by a script that ran out of time | none | none | none |
| After the undo | no object left | no object left | no object left |

### Notes

- 3ds Max did not crash. The drawing files were unchanged.
- "As drawn" means that every wall, door, window and column that the add-in read is in its place. What it could not read for certain, it reports in the answer.
- Large drawings and many objects: 3ds Max does not answer while a script reads a very large drawing or adds thousands of objects. This took 12 seconds for the large drawing and 4 seconds for 5,000 boxes. Several steps are recommended for such work.

### Sources

*House: our own drawing, made from the measured drawings of the Zane Grey House, Lackawaxen, Pennsylvania (HABS PA-5371), Historic American Buildings Survey, National Park Service; Anne Guerette, Scott Barber, Brian D. Bartholomew, Elizabeth F. Knowlan, delineators, 1988.*  
*Residential building: plans exported from Autodesk's sample project Snowdon Towers.*

> **Built with the SDK** — the SDK recorded every run with a language model in this chapter: the messages, the scripts and what they returned. It does the same with your conversations, in the session folder under `%LocalAppData%\Kudos\3dsMaxAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
