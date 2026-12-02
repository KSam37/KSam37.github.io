---
title: Elephant Skin Mechanics
summary: Full-field strain measurement of elephant skin with digital image correlation, as reference data for biomimetic materials and soft robotics.
date: 2023-06
org: Georgia Tech
period: "2023"
role: Undergraduate researcher
team: Hu Laboratory for Biolocomotion
tools: [Digital image correlation, Cyclic tensile testing, MATLAB]
tags: [Mechanics]
cover: dic-strain-field.gif
cover_caption: Eyy engineering strain field evolving through a loading cycle (Eulerian frame).
wip: true
---

<!-- Draft carried over from the old site. Rewrite in your own words.
     The only usable image is the strain animation. The speckle and specimen
     photos are tiny (in _unused/). Add higher-resolution images if you have them. -->

## Soft-tissue mechanics

Biological soft tissues combine properties that engineered materials rarely manage together: large reversible deformation, stiffness that depends on direction, and toughness. Elephant skin is an extreme example that is also practical to study. Measuring how it strains under load gives the Geometry of Materials Lab a reference for designing programmable, biomimetic materials.

## Digital image correlation

Digital image correlation (DIC) tracks a high-contrast speckle pattern across video frames to reconstruct displacement and strain over the whole specimen without touching it. I prepared the specimens, applied the speckle patterns, ran the tensile tests and processed the video into strain fields.

- Compared graphite-coated and speckled specimens to see which gave better contrast and tracking.
- Computed E<sub>yy</sub> strain fields (Eulerian and Lagrangian) and displacement maps in MATLAB.
- Ran cyclic loading to capture the tissue's hysteresis and its dependence on loading history.

## Results

Strain is far from uniform across the skin. It concentrates around wrinkles and other structural features, and the response stiffens and shifts from one loading cycle to the next. Soft-tissue constitutive models need measurements like these to be validated against.
