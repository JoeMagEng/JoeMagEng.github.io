---
title: Mechanical Walking Robot
summary: An eight-legged walking robot built on Jansen linkages for my senior design project at Stony Brook.
date: 2024-05-01
dates: Fall 2023 – Spring 2024 · Senior Design, Stony Brook University
tags: [Jansen linkages, Arduino, NEMA 17, A4988, PCB design]
cover: /assets/projects/walking-robot/cover.jpg
repo:
video:
cad:
figure: walking-robot
layout: project
---

## Problem
For senior design, our four-person team set out to build a robot that walks using a purely mechanical leg linkage
rather than a joint motor for every leg. We used four sets of Jansen linkages, which makes eight legs,
so a single rotating input per set turns into a smooth walking motion. Our motivating application was construction-site hazard patrol; uneven terrain, weather resistance and a stable one-meter walk were design objectives, not certified capabilities.

{% assign media_root = '/assets/projects/walking-robot/' %}

## Demo

<video controls loop muted playsinline preload="metadata" width="720" height="720" poster="{{ media_root | append: 'demo-01-poster.jpg' | relative_url }}" style="display: block; max-width: 480px; height: auto; aspect-ratio: 1 / 1; margin: 20px auto;" aria-label="The eight-legged robot walking toward the camera across a tile floor">
  <source src="{{ media_root | append: 'demo-01.mp4' | relative_url }}" type="video/mp4">
  <a href="{{ media_root | append: 'demo-01.mp4' | relative_url }}">Download the walking video</a>
</video>

The finished prototype walking across a tile floor. Walking speed, payload, endurance and efficiency weren't measured.

## Build
- **Mechanism:** four sets of Jansen linkages (eight legs), designed with attention to tolerance stack-up
  so the gait stays repeatable.
- **Electronics:** I developed the motor-driver electronics, progressing from breadboard prototypes to a soldered perfboard assembly.
- **Control:** an Arduino drives NEMA 17 stepper motors through A4988 drivers, with step/direction driver interfaces. I worked on motor bring-up and gait tuning; measured efficiency is not available.

## Prototype and CAD documentation

The physical prototype uses a central electronics enclosure with geared linkage assemblies mounted on either side. The final CAD assembly and drawing sheet document the mounting hubs, front and rear shafts, gears, couplers, stepper motors, A4988 motor drivers, Arduino Nano (as labeled in the CAD drawing), and front ultrasonic sensor. The prototype photographed here carries a full-size Arduino Uno-style board instead of the Nano.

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

![Top view of the open enclosure: motor drivers on a perfboard at left, two stepper motors in the middle, the Arduino and front ultrasonic sensor at right, with a gear train and legs on each side]({{ media_root | append: 'electronics-top-view.jpg' | relative_url }})

## Electronics development and controls

- **Single-motor bench prototype:** Arduino Uno, A4988 module and a NEMA 17 stepper with a paper shaft marker.
- **Dual-motor breadboard:** Arduino Uno R3 and two A4988 driver modules with heatsinks and local electrolytic capacitors.
- **Soldered prototype:** two driver modules on a wired perfboard with headers, capacitors and barrel-jack power input. This is a hand-wired prototype, not evidence of a fabricated custom PCB.
- **Power:** the senior design poster specifies a 6800 mAh, 12 V LiPo motor supply and a separate 9 V Arduino supply.
- **Mechanical fabrication:** the poster describes PLA printed linkages, gear train, support frame and enclosure; 8 mm shafts, bearings and rubber feet. A TPU enclosure cover was described for protection; weather resistance was not verified.

### Autonomous behavior

The poster documents a front ultrasonic sensor, warning LED, and obstacle-response logic: advance when clear, slow on detection, stop and reverse when closer, turn after backing away, then resume forward travel when clear. This is the documented control sequence; the original firmware and thresholds are not available here.

### Remote-control experiment (incomplete)

A PS4 Bluetooth controller was investigated using an Arduino Uno and USB host/Bluetooth library. The Arduino IDE screenshot shows successful USB initialization and a PS4 Bluetooth library startup message. These messages establish initialization only, not controller pairing or successful motion commands. Remote control never became operational in this project and is not a delivered feature.

{% assign development_images = 'motor-bench.jpg,dual-driver-breadboard.jpg,driver-perfboard.jpg,ps4-library-test.jpg,senior-design-poster.jpg' | split: ',' %}
{% assign development_captions = 'Single motor bench prototype,Dual A4988 breadboard,Soldered driver perfboard,PS4 library initialization experiment,Senior design team poster' | split: ',' %}
{% for photo in development_images %}
{% assign photo_path = media_root | append: photo %}
{% assign photo_file = site.static_files | where: 'path', photo_path | first %}
{% if photo_file %}
![{{ development_captions[forloop.index0] }}]({{ photo_path | relative_url }})
{% endif %}
{% endfor %}

## Results
- Validated repeatability, tolerance stack-up and failure modes, and wrote the test plans.
- Iterated on the gait based on testing.
- Wrote a demo write-up covering setup, calibration and common failure modes.

## Potential next iteration

- Revisit manual control as a separate milestone: confirm controller pairing and input events, then implement a fail-safe stop on lost communication before integrating motor commands.
- Quantify gait repeatability, walking speed, current draw and runtime.
- Improve wiring retention and access to electronics for troubleshooting.
- Measure gear backlash and linkage clearances before refining the mechanical design.

