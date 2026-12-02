---
title: Metal AM Process Characterization
summary: How laser scan speed sets the strength and ductility of additively manufactured 15-5PH stainless steel, measured with DIC tensile tests and computer-vision porosity analysis.
date: 2021-08
org: UCF
period: "2021"
role: Undergraduate researcher
team: Laboratory for Advanced Materials and Additive Manufacturing, UCF
tools: [Tensile testing, Digital image correlation, MATLAB image analysis]
tags: [Manufacturing, Mechanics]
cover: strain-necking.gif
cover_caption: Local axial strain in an 800 mm/s bar from first load to fracture, with its stress-strain curve below and the other eleven bars in gray. Away from the neck the bar stretches about 8%; inside it, the strain passes 100%.
wip: true
---

<!-- Updated December 2026 from Projects/Additive Manufacturing (Mechanical Properties.xlsx, overlaid .fig plots, pore-analysis script).
     Check: the process is assumed to be laser powder bed fusion (200 W, mm/s scan speeds). Densities are known only for 400 and 1800 mm/s. -->

## Scan speed and strength

Additively manufactured metal parts are only as good as the process parameters that built them. Scan too fast and the laser doesn't fully melt each layer into the one below; scan too slow and it puts in more energy than the melt pool needs. Both leave porosity behind, and porosity sets where and how a part fails. I measured that trade-off for 15-5PH stainless steel, printed at a fixed 200 W laser power and four scan speeds from 400 to 2200 mm/s. This was my first research project, as a freshman, and the first time I wrote code to analyze experimental data.

## Tensile testing with DIC

I tested three flat tensile bars per scan speed, twelve in all, each with a 25 mm gauge length and a section of about 6 × 6 mm. Instead of a clip-on extensometer, I measured strain with digital image correlation: each bar was speckled, filmed during the test, and its E<sub>yy</sub> strain field reconstructed from the video. From the stress-strain curves I extracted elastic modulus, yield strength, ultimate tensile strength and strain at failure. The strain field at the top of this page is a fresh pass over the original speckle frames of one 800 mm/s bar, tracked in Python with pyramidal optical flow.

![A speckled tensile bar, rotated to horizontal. DIC tracks this pattern frame to frame to measure strain across the gauge section.](speckled-specimen.jpg)

## Results

800 mm/s was the clear optimum. It gave the highest ultimate tensile strength, 1236 ± 9 MPa, and the highest yield strength, about 850 MPa, while still stretching 28% before failure. Faster scans lost both strength and ductility: at 2200 mm/s the bars failed at 875 ± 26 MPa after only 3.9% strain. Slower was not better either. At 400 mm/s the bars stayed ductile (23%) but their strength fell back to 1091 ± 31 MPa, and their yield strength was the lowest of the set, about 580 MPa.

![Tensile curves and properties across the scan-speed sweep at 200 W. Strength and ductility both peak at 800 mm/s; the fastest scans fail early and the slowest lose strength.](scan-speed-sweep.png "wide")

Density tracks the same trend. The 400 mm/s bars measured 92.96% dense against 91.12% at 1800 mm/s, and that difference of under two points came with about three times the elongation (23% against 7.6%). A drop at both ends of the sweep fits the usual picture of lack-of-fusion pores at high speed and excess-energy pores at low speed.

## Porosity analysis

To connect strength to porosity, I wrote a MATLAB program for the cross-section micrographs coming out of the lab. It converts each image to grayscale and thresholds it, so porosity is simply the fraction of dark pixels. It then labels each connected region of dark pixels as a pore, measures its area, and plots the size distribution, using a calibration disk of known diameter to convert pixels to microns.

Rerunning the same steps on one of the original micrographs gives 7.2% porosity across 136 pores. Most pores are only a few pixels across, but the 19 larger than 30 px hold 80% of the pore area, so a handful of large, irregular pores dominate the porosity.

![One of the original micrographs, segmented again with the program's steps (Otsu threshold, connected regions) and colored by equivalent pore diameter. The image's scale wasn't saved, so sizes are in pixels; two touching pores near the center count as one.](pore-analysis.png "wide")
