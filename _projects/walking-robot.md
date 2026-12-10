---
title: Mechanical Walking Robot
summary: An eight-legged walking robot built on Jansen linkages for my senior design project at Stony Brook.
date: 2024-05-01
dates: Fall 2023 – Spring 2024 · Senior Design, Stony Brook University
tags: [Jansen linkages, Arduino, NEMA 17, A4988, PCB design]
cover:
repo:
video:
cad:
figure: walking-robot
layout: project
---

## Problem
For senior design, I led a team that set out to build a robot that walks using a purely mechanical leg linkage
rather than a joint motor for every leg. We used four sets of Jansen linkages, which makes eight legs,
so a single rotating input per set turns into a smooth walking motion.

## Build
- **Mechanism:** four sets of Jansen linkages (eight legs), designed with attention to tolerance stack-up
  so the gait stays repeatable.
- **Electronics:** I designed a custom board and simple PCBs for power distribution and signal processing.
- **Control:** an Arduino drives NEMA 17 stepper motors through A4988 drivers, using the Stepper library.
  I tuned the current and step profiles for a smooth, power-efficient gait.

<!-- Add build photos here, e.g.
![Linkage assembly](/assets/projects/walking-robot/linkage.jpg)
-->

## Results
- Validated repeatability, tolerance stack-up and failure modes, and wrote the test plans.
- Iterated on the gait based on testing.
- Wrote a demo write-up covering setup, calibration and common failure modes.

<!-- Add a demo video or GIF and any numbers (walking speed, weight, battery life). -->

<!-- ## Next time
What would you change in version two? -->
