# 10. Test Results

[Manual](README.md) · Previous: [Troubleshooting](09-troubleshooting.md)

We gave Kudos Agent for Inventor drawings (DXF) of parts and of an assembly, and the STEP files of an equipment box, and asked for 3D models with sizes that can be changed later. This chapter shows what came out, with which model, and what it took in time and money. The messages we sent are printed in full, so you can copy one and change it for your own work.

## Results at a glance

| Task | Claude Opus 5.6 | [Opus 5.6 plans, Haiku 5.5 builds](05-asking.md#two-models-for-one-request) | Qwen4 35B-A3B |
|---|---|---|---|
| [K1: Gear reducer housing](#k1-gear-reducer-housing) | Passed · 11 min · $2.40 | Not tested | Not passed · 11 min<br>An open box |
| [K2: Hydraulic manifold](#k2-hydraulic-manifold) | Passed · 5 min · $1.76 | Not tested | Not passed · 21 min<br>Nothing was made |
| [K3: Assembly of 23 parts](#k3-assembly-of-23-parts) | Passed · 13 min · $3.45 | Not tested | Not passed · 21 min<br>Nothing was made |
| [K4: Two parts and an equipment box](#k4-two-parts-and-an-equipment-box-six-messages-in-one-chat) | 5 of 6 requests right · 23 min · $5.68<br>One had no answer, a fault of the add-in, since corrected | Not tested | Not tested |

- Claude Opus 5.6 built K1 to K3 at the first run and every part and the assembly of K4, and it is the model we recommend for this work.
- Qwen4 35B-A3B passed none of the first three. We ran K2 once more with it, with changes to the add-in that were meant to help it: it did not pass either.
- Reference data measured with large drawings and assemblies, without a language model: [Reference: drawing and assembly size and processing time](#reference-drawing-and-assembly-size-and-processing-time).
- Each task ran only once to three times, so this is not a success rate: the same message can end differently the next time. Always check the result before you use it.

## How we tested

- The drawings of K1 to K3 were made for this test; K4 uses published drawings and files. Each task is one message in a new chat; K4 is six messages in one chat. We approved the cards and did nothing by hand.
- A program of ours, not the agent, measured the finished part against the sizes of the drawing: the outline (within 0.1 mm), the volume (within 1 %), the number, diameter, place and depth of every hole, and the shape at thousands of points. Then it changed each size named in the message, one at a time, and measured again. For the assembly it also checked that every part is there, in its place, and that no two parts overlap where the drawing does not show it.
- For K2 and K3 our measuring program was wrong at first. We corrected it and measured the same result again.
- K1 to K3 ran from December 25 to 27, 2026, and K4 on January 2, 2027, with development builds of the add-in. Where a fault of the add-in stopped a run and we corrected it, this chapter says so.
- The time runs from sending the message to the end of the answer. The cost is calculated from the tokens used and Anthropic's prices in December 2026: for Opus 5.6, $4 per million input tokens and $20 per million output tokens, with other prices for cached input. Prices change. Qwen4 ran on our own PC, so it has no price per token.

| Setting | Claude Opus 5.6 | Qwen4 35B-A3B |
|---|---|---|
| Where the model runs | Anthropic's API | a llama.cpp server on our own PC with two NVIDIA RTX 3090 (24 GB each), model file IQ4_XS |
| Reasoning effort | Default (medium) | high |
| Max tokens per answer | 16,000 in K1 to K3, 32,000 in K4 | 32,000 |
| Time per question, plan step, plan | 5, 5 and 30 minutes | 20, 15 and 90 minutes |
| Can look at pictures | yes | no |

The pictures of the results show the window of Inventor with the pane of Kudos Agent on the right, after the answer. The line with our test license is left blank. Below the window, in the pictures of Claude Opus 5.6, are the drawing that was given and the result from above and from below. The picture of Qwen4 shows the result only.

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

*Claude Opus 5.6: passed, 11 min, $2.40.* The outline, the volume and all 62 holes are right, and the part followed when each of the six named sizes was changed.

![Gear reducer housing: the window of Inventor with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-k1-housing.png)

*Qwen4 35B-A3B: not passed, 11 min.* The run stopped at step 3 of 11 with an open box: none of the 62 holes, and the outline too small.

![Gear reducer housing: the window of Inventor with the pane and the result of Qwen4 35B-A3B](images/test-k1-housing-qwen4.png)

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

*Claude Opus 5.6: passed, 5 min, $1.76.* The outline, the volume and all 72 holes are right, and the part followed when each of the five named sizes was changed.

![Hydraulic manifold: the window of Inventor with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-k2-manifold.png)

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

*Claude Opus 5.6: passed, 13 min, $3.45.* All 23 parts are in their places without clashes, the eight made parts with their 70 holes are right, and the assembly followed when each of the five named sizes was changed. We ran it again two days later. The first attempt ended when Inventor closed unexpectedly before the agent answered: an update of Windows Terminal had moved a font that the pane uses. We corrected the pane, and the next run passed (10 min, $3.30).

![Assembly of 23 parts: the window of Inventor with the pane and the result of Claude Opus 5.6, and the drawing that was given](images/test-k3-assembly.png)

*Qwen4 35B-A3B: not passed, 21 min.* Nothing was made: the 20 minutes for a question ran out before there was a plan.

## K4: Two parts and an equipment box, six messages in one chat

Real drawings and files instead of ones made for the test: the drawings of a spacer and of a heat sink in inches, and the STEP files of a small equipment box with a cover, a mounting plate and a module. We sent six messages one after the other in the same chat, as in a working session. Of the drawings, the picture shows one sheet of the heat sink only. The messages:

1. The spacer

```text
The drawing is C:\Plans\k-box\905.dxf.
Please make a 3D solid model of the shouldered spacer on this drawing (part 827-9999-905), in inches.
The drawing gives only limits for the diameters: use the middle of each range. Make the R.005 MAX corner .005,
and end the large bore with a normal 118 degree drill point.
I want to change the length of the large body later, so make the .910 a parameter called BodyLength. When it
changes, the shoulder end stays as it is and the large bore gets longer with the body.
```

2. The heat sink

```text
The drawing is C:\Plans\k-box\906.dxf.
Next is the heat sink, part 827-9999-906, also in inches. Its drawing has three sheets side by side. Please
model it as a separate solid part.
Two sizes are missing on the drawing, so take them from here: the four round pins are .1875 in diameter with a
half-round end, and the inside corner of the small L-shaped pad on the underside has a radius of .135.
Where the drawing gives only limits, use the middle of the range. The two blind holes end in a normal 118
degree drill point, and the four small holes in the feet go right through. Leave out the part marking.
```

3. The box as an assembly

```text
Now an assembly. The four STEP files of a small equipment box are in C:\Plans\k-box\step:
nist_ftc_07_asme1_rd.stp is the box, nist_ftc_08_asme1_rc.stp the cover, nist_ftc_09_asme1_rd.stp the mounting
plate and nist_ftc_10_asme1_rb.stp the module that goes on the plate. The module is in millimetres, the other
three are in inches.
Please put them together in a new assembly the way they were designed: the plate lies on the four raised pads
inside the box, the module is screwed down flat on the plate, and the cover closes the box. The mating faces
must sit flat on each other, all the screw holes must line up, and no part may run into another.
The screw patterns also fit the other way round, so please watch the direction: the module sits at the end of
the box away from the wall with the three large cable holes, with its open pocket over the big cut-out in the
plate. The plate has the chamfered side of its corner holes facing up, and the big opening in the cover is
right above the module.
When it is together, give me a parts list with the length, width and height of each part in inches, and the
outside size of the closed box.
```

4. A hole list

```text
For the shop I need a hole list of these four parts. For each part, please make a table with one line per hole
size: diameter, how many, through or blind, the depth of the blind ones, and the diameter and depth of any
counterbore. Only the round holes, no slots or cut-outs. Give the module in millimetres and the other three in
inches.
```

5. Clearances

```text
Before we order the cables I need three clearances in the closed box, in inches to three decimals: from the
highest point of the module up to the underside of the top panel of the cover, from the underside of the plate
down to the floor of the box, and the smallest gap between the outer edge of the plate and the side walls of
the box. Please also check whether any two of the parts run into each other.
```

6. A change

```text
One change to the spacer from the first drawing: the large body has to be 1.010 long instead of .910. The
shoulder end, all diameters and the .075 from the shoulder to the step in the bore stay as they are. Leave the
heat sink and the box alone. Tell me the new overall length, how deep the large bore is now, and by how much
the volume has grown.
```

*Claude Opus 5.6: five of the six right, one without an answer, 23 min, $5.68 for all six.*

| Message | Result |
|---|---|
| 1. Spacer | Right: all sizes, the volume and the parameter `BodyLength`. The first script failed, and the agent built the part again by itself |
| 2. Heat sink | Right: 4.037 x 2.738 x 0.768 in, all 19 round faces and holes, all 39 flat faces, and the volume |
| 3. Assembly | Right: the four parts are in their places, and the closed box measures 12.268 x 8.768 x 7.250 in. The answer names an overlap of 0.000001 in³ between the plate and the box, which comes from the shape of the parts themselves |
| 4. Hole list | **No answer.** The agent had counted the holes, but the add-in stopped its answer by mistake |
| 5. Clearances | Right: 5.025, 0.450 and 0.054 in, and the small overlap named again |
| 6. Change | Right: 1.095 in overall, the large bore 0.935 in deep, 0.00173 in³ more volume. The other parts were not touched |

- The hole list failed because of a fault of the add-in, not of the model: four tables with the same heading were taken for a model that repeats itself. We corrected this. The corrected add-in shows such an answer to its end; we checked that with a prepared answer and did not run the request with Claude again.
- Inventor did not crash, and the six files we gave were unchanged. While the clearances were calculated, Inventor did not respond for about 40 seconds, twice. That is longer than the 30 seconds we aim for: the script compared the faces of the parts pair by pair, and the add-in ran it twice. We corrected both on January 2, 2027. The add-in now tells the model to measure the distance between two parts in one step, and such a script runs only once. Between two parts of Autodesk's jet engine sample with about 3,000 faces together, that step took 0.7 seconds. We did not run this request with Claude again.

![Two parts and an equipment box: the box in Inventor, the pane with the answer of Claude Opus 5.6 about it, the drawing of the heat sink, and the finished heat sink and spacer](images/test-k4-box.png)

*The sources of the drawings and files are named at the end of this chapter.*

## Stress analysis compared with hand calculations

Four problems have a known answer from the textbooks. We drew their sizes and loads at random, once in millimetres and once in inches, and ran each through the add-in's [stress analysis](05-asking.md#stress-analysis-of-a-part) in Inventor 2027.2, in steel. No model took part: this checks the add-in and Inventor's calculation, not the agent's choice of supports and loads.

| Problem | Compared value | By hand | In Inventor | Difference |
|---|---|---|---|---|
| Bar held at one end, force on the other (mm) | Displacement of the end | 0.4753 mm | 0.4728 mm | -0.5 % |
| Bar held at one end, force on the other (inch) | Displacement of the end | 1.259 mm | 1.253 mm | -0.5 % |
| Bar on two supports, pressure from above (mm) | Displacement in the middle | 0.1045 mm | 0.1055 mm | +1.0 % |
| Bar on two supports, pressure from above (inch) | Displacement in the middle | 0.0728 mm | 0.07354 mm | +1.0 % |
| Plate with a hole, pulled (mm) | Largest 1st principal stress | 131.5 MPa | 131.7 MPa | +0.1 % |
| Plate with a hole, pulled (inch) | Largest 1st principal stress | 189.4 MPa | 186.3 MPa | -1.6 % |
| Thick pipe with pressure inside (mm) | Hoop stress at the inner face | 25.72 MPa | 26.14 MPa | +1.6 % |
| Thick pipe with pressure inside (inch) | Hoop stress at the inner face | 72.96 MPa | 74.17 MPa | +1.7 % |

- In all eight, the loads and the holding forces agree within 1 %.
- For the plate, the textbook gives the 1st principal stress. The largest von Mises stress, which the agent names first, is up to 7 % lower there.
- With a model: Claude Opus 5.6 worked out the supports and loads of the [guide vane ring in chapter 5](05-asking.md#stress-analysis-of-a-part) (582 faces) from one message. It took 4 min 54 s, including the seven windows, and cost $0.54. That part has no known answer to compare with. Four more parts are in [the next section](#stress-analysis-of-jet-engine-parts).
- Real parts are less simple. How well the result fits depends on how well the supports and loads fit reality; check them on the card.

## Stress analysis of jet engine parts

Four parts of Autodesk's sample Jet Engine, each asked about once in the pane, with Claude Opus 5.6 in Inventor 2027.2. The messages for the first three were written without knowledge of how the add-in works. The turbine housing came later, with a message of our own, after the agent had got better instructions for finding the place of a largest value. No textbook has the answer for these shapes, so we ran the same analysis a second time with the supports and loads typed in by us and without a model: this checks whether the agent turned the message into the right conditions and reported the right numbers.

| Part | Asked for | The agent's answer | Our own run | Time | Cost |
|---|---|---|---|---|---|
| Compressor fan | Largest displacement | 0.0248 mm | 0.02476 mm | 5 min 35 s | $0.34 |
| Turbine shaft | Largest von Mises stress | 156.7 MPa | 156.7 MPa | 3 min 50 s | $0.36 |
| Turbine shaft | Displacement of the end | at most 0.218 mm | 0.2183 mm | (same run) | (same run) |
| Combustion casing | Smallest safety factor | 1.51 | 1.51 | 5 min 29 s | $0.72 |
| Turbine housing | Largest displacement | 0.048 mm | 0.04751 mm | 6 min 33 s | $0.91 |

- In all four, the supports, the loads and their directions were the ones in the message, and loads and holding forces agree within 0.1 %.
- The displacement of the shaft also fits a hand calculation of the shaft as a tube held at one end (about 0.22 mm).
- The time includes Inventor's windows. Our test program confirmed them, at about 20 seconds for each.

### Compressor fan

The message:

```text
I need a quick static check on this fan disc. It is bolted to its shaft through the five 12 mm holes around the centre, so treat the walls of those five holes as completely fixed. The air load comes in at the outside: 12 kN in total, acting parallel to the axis in the +Z direction, spread evenly over the outer cylindrical surface of the rim, i.e. the surface the blades grow out of. Nothing else is loaded or held. What is the largest displacement anywhere on the part, blades included, in mm, and where does it occur?
```

*Value right, place not named, 5 min 35 s, $0.34.* The agent said that it could not see the place, because Inventor showed the stress, and how to show it: double-click **Displacement** under **Results**. We did that for the picture. The largest displacement is at the tips of the blades. The agent now asks for this and then names the place: see [Turbine housing](#turbine-housing).

![The compressor fan coloured by its displacement, red at the tips of the blades, next to the message and the start of the agent's answer](images/test-engine-fan.png)

1. Inventor's colours for the displacement. The movement is drawn much larger than it is.
2. The message in the pane.
3. The start of the answer.

### Turbine shaft

The message, with the loads in pounds-force:

```text
Can you run a stress check on this turbine shaft for me? The flange is bolted up solid against the turbine wheel, so take the flat outer face of the flange (the big round face at the very end of the part, facing away from the shaft) as fully fixed. At the other end, the splined one, two loads act on the flat ring-shaped end face: 300 lbf sideways in the -Y direction, and 500 lbf pushing straight along the shaft axis towards the flange. Both are totals and act at the same time. I'd like the peak von Mises stress in MPa and where it sits, and how many mm the splined end moves sideways.
```

*Passed, 3 min 50 s, $0.36.* The agent turned the view to find the place: the rounding where the shaft runs into the flange. Inventor marks its largest value there.

![The turbine shaft at its flange, red in the rounding, with Inventor's mark of the largest stress, next to the agent's answer](images/test-engine-shaft.png)

1. Inventor's mark of the largest value. We switched it on after the answer, to check the place.
2. The agent's answer: the place and the values.

### Combustion casing

The message, with two loads and two kinds of support:

```text
We're going to proof-test this combustion casing and I want to know how much margin we have. The flange at the low-Z end is bolted to a thick test plate: take the walls of its ten bolt holes as fixed, and don't let that flange's flat end face (at Z = -6) move in the Z direction, though it is free to slide sideways on the plate. Inside we apply 80 bar, pushing outwards on the whole cylindrical bore. The blanking cover on the other flange is pushed off by the same pressure, so also put a total of 8.3 kN in the +Z direction on the flat end face of that upper flange (at Z = 46.5), spread evenly. What is the lowest safety factor against yield, and at which spot?
```

*Passed, 5 min 29 s, $0.72.* The agent named the place, just under the upper flange, and a second, broader area with a safety factor of about 1.6. One of its scripts failed while it turned the view; it corrected the script by itself.

![The combustion casing coloured by its stress, red at the upper ends of the grooves, next to the agent's answer](images/test-engine-casing.png)

1. Inventor's colours for the von Mises stress. We turned the view back to the whole part for the picture.
2. The agent's answer: the smallest safety factor, its place, and the values.

### Turbine housing

The message:

```text
This turbine housing is bolted to the engine at its wide rear end: treat the flat ring face there as fully fixed. Hot gas presses on the whole inside of the shell with 3 bar. Nothing else is loaded or held. How far does the housing move at most, in mm, and where is that spot?
```

*Passed, 6 min 33 s in two messages, $0.91.* The agent answered 0.048 mm and asked for two clicks before it could name the place, because Inventor gives it the value only: double-click **Displacement** under **Results**, press **Maximum Value**, then write "done". We did, and it named the place: the front end of one of the eight screw pockets, on the outside of the wide cone, about 57 mm in front of the held ring. Inventor's mark is on the same spot.

![The turbine housing coloured by its displacement, red at the front ends of the screw pockets, with Inventor's mark of the largest value, next to the agent's answer](images/test-engine-housing.png)

1. Inventor's colours for the displacement, after our two clicks. The movement is drawn much larger than it is.
2. Inventor's mark of the largest value. Its spot is hidden in this view; the agent then turned the view to see it.
3. The end of the agent's first answer: the conditions, and what it assumed.

- "The whole inside" includes the sides of the eight screw bosses that stand in the shell. The agent loaded them too, and said so under "Assumed". They are easy to miss: we left them out of our own run at first and got 0.0285 mm, 40 % less. So read the loads on the card before you approve.
- Naming the place cost more than the analysis, $0.69 of the $0.91: the agent worked out the position with scripts of its own, of which one failed and one took too long. When Inventor's mark tells you enough, you need not ask.

## Motion compared with hand calculations

Two mechanisms whose motion can be worked out by hand, with sizes drawn at random, calculated through the add-in in Inventor 2027.2's Dynamic Simulation. No model took part.

| Mechanism | Compared value | By hand | In Inventor |
|---|---|---|---|
| Pendulum, a steel bar 247 mm long, swinging 3.8° | Time of one swing there and back | 0.7795 s | 0.7794 s |
| Crank mechanism, crank 38 mm, rod 149 mm, 220 rpm | Stroke of the piston | 76 mm | 76.0 mm |
| Crank mechanism, crank 38 mm, rod 149 mm, 220 rpm | Highest speed of the piston | 903.6 mm/s | 903.6 mm/s |
| Crank mechanism, crank 38 mm, rod 149 mm, 220 rpm | Highest acceleration of the piston | 25,313 mm/s² | 25,313 mm/s² |
| Crank mechanism, crank 38 mm, rod 149 mm, 220 rpm | Force on the piston at the dead centre | 3.123 N | 3.123 N |

- With a model: Claude Opus 5.6 calculated the exhaust nozzle of the [jet engine in chapter 5](05-asking.md#motion-of-an-assembly) (755 parts, 16 joints) from one message, with the motion set in Inventor before. It took 2 min 49 s and cost $0.65. The swing of the flaps (15.7°), their speed at the end and the force of one segment are the same as in our own run of the simulation without a model; there is no hand calculation for this part. The [next section](#motion-of-the-whole-jet-engine) shows the same question without anything set before.
- Both assemblies are frictionless and exact. A real machine has friction and play, which this does not show.

## Motion of the whole jet engine

The exhaust nozzle of the [jet engine in chapter 5](05-asking.md#motion-of-an-assembly) once more, now from the start: the engine was open in Inventor, and nothing was set in Dynamic Simulation. Asked once, with Claude Opus 5.6. The message:

```text
The exhaust nozzle of this jet engine gets narrower when the ring Flare Base slides to the rear along the engine's axis. Use Dynamic Simulation: the ring moves 4 mm to the rear at a constant 10 mm/s, without gravity and without friction. How far do the flaps swing, how fast do they turn at the end, and which force does the ring need?
```

*Passed, 6 min 35 s in two messages, $0.95.* The agent made a copy of the engine with all its 755 parts, opened it in Dynamic Simulation and wrote what to set there: the joint, the direction, the speed, the time and the number of steps. We set that, wrote "continue", and it calculated and answered.

![The whole jet engine in Inventor's Dynamic Simulation, next to the agent's steps for setting the motion of the ring](images/test-engine-nozzle.png)

1. The copy of the engine. Nothing was taken out.
2. Inventor's Simulation Player with the time and the steps the agent asked for.
3. What the agent asked us to set.

In the picture, bypass mode is on: the button on the left says **Bypass permissions** instead of **Ask before running**.

| Compared value | The agent's answer | Our own run |
|---|---|---|
| Swing of the flaps | 15.7° | 15.70° |
| Their speed at the end | 51.1°/s | 51.08°/s |
| Force on the ring, for one set of flaps | 0.175 N | 0.1751 N |
| Force on the ring, for all 20 sets | 3.50 N | 20 times one set |

- Our own run is the same simulation without a model. It shows that the agent set up and read the simulation correctly; there is no hand calculation of the whole nozzle.
- Only the first of the 20 sets of flaps moves in Dynamic Simulation. The agent said so and counted the other 19 in.
- The force only sets the flaps and levers in motion. The agent wrote that the gas pressure is not included and that no drive should be chosen from this number.
- An earlier development version of the add-in, asked the same question, began to delete parts from its copy, and we stopped it. The agent is now told to keep the whole assembly.

## Reference: drawing and assembly size and processing time

This section is reference material. It gives processing times and memory use, measured with drawings and assemblies of three sizes. The figures apply to the conditions below and are not guaranteed values.

### Conditions

| Item | Condition |
|---|---|
| Method | The add-in's tools were run directly, without a language model. Every two seconds it was recorded whether Inventor answered. |
| Operations | Part drawings (DXF) were read. One part was placed in an assembly again and again: the heat sink of K4, from NIST's STEP file, a solid with 89 faces. |
| Date | January 2, 2027 |
| Software | Development build of the add-in |
| Environment | Virtual machine with 10 processor cores and 24 GB of memory |
| Scope | The add-in and Inventor together. The times also depend on the speed of the PC and on the content of the drawing. |

### Results

|  | Small | Medium | Large |
|---|---|---|---|
| Drawing | one part, one sheet | one part, three sheets | 42 sheets in one file, 102,677 elements, 36 MB |
| Reading the drawing | 0.5 s | 0.2 s | 7.0 s |
| Placing heat sinks in an assembly | 1.5 s for 100 | 12.0 s for 1,600 | 67.7 s for 5,000 |
| Listing the parts | less than 0.1 s | less than 0.1 s | 0.3 s |
| Saving a table of all parts | 100 rows | 1,600 rows | 5,000 rows |
| Longest time without an answer from Inventor | 8.7 s | 9.8 s | 9.3 s |
| Most memory used | 2.9 GB | 3.1 GB | 3.6 GB |
| Changes left by a script that ran out of time | none | none | none |
| After the undo | no part left | no part left | no part left |

### Notes

- Inventor did not crash. The drawing files were unchanged.
- The assembly of heat sinks is a measurement, not an example of a design: one real part was placed repeatedly, to show how the time grows with the number of parts. An assembly of many different parts may take longer; this was not measured.
- What the add-in cannot read, it reports in the answer: no dimension to take the scale from, a view with too many lines to follow its outline, and the number of small symbols left out.
- Drawings of many sheets: one sheet at a time is recommended where possible. The answer for the 42 sheets has more than 100,000 characters, which a language model has to read and which are charged.

### Sources

*Part drawings, the heat sink, and the drawings and STEP files of K4: National Institute of Standards and Technology (NIST), United States, public domain. The texts of the two single drawings were typed again, because the originals hold them as lines; K4 uses the same two drawings.*

> **Built with the SDK** — the SDK recorded every run with a language model in this chapter: the messages, the scripts and what they returned. It does the same with your conversations, in the session folder under `%LocalAppData%\Kudos\InventorAgent`. See [Sessions — Rollout recording](../../../SESSIONS.md#rollout-recording).
