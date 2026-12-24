---
title: Active Inverted V-Tail Flapping Aquatic Robot with Optimized Carbon Fiber Wings
summary: A 334 g robot that swims by flapping carbon fiber wings. I selected the wing shape from about 76,000 simulations, built the robot and validated it in swimming experiments.
date: 2026-12
org: MIT
period: Fall 2026
wip: true
role: Wing design and robot build
team: M. Fernandez, S. Kirschner. MIT 2.S986 Robotics Locomotion Across Fluids
tools: [Python, Ptera Software, Bayesian optimization, Water jet]
tags: [Robotics, Simulation]
cover: cover.png
card_image: home-card.webp   # home page card. Delete this line to use the still cover instead
---

## Overview

This robot swims by flapping two carbon fiber wings and is controlled by two flaps in an inverted V-tail. I built it for an MIT class. The baseline robot has wings designed for both air and water, and I wanted to find a better wing just for swimming.

I selected the new wing shape from about 76,000 simulations. With it, the robot reached 0.65 m/s at 5 Hz in free-swimming tests, about three times as fast as with another wing I built that drew about the same torque.

![Launch and swimming test.](swimming.webp)

## Wing optimization

Water is about 800 times as dense as air, so the loads on a wing flapping underwater are large enough to deflect it. The wing twists along its chord, which angles it to produce thrust. The goal was to find the shape that gives the most thrust for the torque the drivetrain can supply, about 1 N·m per wing.

I set up the simulations in Ptera Software, an open-source flapping wing solver, and we added a model of how the carbon fiber twists under load. I started with a geometric sweep over span and chord lengths. It was a useful way to sample a large design space, but very inefficient. After that I used a coordinate search with a torque limit, and Bayesian optimization, which uses the wings already solved to predict which design to evaluate next. The results are in an [interactive wing atlas](https://samkir.com/wing-studies/).

![Mean thrust against peak root torque. Colored points are 0.5 mm carbon fiber wings at each flapping frequency, gray points are other materials and models, and the outlined markers are the three wings I built.](wing-map.png)

I built three wings to test: the optimized wing, a smaller optimized wing, and a high torque wing that was not optimal. I simulated them again as built, and at 1 Hz the optimized wing gave about 4% more thrust than the high torque wing for about 18% less torque.

## Design and fabrication

The wings are 0.5 mm carbon fiber plate with a hollow carbon rod along the leading edge to reduce spanwise bending. The small wing was cut on a water jet, but this was more expensive and time intensive, so I cut the other two with shears around paper templates.

I also assembled and wired the core of the robot. It has two frame plates with the brushless motor, 23:1 gearbox, crank linkage, battery and electronics mounted between them.

![Core components before assembly.](core-parts.jpg)
![Water jet cutting of the small optimized wing.](waterjet.jpg)

For the tail, we made a custom flight controller board with an ESP32, an IMU and a pressure sensor to measure depth. We also waterproofed the two micro-servos by potting them in silicone. The first tail flaps deformed too much underwater, so we bonded on carbon fiber tubes as stiffeners.

![The finished robot with the optimized wings.](labeled-robot.png)

## Tail control

As the robot flaps its wings, its pitch oscillates at the flapping frequency. Pitch PID is reactive, so it reduced the average pitch but not the oscillation. We then tested a feedforward command synchronized to the wing stroke, which reduced the pitch amplitude from about ±8° to ±3° at 2 Hz. Neither one controlled depth. For that we used a cascaded controller, with depth as the outer loop and pitch as the inner loop, and it held a depth of 30 cm for over 6 seconds. The next step is to combine it with the feedforward command.

![Functional test of the tail control in air.](tail-control.gif)

## Experimental validation

Measuring thrust directly underwater is challenging, so I used swim speed as a proxy and estimated the wing torque from battery power. The optimized wing was the fastest at 3 and 5 Hz. At 5 Hz it drew about the same torque as the high torque wing, which swam at 0.22 m/s. But the ranking did not hold at 2 Hz, where the high torque wing was faster (0.51 against 0.44 m/s).

![Mean swim speed with each of the three wings.](swim-speed.png)
![Average torque per wing from in-water experiments (solid) and simulation (hatched).](torque-sim-vs-tank.png)

The simulations were more reliable for comparing wing shapes than for predicting torque. For the optimized wing, the simulated torque was within 18% of the measurement from 2 to 4 Hz. For the high torque wing at 3 Hz, it was almost three times the measured value, and at 1 Hz the model over-predicted the torque for all three wings.

The largest part of the sim-to-real gap is probably spanwise bending, which the model neglects. Next I want to measure thrust directly and use high-speed video of the wing tip to calibrate the model.
