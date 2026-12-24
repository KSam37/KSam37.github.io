---
title: Active Inverted V-Tail Flapping Aquatic Robot with Optimized Carbon Fiber Wings
summary: A 334 g robot that swims by flapping carbon fiber wings. I picked the wing shape from about 76,000 simulations, built the robot and tested it in the tank.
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

## Flapping underwater

This robot swims by flapping two carbon fiber wings and is controlled by two flaps in an inverted V-tail. I built it for an MIT class. The robot we started from has wings designed for both air and water, and I wanted to find a better wing just for swimming.

I picked the new wing shape from about 76,000 simulations. With it, the robot reached 0.65 m/s at 5 Hz in the tank, about three times as fast as with another wing I built that drew about the same torque.

![The full launch and swim in the tank.](swimming.webp)

## Wing optimization

Water is about 800 times as dense as air, so the loads on a wing flapping underwater are large enough to deflect it. The wing twists along its chord, which angles it to produce thrust. The goal was to find the shape that gives the most thrust for the torque the motor can supply, about 1 N·m per wing.

I set up the simulations in Ptera Software, an open-source flapping wing solver, and we added a model of how the carbon fiber twists under load. I started with a geometric sweep over span and chord lengths. It was a useful way to sample a large design space, but very inefficient. After that I used a coordinate search with a torque limit, and Bayesian optimization, which uses the wings already solved to predict which one to try next. The results are in an [interactive wing atlas](https://samkir.com/wing-studies/).

![Mean thrust against peak root torque. Colored points are 0.5 mm carbon fiber wings at each flapping frequency, gray points are other materials and models, and the outlined markers are the three wings I built.](wing-map.png)

I built three wings to test: the optimized wing, a smaller optimized wing, and a high torque wing that was not optimal. I simulated them again as built, and at 1 Hz the optimized wing gave about 4% more thrust than the high torque wing for about 18% less torque.

## Building the robot

The wings are 0.5 mm carbon fiber plate with a hollow carbon rod along the leading edge to reduce bending. The small wing was cut on a water jet, but this was more expensive and time intensive, so I cut the other two with shears around paper templates.

I also assembled and wired the core of the robot. It has two frame plates with the brushless motor, 23:1 gearbox, crank linkage, battery and electronics mounted between them.

![Parts of the core before assembly.](core-parts.jpg)
![Water jet cutting the small optimized wing.](waterjet.jpg)

For the tail, we made a custom flight controller board with an ESP32, an IMU and a pressure sensor to measure depth. We also waterproofed the two micro-servos by potting them in silicone. The first tail flaps deformed too much underwater, so we glued on carbon fiber tubes as stiffeners.

![The finished robot with the optimized wings.](labeled-robot.png)

## Tail control

As the robot flaps its wings, it pitches up and down with every stroke. Pitch PID brought down the average pitch, but it is reactive and didn't reduce the oscillation. We then tried a feedforward command timed to the wing stroke, which cut the oscillation from about ±8° to ±3° at 2 Hz. Neither one controlled depth. For that we used a cascaded controller, with depth as the outer loop and pitch as the inner loop, and it held the robot at 30 cm for over 6 seconds. The next step is to combine it with the feedforward command.

![Checking the tail control by hand.](tail-control.gif)

## Tank results

Measuring thrust directly underwater is challenging, so I used swim speed as a proxy and estimated the wing torque from battery power. The optimized wing was the fastest at 3 and 5 Hz. At 5 Hz it drew about the same torque as the high torque wing, which swam at 0.22 m/s. But the ranking did not hold at 2 Hz, where the high torque wing was faster (0.51 against 0.44 m/s).

![Mean swim speed with each of the three wings.](swim-speed.png)
![Average torque per wing from tank trials (solid) and simulation (hatched).](torque-sim-vs-tank.png)

The simulations were more reliable for comparing wing shapes than for predicting torque. For the optimized wing, the simulated torque was within 18% of the measurement from 2 to 4 Hz. For the high torque wing at 3 Hz, it was almost three times the measured value, and at 1 Hz it was too high for all three wings.

The largest part of that gap is probably bending along the span, which the model leaves out. Next I want to measure thrust directly and use high-speed video of the wing tip to calibrate the model.
