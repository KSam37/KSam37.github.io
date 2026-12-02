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

<!-- Draft carried over from the old site. Rewrite in your own words. -->

## Inherited design

The steering design we inherited worked, but it relied on expensive parts, 3D-printed or complex machined geometry, and press fits and adhesives that didn't hold reliably. Our job was to redesign it so a shop could make it consistently in a batch.

![The redesigned steering assembly.](steering-assembly.png "wide")

## Design for manufacturing

The steering system has eight unique components: the plate mount, rigid linkage, C-joint, steer bars, bushings, shaft collars, wire and servo. We redesigned them around four rules. Complex 3D geometry became flat profiles, cut on the waterjet and assembled with simple fasteners. Tolerances and machine time went only to the features that need them, the bushing bores and mating faces, and not to cosmetic surfaces. Bolted joints replaced press fits and adhesives wherever possible. And every part is cut from one material, aluminum plate, so the machining is predictable and repeatable.

## Process planning

Each part has an explicit operation sequence. For the plate mount: waterjet the profile and holes, drill the top holes to tolerance, face the back edge on the mill, then drill and tap.

![A steering part in the vise on the mill.](milling-part.jpg "small")

The C-joint takes the most operations: waterjet the profile, face the front and back, drill and ream the bushing bore, face the interior surfaces, then press in the bushing and ream it to final size. Each datum is set before the features that depend on it.

![C-joint: waterjet, face, drill and ream, press-fit bushing.](c-joint.png)
![Plate mount.](plate-mount-model.png)

![Toleranced drawing of the plate mount for shop fabrication.](plate-mount-drawing.png "wide")

![Checking a car with calipers in the shop, beside the stock and hardware list for the class run.](checking-car.jpg "wide")

![A chassis during assembly, with the car bodies behind it.](chassis-assembly.jpg "wide")
