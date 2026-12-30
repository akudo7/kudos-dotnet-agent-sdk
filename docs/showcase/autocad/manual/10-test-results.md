# 10. Test Results

[Manual](README.md) · Previous: [Troubleshooting](09-troubleshooting.md)

We gave Kudos Agent for AutoCAD three floor plans and asked for a 3D model of each. This chapter shows what came out, with which model, and what it took in time and money. The messages we sent are printed in full, so you can copy one and change it for your own work.

## Results at a glance

| Task | Claude Opus 5.6 | [Opus 5.6 plans, Haiku 5.5 builds](05-asking.md#two-models-for-one-request) | Qwen4 35B-A3B |
|---|---|---|---|
| [P1: Clinic, one storey](#p1-clinic-one-storey) | Passed · 5 min · $0.92 | Not tested | Not passed · 17 min<br>Lines of the drawing erased |
| [P2: House, two storeys](#p2-house-two-storeys) | Passed · 5 min · $0.96 | Not tested | Not passed · 21 min<br>Roof beside the house |
| [P3: Kindergarten, two storeys](#p3-kindergarten-two-storeys) | Passed · 5 min · $1.07 | Not tested | Not passed · 36 min<br>Nothing is left |

- Claude Opus 5.6 built all three, and it is the model we recommend for this work. All three passed at the first run and again at the second. The table and the pictures show the second runs; the first took 3 to 5 minutes and cost $0.64, $0.80 and $1.07.
- Qwen4 35B-A3B passed none of them, though it came close with P1.
- Each task ran only once to three times, so this is not a success rate: the same message can end differently the next time. Always check the result before you use it.

## How we tested

- The drawings were made for this test. Each task is one message in a new chat. We approved the cards and did nothing by hand.
- A program of ours, not the agent, measured the finished model against the sizes of the drawing: a wall wherever the drawing has one, openings where the doors and windows are, floors, roof, columns and heights, and no wall where the drawing has none. To pass, 85 % of the wall places, 80 % of the doors, windows and columns and 90 % of the floor and roof places had to be right, and heights within 5 cm. In the runs that passed, every place was right. The lines of the drawing had to be unchanged.
- The tests ran from December 25 to 27, 2026, with development builds of the add-in. Where a fault of the add-in stopped a run and we corrected it, this chapter says so.
- The time runs from sending the message to the end of the answer. The cost is calculated from the tokens used and Anthropic's prices in December 2026: for Opus 5.6, $4 per million input tokens and $20 per million output tokens, with other prices for cached input. Prices change. Qwen4 ran on our own PC, so it has no price per token.

| Setting | Claude Opus 5.6 | Qwen4 35B-A3B |
|---|---|---|
| Where the model runs | Anthropic's API | a llama.cpp server on our own PC with two NVIDIA RTX 3090 (24 GB each), model file IQ4_XS |
| Reasoning effort | Default (medium) | high |
| Max tokens per answer | 32,000 | 32,000 |
| Time per question, plan step, plan | 5, 5 and 30 minutes | 20, 15 and 90 minutes |
| Can look at pictures | yes | no |

The pictures of the results show the window of AutoCAD with the pane of Kudos Agent on the right, after the answer. A strip on the left is cut off, and the line with our test license is left blank. Below the window, in the pictures of Claude Opus 5.6, are the drawing that was given, the building, and the same building without its roof. The pictures of Qwen4 show the result twice, without the drawing.

## P1: Clinic, one storey

One floor plan in millimetres, with Japanese texts. The message:

```text
The drawing is open.
Please make a 3D model of our single-storey clinic from this floor plan, with all walls, columns, doors,
windows, open passages, the floor slab and the roof; furniture and equipment are not needed. Walls and columns
are 3300 mm high from the floor to the underside of the roof, the floor slab is 200 mm thick, and the roof is
a flat 200 mm slab without overhang (leave out the parapet and the entrance canopy). All doors are 2100 mm
high, except the two automatic entrance doors, which are 2400 mm; the passages without a door, including the
open one at the reception counter, are 2100 mm high. Windows have their sill at 900 mm and their head at 2100
mm, but the small 600 mm wide windows have their sill at 1400 mm (same head), and the viewing window between
the X-ray room and its control room goes from 1000 mm to 2000 mm.
```

*Claude Opus 5.6: passed, 5 min, $0.92.* All 31 doors, 23 windows and 14 columns are in their places, and so are the walls, the floor and the roof.

![Clinic, one storey: the window of AutoCAD with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-p1-clinic.png)

*Qwen4 35B-A3B: not passed, 17 min.* The building passed every check, but six lines of the drawing were erased on the way.

![Clinic, one storey: the window of AutoCAD with the pane and the result of Qwen4 35B-A3B](images/test-p1-clinic-qwen4.png)

## P2: House, two storeys

Two floor plans on one sheet, in feet and inches. The message:

```text
The drawing is open.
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

*Claude Opus 5.6: passed, 5 min, $0.96.* All 27 doors and openings, 28 windows and both porch posts are in their places, and so are the walls, the floors with the stair opening and the hip roof.

![House, two storeys: the window of AutoCAD with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-p2-house.png)

*Qwen4 35B-A3B: not passed, 21 min.* The roof stands 20 m beside the house, one opening is blocked, and the run stopped before the answer.

![House, two storeys: the window of AutoCAD with the pane and the result of Qwen4 35B-A3B](images/test-p2-house-qwen4.png)

## P3: Kindergarten, two storeys

Two floor plans in centimetres, with German texts. The message:

```text
The drawing is open.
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

*Claude Opus 5.6: passed, 5 min, $1.07.* All 52 doors and openings, 58 windows and 4 columns are in their places, and so are the walls, the floors with the openings for the stairs and the lift, and the roof. A third run two days later passed again (6 min, $1.10).

![Kindergarten, two storeys: the window of AutoCAD with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-p3-kindergarten.png)

*Qwen4 35B-A3B: not passed, 36 min.* Nothing is left. The upper floor was put 3.25 cm up instead of 3.25 m, everything was undone, and then the time ran out.

> **Built with the SDK** — the SDK recorded every run of this chapter: the messages, the scripts and what they returned. It does the same with your conversations, in the session folder under `%LocalAppData%\Kudos\AutoCADAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
