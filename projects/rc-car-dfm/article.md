---
title: Manufacturing at Scale of an RC Car
summary: Re-engineering an RC car steering system for batch production. 3D geometries flattened into waterjet-cut aluminum profiles, with tight tolerances only where the mechanism needs them.
date: 2025-12
org: MIT
period: Fall 2025
role: Steering team, design & process planning
team: MIT 2.810 Manufacturing Processes & Systems
tools: [Waterjet, Mill, Drill & tap, Fusion 360]
tags: [Manufacturing]
cover: class-fleet-lineup.jpg
metrics:
  - value: "8"
    label: Unique components re-engineered
  - value: "1"
    label: Material, aluminum plate
wip: true
---

<!-- Updated December 2026 from "Steering Manufacturing Review.pptx" (Nov. 12, 2025).
     Cycle times and costs below are the review's estimates. Add how the production run and race actually went, and what you personally did on the team. -->

## Inherited design

In MIT's 2.810 Manufacturing Processes and Systems, the class builds a fleet of RC cars for a final race, with each team responsible for one subsystem. Our six-person steering team inherited a design that worked but relied on expensive parts, 3D-printed or complex machined geometry, and press fits and adhesives that didn't hold reliably. Our job was to turn it into something a shop could make 40 times, consistently.

![The redesigned steering assembly.](steering-assembly.png "wide")

## Requirements

The course set the first constraint. The car has to get around the turn without any part of it sweeping outside the track, which depends on both the wheelbase and the steering angle. A parameter sweep of the two showed that every 2 inches of wheelbase costs about 8° of steering angle, so we asked for a wheelbase of at most 1.4 ft and designed for as much steering angle as we could get. A Fusion 360 motion study showed the linkage reaching ±60° at the wheels for 135° of servo rotation.

## Design for manufacturing

The assembly has eight unique components: four machined parts (the plate mount, rigid linkage, C-joint and steer bars), purchased bushings and shaft collars, a formed steel-wire link, and the servo. We redesigned them around a few rules. Every machined part is a flat profile cut from 6061 aluminum plate on the waterjet, in 1/8, 1/4 or 3/4 in stock, and 3D shapes are built up from those profiles with simple fasteners. Tolerances and machine time go only where the mechanism needs them, at the bushing bores and mating faces. Bolted joints replace the adhesives, and the one press fit left, the bushing in the C-joint, is reamed after pressing so the final bore is set by the reamer rather than by the fit.

## Process planning

Each part has an explicit operation sequence. The plate mount is waterjet cut from 1/4 in plate, its top holes drilled to tolerance, its back edge faced on the mill, and the back-edge holes drilled and tapped. The steer bars and linkage need only a waterjet profile with undersized holes, drilled out for M3 screws.

![A steering part in the vise on the mill.](milling-part.jpg "small")

The C-joint takes the most work. It starts as a 3/4 in waterjet profile, is faced 0.02 in on the front, back, top and bottom, gets a reamed 3/8 in bushing bore and drilled M3 and M4 holes, and has its interior face milled to 0.25 in. The bushing is then pressed in and reamed to a 0.25 in bore for the D-shaft. Each datum is faced before the features that are measured from it.

![C-joint: waterjet, face, drill and ream, press-fit bushing.](c-joint.png)
![Plate mount.](plate-mount-model.png)

![Toleranced drawing of the plate mount for shop fabrication.](plate-mount-drawing.png "wide")

## Production estimates

Timing each operation put one steering subassembly at about 77.5 minutes, and the mill is the bottleneck: the two C-joints alone take about 50 minutes of milling. Modeling the line with failure and repair rates for the waterjet, mill and operators gave about 0.9 subassemblies per hour. Stock and hardware for all 40 cost $987. Including machine time, setup amortized over a batch of 50 and overhead, we estimated $32.62 per subassembly.

![Checking a car with calipers in the shop, beside the stock and hardware list for the class run.](checking-car.jpg "wide")

## Risks

The review also named where the design was most likely to fail. The servo, a Futaba S3003, travels only about 90° against the 120 to 135° the linkage needs, so we added a mechanical angle expander. Its 4.1 kg·cm stall torque might not turn the wheels on the sandpaper track, so we planned for a stronger servo. And the hand-bent wire link was the biggest source of variation between cars, since a bend that creeps can jam the steering. We fixed the bend spacing at 2.6 in and crimped each bend below 30° after insertion to lock it.

![A chassis during assembly, with the car bodies behind it.](chassis-assembly.jpg "wide")
