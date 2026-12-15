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

## Prototype and CAD documentation

The physical prototype uses a central electronics enclosure with geared linkage assemblies mounted on either side. The final CAD assembly and drawing sheet document the mounting hubs, front and rear shafts, gears, couplers, stepper motors, A4988 motor drivers, Arduino Nano (as labeled in the CAD drawing), and front ultrasonic sensor. The exact controller installed in the photographed prototype is not confirmed by the drawing alone.

{% assign media_root = '/assets/projects/walking-robot/' %}
{% assign prototype = site.static_files | where: 'path', '/assets/projects/walking-robot/prototype.jpg' | first %}
{% if prototype %}
![Physical eight-legged walking robot prototype]({{ media_root | append: 'prototype.jpg' | relative_url }})
{% endif %}
{% assign assembly = site.static_files | where: 'path', '/assets/projects/walking-robot/cad-assembly.png' | first %}
{% if assembly %}
![Final CAD assembly]({{ media_root | append: 'cad-assembly.png' | relative_url }})
{% endif %}
{% assign drawing = site.static_files | where: 'path', '/assets/projects/walking-robot/cad-drawing.png' | first %}
{% if drawing %}
![Annotated final design drawing sheet]({{ media_root | append: 'cad-drawing.png' | relative_url }})
{% endif %}

## Results
- Validated repeatability, tolerance stack-up and failure modes, and wrote the test plans.
- Iterated on the gait based on testing.
- Wrote a demo write-up covering setup, calibration and common failure modes.

## Demonstrations

{% assign demo_names = 'demo-01.mp4,demo-02.mp4' | split: ',' %}
{% for demo in demo_names %}
{% assign demo_path = media_root | append: demo %}
{% assign demo_file = site.static_files | where: 'path', demo_path | first %}
{% if demo_file %}
<video controls playsinline preload="metadata" style="max-width: 100%; height: auto;">
  <source src="{{ demo_path | relative_url }}" type="video/mp4">
  <a href="{{ demo_path | relative_url }}">Download demonstration video</a>
</video>
{% endif %}
{% endfor %}

The prototype documentation is qualitative; walking speed, payload, endurance and measured efficiency are not reported here.

## Potential next iteration

- Quantify gait repeatability, walking speed, current draw and runtime.
- Improve wiring retention and access to electronics for troubleshooting.
- Measure gear backlash and linkage clearances before refining the mechanical design.

