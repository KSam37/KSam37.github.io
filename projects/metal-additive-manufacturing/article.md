---
title: Metal AM Process Characterization
summary: Mechanical characterization of additively manufactured 15-5PH stainless steel across process parameters, using DIC strain measurement and computer-vision porosity analysis.
date: 2021-08
org: UCF
period: "2021"
role: Researcher
team: University of Central Florida
tools: [Tensile testing, Digital image correlation, MATLAB image analysis]
tags: [Manufacturing, Mechanics]
cover: dic-strain-field.jpg
wip: true
---

<!-- Draft carried over from the old site. Rewrite in your own words. -->

## Process, porosity and strength

Metal additive manufacturing gives up the predictability of wrought stock in exchange for design freedom, and the process parameters leave behind internal porosity that controls where and how a part fails. Using AM parts in structures means measuring how the process parameters set the porosity, and how the porosity sets the mechanical behavior.

## Mechanical characterization

I ran tensile tests on 15-5PH stainless specimens printed across a range of process parameters, and recorded full-field deformation with digital image correlation instead of a single extensometer.

![Speckled AM tensile specimen.](speckled-specimen.jpg)
![Stress-strain curve reconstructed from DIC data.](stress-strain-curve.jpg)

- Reconstructed stress-strain curves and E<sub>yy</sub> strain fields from speckle-tracked video.
- Extracted modulus, yield and ultimate strength, and compared parameter sets to isolate the effect of the process.

![Overlaid responses across the parameter sweep.](parameter-sweep-curves.png "small")

## Porosity analysis

To explain the scatter, I wrote a MATLAB pipeline that segments pores in cross-sectional micrographs and measures their size, count and distribution, so porosity can be compared with the measured strength and failure location.
