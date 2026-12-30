# 10. Test Results

[Manual](README.md) · Previous: [Troubleshooting](09-troubleshooting.md)

We gave Kudos Agent for Revit three floor plans (DWG) and asked for a 3D model of each. This chapter shows what came out, with which model, and what it took in time and money. The messages we sent are printed in full, so you can copy one and change it for your own work.

## Results at a glance

| Task | Claude Opus 5.6 | [Opus 5.6 plans, Haiku 5.5 builds](05-asking.md#two-models-for-one-request) | Qwen4 35B-A3B |
|---|---|---|---|
| [P1: Clinic, one storey](#p1-clinic-one-storey) | Passed · 5 min · $1.01 | Not tested | Not passed · 7 min<br>Nothing was made |
| [P2: House, two storeys](#p2-house-two-storeys) | Passed at the 2nd run · 6 min · $1.11 | Passed · 7 min · $1.47 | Not passed · 17 min<br>No building |
| [P3: Kindergarten, two storeys](#p3-kindergarten-two-storeys) | Passed · 9 min · $1.67 | Not tested | Not passed · 11 min<br>Ground floor only |

- Claude Opus 5.6 built all three, and it is the model we recommend for this work. P1 and P3 passed at the first run. P2 did not: the first run made nothing. We corrected the add-in, and the second run passed.
- Two models together were tried on P2 only. The house passed as well, but cost more than with Opus 5.6 alone. Haiku 5.5 built one wall on the wrong storey and Opus 5.6 helped; then it helped once more without need, because of a fault in the add-in that we have corrected since. We have not measured the cost again.
- Qwen4 35B-A3B passed none of them. We ran P2 and P3 once more with it, with changes to the add-in that were meant to help it: neither passed.
- Each task ran only once to three times, so this is not a success rate: the same message can end differently the next time. Always check the result before you use it.

## How we tested

- The drawings were made for this test. Each task is one message in a new chat. We approved the cards (in the run with two models, bypass mode was on) and did nothing by hand.
- A program of ours, not the agent, measured the finished model against the sizes of the drawing: a wall wherever the drawing has one, openings where the doors and windows are, floors, roof, columns and heights, and no wall where the drawing has none. To pass, 85 % of the wall places, 80 % of the doors, windows and columns and 90 % of the floor and roof places had to be right, and heights within 5 cm. In the runs that passed, every place was right.
- The tests ran from December 25 to 28, 2026, with development builds of the add-in. Where a fault of the add-in stopped a run and we corrected it, this chapter says so.
- The time runs from sending the message to the end of the answer. The cost is calculated from the tokens used and Anthropic's prices in December 2026: for Opus 5.6, $4 per million input tokens and $20 per million output tokens, for Haiku 5.5 $0.10 and $0.50, with other prices for cached input. Prices change. Qwen4 ran on our own PC, so it has no price per token.

| Setting | Claude Opus 5.6 | Opus 5.6 plans, Haiku 5.5 builds | Qwen4 35B-A3B |
|---|---|---|---|
| Where the model runs | Anthropic's API | Anthropic's API | a llama.cpp server on our own PC with two NVIDIA RTX 3090 (24 GB each), model file IQ4_XS |
| Reasoning effort | Default (medium) | Default | high |
| Max tokens per answer | 32,000 | 32,000 | 32,000 |
| Time per question, plan step, plan | 5, 5 and 30 minutes | 15 minutes for a step, 90 for the plan | 20, 15 and 90 minutes |
| Can look at pictures | yes | yes | no |

The pictures of the results show the window of Revit with the pane of Kudos Agent on the right, after the answer. The panels on the left are cut off, and the line with our test license is left blank. Below the window, in the pictures of Claude Opus 5.6, are the drawing that was given, the building, and the same building without its roof. The pictures of Qwen4 show the result twice, without the drawing.

## P1: Clinic, one storey

One floor plan in millimetres, with Japanese texts. The message:

```text
The drawing is C:\Plans\p1-clinic\plan.dwg.
Please make a 3D model of our single-storey clinic from this floor plan, with all walls, columns, doors,
windows, open passages, the floor slab and the roof; furniture and equipment are not needed. Walls and columns
are 3300 mm high from the floor to the underside of the roof, the floor slab is 200 mm thick, and the roof is
a flat 200 mm slab without overhang (leave out the parapet and the entrance canopy). All doors are 2100 mm
high, except the two automatic entrance doors, which are 2400 mm; the passages without a door, including the
open one at the reception counter, are 2100 mm high. Windows have their sill at 900 mm and their head at 2100
mm, but the small 600 mm wide windows have their sill at 1400 mm (same head), and the viewing window between
the X-ray room and its control room goes from 1000 mm to 2000 mm.
```

*Claude Opus 5.6: passed, 5 min, $1.01.* All 31 doors, 23 windows and 14 columns are in their places, and so are the walls, the floor and the roof. The sliding and automatic doors came out as hinged doors of the right size: only the families loaded in the project were used, and the answer said so.

![Clinic, one storey: the window of Revit with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-p1-clinic.png)

*Qwen4 35B-A3B: not passed, 7 min.* Nothing was made: all three attempts stopped before there was a plan.

## P2: House, two storeys

Two floor plans on one sheet, in feet and inches. The message:

```text
The drawing is C:\Plans\p2-house\plan.dwg.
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

*Claude Opus 5.6: passed at the 2nd run, 6 min, $1.11.* All 27 doors and openings, 28 windows and both porch posts are in their places, and so are the walls, the floors with the stair opening and the hip roof. A third run two days later passed again (6 min, $1.17).

![House, two storeys: the window of Revit with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-p2-house.png)

*Opus 5.6 plans, Haiku 5.5 builds: passed, 7 min, $1.47.* The same places are right as with Opus 5.6 alone. Opus 5.6 helped twice, once without need. The picture shows the pane only, not the whole window. Its line with ⚠ is wrong: it comes from the same fault in the add-in as the help without need.

![House, two storeys: the pane, and the result of Claude Opus 5.6 and Haiku 5.5 together](images/test-p2-house-opus-haiku.png)

*Qwen4 35B-A3B: not passed, 17 min.* Only the levels were made. The step that makes the floors failed four times.

## P3: Kindergarten, two storeys

Two floor plans in centimetres, with German texts. The message:

```text
The drawing is C:\Plans\p3-kindergarten\plan.dwg.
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

*Claude Opus 5.6: passed, 9 min, $1.67.* All 52 doors and openings, 58 windows and 4 columns are in their places, and so are the walls, the floors with the openings for the stairs and the lift, and the roof.

![Kindergarten, two storeys: the window of Revit with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-p3-kindergarten.png)

*Qwen4 35B-A3B: not passed, 11 min.* The walls and doors of the ground floor and 16 of its 24 windows were made; correcting the windows failed four times.

![Kindergarten, two storeys: the window of Revit with the pane and the result of Qwen4 35B-A3B](images/test-p3-kindergarten-qwen4.png)

> **Built with the SDK** — the SDK recorded every run of this chapter: the messages, the scripts and what they returned. It does the same with your conversations, in the session folder under `%LocalAppData%\Kudos\RevitAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
