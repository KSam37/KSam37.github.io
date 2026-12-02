---
title: Elephant Skin Mechanics
summary: Full-field strain measurement of elephant skin with digital image correlation, as reference data for biomimetic materials and soft robotics.
date: 2022-03
org: Georgia Tech
period: "2022"
role: Undergraduate researcher
team: Hu Laboratory for Biolocomotion
tools: [Digital image correlation, Basler machine-vision camera, Cyclic tensile testing, MATLAB]
tags: [Mechanics]
cover: fold-unfolding.gif
cover_caption: Local axial strain in a folded knit specimen as it is pulled, with the strain profile along its length below. The flat panels between the folds stretch about 25%; the fold lines stay near 10%.
wip: true
---

<!-- Updated December 2026 from the Elephant Research folder (Overlaid Curves figures, Graphite Test DIC data).
     Specimen source, size and test machine aren't in those files; add them if you have them. -->

## Elephant skin

Elephant skin is covered in deep folds and a network of fine wrinkles, and it has to stretch and recover every time the animal moves. In the Hu Lab I measured how folded and wrinkled regions of the skin respond to load, as reference data for biomimetic materials and soft robots that need large, reversible deformation.

## Method

I loaded skin specimens in cyclic tension and measured strain optically with digital image correlation (DIC). DIC tracks a high-contrast pattern on the surface from frame to frame and reconstructs displacement and strain over the whole specimen, without anything touching it. I compared a plain graphite coating with a speckled graphite pattern to see which gave the correlation better contrast to track, filmed the tests on a monochrome Basler machine-vision camera, and computed E<sub>yy</sub> strain fields (Eulerian and Lagrangian), displacement maps and stress-strain curves in MATLAB.

## Results

Both regions show the J-shaped curve typical of soft tissue: compliant at first, then stiffening sharply as the fibers in the skin straighten and take up load. The fold is stiffer early on. On first loading it carries 132 kPa at 5% strain, about twice the 67 kPa of the wrinkled region, and it reaches 300 kPa at 8.8% strain against 9.8%.

![Cyclic tension of a specimen from a fold and one from a wrinkled region. On first loading the fold carries about twice the stress at 5% strain; both keep about 4% strain after unloading, and the second cycle follows a steeper path.](fold-vs-wrinkle-cycles.png "wide")

The response also depends on loading history. After unloading, both specimens keep roughly 4% residual strain, and the second cycle follows a steeper, shifted path, the preconditioning behavior seen in other soft tissues.

I tested one specimen of each type, so these are observations rather than a statistical comparison.

<!-- Check: the Graphite Test 3 frames show a knit fabric specimen with horizontal folds, not skin. Say what it was (a skin analog? which fabric and fold geometry?). -->

The DIC test at the top of this page is on a knit fabric specimen with horizontal folds, speckled with graphite. The strain doesn't spread evenly along it. As it stretches, the flat panels between the folds take most of the strain, about 25% by the end of the test, while the fold lines stay near 10%.
