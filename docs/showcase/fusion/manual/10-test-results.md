# 10. Test Results

[Manual](README.md) · Previous: [Troubleshooting](09-troubleshooting.md)

We gave Kudos Agent for Fusion the drawings (DXF) of two parts and of one assembly and asked for 3D models with sizes that can be changed later. This chapter shows what came out, with which model, and what it took in time and money. The messages we sent are printed in full, so you can copy one and change it for your own work.

## Results at a glance

| Task | Claude Opus 5.6 | [Opus 5.6 plans, Haiku 5.5 builds](05-asking.md#two-models-for-one-request) | Qwen4 35B-A3B |
|---|---|---|---|
| [K1: Gear reducer housing](#k1-gear-reducer-housing) | Passed · 14 min · $3.16 | Not tested | Not passed · 21 min<br>Nothing was made |
| [K2: Hydraulic manifold](#k2-hydraulic-manifold) | Passed · 7 min · $2.16 | Not tested | Not passed · 21 min<br>Nothing was made |
| [K3: Assembly of 23 parts](#k3-assembly-of-23-parts) | Passed · 11 min · $3.39 | Not tested | Not passed · 41 min<br>One part, unfinished |

- Claude Opus 5.6 built all three at the first run, and it is the model we recommend for this work.
- Qwen4 35B-A3B passed none of them. We ran K1 once and K2 twice more with it, with changes to the add-in that were meant to help it: none of these runs passed.
- Reference data measured with large drawings and designs, without a language model: [Reference: drawing and design size and processing time](#reference-drawing-and-design-size-and-processing-time).
- Each task ran only once to three times, so this is not a success rate: the same message can end differently the next time. Always check the result before you use it.

## How we tested

- The drawings were made for this test. Each task is one message in a new chat. We approved the cards and did nothing by hand.
- A program of ours, not the agent, measured the finished part against the sizes of the drawing: the outline (within 0.1 mm), the volume (within 1 %), the number, diameter, place and depth of every hole, and the shape at thousands of points. Then it changed each size named in the message, one at a time, and measured again. For the assembly it also checked that every part is there, in its place, and that no two parts overlap where the drawing does not show it.
- The tests ran from December 25 to 27, 2026, with development builds of the add-in. Where a fault of the add-in stopped a run and we corrected it, this chapter says so.
- The time runs from sending the message to the end of the answer. The cost is calculated from the tokens used and Anthropic's prices in December 2026: for Opus 5.6, $4 per million input tokens and $20 per million output tokens, with other prices for cached input. Prices change. Qwen4 ran on our own PC, so it has no price per token.

| Setting | Claude Opus 5.6 | Qwen4 35B-A3B |
|---|---|---|
| Where the model runs | Anthropic's API | a llama.cpp server on our own PC with two NVIDIA RTX 3090 (24 GB each), model file IQ4_XS |
| Reasoning effort | Default (medium) | high |
| Max tokens per answer | 16,000 (K3: 32,000) | 32,000 |
| Time per question, plan step, plan | 5, 5 and 30 minutes | 20, 15 and 90 minutes |
| Can look at pictures | yes | no |

The pictures of the results show the window of Fusion with the pane of Kudos Agent on the right, after the answer. The line with our test license is left blank. Below the window, in the pictures of Claude Opus 5.6, are the drawing that was given and the result from above and from below. The picture of Qwen4 shows the result only.

## K1: Gear reducer housing

Two sheets in millimetres, with Japanese and English texts: a hollow casting with bearing bores, ribs and flanges. The message:

```text
The drawing is C:\Plans\k1-housing\plan.dxf.
Please make a 3D solid model of the gear reducer housing on this drawing (one casting, machined as shown), in
millimetres.
These six sizes must be parameters I can change later, with exactly these names: HousingHeight (feet to cover
face, 250; the shaft heights stay), CenterDistance (between shafts II and III, 125; shaft III moves along the
housing with its bosses, holes and ribs, at its own height), WallThickness (the side walls all round, 10; the
outside stays, the wall grows inwards), FlangeThickness (cover flange, 18; the cover face stays),
FootThickness (the feet, 22; measured up from the ground), and InputBossLength (from the end wall out to the
face of the input boss, 45; its flange and the bore steps move with the face).
All other dimensions stay as drawn. Tapped holes should be plain holes with the drill diameter.
```

*Claude Opus 5.6: passed, 14 min, $3.16.* The outline, the volume and all 62 holes are right, and the part followed when each of the six named sizes was changed.

![Gear reducer housing: the window of Fusion with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-k1-housing.png)

*Qwen4 35B-A3B: not passed, 21 min.* Nothing was made: the 20 minutes for a question ran out before there was a plan.

## K2: Hydraulic manifold

Two sheets in inches: a block with holes from all six sides that meet inside. The message:

```text
The drawing is C:\Plans\k2-manifold\plan.dxf.
Please make a solid 3D model of the finished-machined manifold block on the attached drawing (two sheets, all
sizes in decimal inches), with every port, cavity, passage, pocket and chamfer, so that the drilled lines
really meet inside the block.
Model the threads as plain holes at the tap drill size, include the drill points, and leave out the small edge
breaks and the plugs.
I want to change these sizes later as parameters, in inches: BlockLength (overall length), StepWidth
(front-to-back width of the step along the upper front edge), PressureGalleryDiameter (long passage behind
port P), TankGalleryDiameter (long passage behind port T) and MountingHoleDiameter (the four through holes,
not their counterbores).
When BlockLength changes, only the right end moves: the holes that start in the right end face move their
mouths with it and get longer or shorter so that they still end where they end now, and everything else stays
at its distance from the left end.
When StepWidth or one of the diameters changes, all other sizes, positions and depths stay as drawn.
```

*Claude Opus 5.6: passed, 7 min, $2.16.* The outline, the volume and all 72 holes are right, and the part followed when each of the five named sizes was changed.

![Hydraulic manifold: the window of Fusion with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-k2-manifold.png)

*Qwen4 35B-A3B: not passed, 21 min.* Nothing was made: the 20 minutes for a question ran out before there was a plan.

## K3: Assembly of 23 parts

An assembly drawing and eight part drawings in millimetres, with German names. Of the drawings, the picture shows the assembly drawing only. The message:

```text
The assembly drawing is C:\Plans\k3-assembly\plan.dxf, the part drawings are part-01.dxf to part-08.dxf beside
it.
Please build this indexing unit in 3D as an assembly in millimetres: each of the eight made parts (items 1 to
8) as its own component, named as in the parts list, and all put together in the position the assembly drawing
shows.
Add the standard parts 9, 11 and 13 to 19 in simple form (bearings as plain rings, screw heads without
sockets, the lock nut 13 as a plain ring without slots, the knob as a ball with its flat seat and threaded
hole 12 mm deep), and leave out items 10, 12 and 20, but keep the space of item 12 free.
Threads are plain cylinders of the nominal diameter over the thread length; below a blind thread the core hole
stays, and blind drilled holes end in a 120 degree point unless the drawing says the bottom is flat.
I want to change these sizes later as parameters: AxisHeight (spindle axis above the underside, 80; everything
on the axis and above it moves along, foot and window stay), SleeveLength (length of item 4, 46),
FlangeDiameter (spindle flange, 110), PinDiameter (tip of the index pin together with its holes in items 5 and
6, 10) and IndexPositions (number of index holes, 12, evenly spaced, one always under the pin).
When SleeveLength changes, the housing with its foot, its bore and its window, the spindle between the bearing
shoulder and the seat of the disc, and the recess inside the sleeve get longer by the same amount, and
everything behind the sleeve moves back with it, the bracket on top with its four holes in the housing
included; the two rear foot slots with their spot faces and the rear M6 hole in the underside also move back
by this amount and keep their size, while the two front foot slots, the front M6 hole and the clamping screw
stay where they are from the front.
```

*Claude Opus 5.6: passed, 11 min, $3.39.* All 23 parts are in their places without clashes, the eight made parts with their 70 holes are right, and the assembly followed when each of the five named sizes was changed. This is the second run; the first, two days before, passed too (13 min, $2.79).

![Assembly of 23 parts: the window of Fusion with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-k3-assembly.png)

*Qwen4 35B-A3B: not passed, 41 min.* One of the 23 parts was made, and it is unfinished. The 15 minutes for a step ran out.

![Assembly of 23 parts: the window of Fusion with the pane and the result of Qwen4 35B-A3B](images/test-k3-assembly-qwen4.png)

> **Built with the SDK** — the SDK recorded every run with a language model in this chapter: the messages, the scripts and what they returned. It does the same with your conversations, in the session folder under `%LocalAppData%\Kudos\FusionAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).

## Simulation reports compared with the screen

Three studies that Autodesk supplies already solved with Fusion's samples, and one of our own: the compressor fan of Inventor's sample jet engine, held at its five bolt holes, with 12 kN on its rim, solved in Autodesk's cloud. We saved their reports as described in [Asking](05-asking.md#the-results-of-a-simulation-study), read them with the script the agent uses, and compared the values with those on Fusion's screen (Fusion 2707.1.38, December 29, 2026). This checks the reading, not Fusion's calculation.

| Sample | Compared value | On the screen | From the report |
|---|---|---|---|
| StaticStress_AVE-01 (plate with a curved cut-out) | Normal ZZ stress, smallest and largest | -1.619 and 92.843 MPa | -1.619 and 92.843 MPa |
| StaticStress_AVE-02 (quarter of a hemisphere) | Von Mises stress, smallest and largest | 0.002 and 25.467 MPa | 0.002 and 25.467 MPa |
| StaticStress_AVE-02 (quarter of a hemisphere) | Displacement in X, smallest and largest | -0.052 and 185.054 mm | -0.052 and 185.054 mm |
| GripperArm - With Results (shape optimization) | Mass ratio and mass afterwards | 41.41 % and 0.057 kg | 41.41 % and 0.057 kg |
| Compressor fan (static stress) | Von Mises stress, smallest and largest | 2.533E-04 and 46.977 MPa | 2.533E-04 and 46.977 MPa |
| Compressor fan (static stress) | Displacement, smallest and largest | 0 and 0.025 mm | 0 and 0.025 mm |

- With a model: Claude Opus 5.6 read the fan's report for the [picture in chapter 5](05-asking.md#the-results-of-a-simulation-study). It took 25 seconds, cost $0.23, and every number in its answer is in the report. The report does not say where the largest values are or which faces are held, and the answer said so.
- With a design that has no report, the script gives no numbers, even when reports of other designs lie in the same folder.

## Reference: drawing and design size and processing time

This section is reference material. It gives processing times and memory use, measured with drawings and designs of three sizes. The figures apply to the conditions below and are not guaranteed values.

These are mainly the limits of Fusion's own processing. The add-in sets only one of them: one script may run for at most 2 minutes. How many seconds something takes also depends on how fast your PC is.

### Conditions

| Item | Condition |
|---|---|
| Method | The add-in's tools were run directly, without a language model. Every two seconds it was recorded whether Fusion answered. |
| Operations | Part drawings (DXF) were read. One part was added to a design again and again: a heat sink from a STEP file of NIST, a solid with 89 faces. |
| Date | January 2, 2027 |
| Software | Development build of the add-in |
| Environment | Virtual machine with 10 processor cores and 24 GB of memory |
| Scope | The add-in and Fusion together. The times also depend on the speed of the PC and on the content of the drawing. |

### Results

|  | Small | Medium | Large |
|---|---|---|---|
| Drawing | one part, one sheet | one part, three sheets | 42 sheets in one file, 102,677 elements, 36 MB |
| Reading the drawing | 0.7 s | 0.2 s | 6.2 s |
| Adding heat sinks in one script | 1.5 s for 100 | 31.8 s for 1,600 | 76.9 s for 3,000 |
| Listing the bodies | less than 0.1 s | 1.2 s | 9.6 s |
| Saving a table of all bodies | 100 rows | 1,600 rows | 3,000 rows |
| Longest time without an answer from Fusion | less than 2 s | 12.2 s | 27.2 s |
| Most memory used, with a sample assembly open beside it | 6.6 GB | 13.6 GB | 19.8 GB |
| Changes left by a script that ran out of time | none | none | none |
| After the undo | no body left | no body left | no body left |

### Notes

- Fusion did not crash. The drawing files were unchanged.
- The design of heat sinks is a measurement, not an example of a design: one real part was added repeatedly, to show how the time grows with the number of bodies. A design of many different parts may take longer; this was not measured.
- 5,000 heat sinks in one script: the add-in stopped the script at its limit of 2 minutes and took everything back. Fusion did not answer for up to 55 seconds meanwhile. Several steps are recommended for such a number.
- Progress window: while a script adds bodies, Fusion shows a progress window. **Cancel** there stops the script and takes its bodies back ([chapter 5](05-asking.md)). When all bodies are added, Fusion finishes them in one go and does not answer until that is done. The time for each body grows with the number of bodies in the design.
- What the add-in cannot read in a drawing, it reports in the answer.
- Drawings of many sheets: one sheet at a time is recommended where possible. The answer for the 42 sheets has more than 100,000 characters, which a language model has to read and which are charged.

### Sources

*Part drawings and the heat sink: National Institute of Standards and Technology (NIST), United States, public domain. The texts of the two single drawings were typed again, because the originals hold them as lines.*
