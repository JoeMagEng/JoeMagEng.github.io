---
title: Hands-Free Parking Gate Opener
summary: A GPS-triggered box in my car that opens my apartment parking gate automatically.
date: 2026-12-01
dates: December 2026
status: In progress
tags: [ESP32, RF, GPS, CAD, AI]
cover:            # Add /assets/projects/hands-free-gate-opener/cover.jpg once it exists
repo:
video:
cad:
figure: hands-free-gate-opener
layout: project
---

## Problem

My apartment's parking gate opens with a Linear MultiCode clicker (model 3089): 300 MHz, a 10-position DIP switch fixed code, and a 9 V battery. I go in and out through the same gate, so I was clicking it every time I arrived and every time I left.

![My Linear MultiCode clicker opened up (DIP switches blurred) and its model label](/assets/projects/hands-free-gate-opener/clicker.jpg)

The official fix for my car is a HomeLink module at roughly $300. I wanted something cheaper that didn't touch the gate and took zero effort: the gate should just open as I pull up, in both directions, with no tap and no phone.

## Build

**Concept.** A small standalone box powered from the car's USB port, with three boards inside:

- an **ESP32** running the logic,
- a **NEO-6M GPS** (GY-NEO6MV2) for position and speed,
- a **CC1101 radio** that sends the same 300 MHz code as my clicker.

Target parts cost is about $20 to $40, and I already owned the ESP32.

**Key decisions.**

- **DIY box over HomeLink or a spare remote.** Much cheaper, and it can be fully automatic. A spare remote is kept as a fallback (see below).
- **Generate the signal with a CC1101 instead of pressing a remote.** The clicker uses simple on-off keying: 10 bits, where a 0 is 0.5 ms on and 1.5 ms off, a 1 is the reverse, with about a 21 ms gap between repeats. Because it's a fixed code, the CC1101 can send the same pattern. It can also listen, so I can record my real clicker and confirm the bit order before the box ever transmits.
- **A 25 cm straight wire antenna.** A quarter wavelength at 300 MHz. The springy antennas that ship with most CC1101 boards are cut for 433 MHz.
- **GPS geofence in the box, not a phone app.** No iPhone, app or cell signal needed. An iPhone Shortcut hitting the box's own Wi-Fi web page is only an optional manual button.
- **Two triggers.** *Arriving:* fire once within 50 m of a gate point, under 30 km/h, but only after being more than 300 m away. *Leaving:* fire once within 15 m of an exit point just inside the gate, but only if the trip started at home. My spot is covered, so the first GPS fix usually comes on the open-air driveway, which still counts as home.
- **Safety rules.** It never transmits without a GPS fix, each trigger fires once and must re-arm, and an Auto open switch on the web page turns it off (for lending the car out).
- **ESPHome firmware.** Built-in CC1101 driver, GPS support, a setup Wi-Fi network, a web page with an Open gate button, and over-the-air updates, all from one YAML file.
- **Fallback.** If the CC1101 can't open the gate, the ESP32 presses the button of a $16 Linear 308911 visor remote through a PC817 optocoupler, keeping the GPS logic the same.

**Electronics.** Twelve jumper wires, everything on 3.3 V from the ESP32's regulator. The CC1101 runs on SPI (SCK 18, MISO 19, MOSI 23, CSN 5) with GDO0 on GPIO4 for transmit and GDO2 on GPIO16 for recording the clicker. The GPS TX goes to GPIO26. I drew the wiring as a diagram and as a Fritzing sketch with breadboard and schematic views, with custom parts for the ESP32 DevKitC, CC1101 and NEO-6M.

![Wiring diagram: CC1101 radio and NEO-6M GPS connected to the ESP32 DevKit](/assets/projects/hands-free-gate-opener/wiring-diagram.png)

![Fritzing breadboard view](/assets/projects/hands-free-gate-opener/fritzing-breadboard.png)

![Fritzing schematic view](/assets/projects/hands-free-gate-opener/fritzing-schematic.png)

**CAD.** A parametric OpenSCAD enclosure, about 81 × 65 × 34 mm, printed in two parts in PETG or ASA because PLA softens in a parked car. The ESP32 sits on end ledges with 22 mm of room underneath for the Dupont plugs, the USB port lines up with an end-wall cutout, the radio and GPS boards share a back bay, the antenna exits through a 7 mm hole, and the GPS patch sits in a pocket under the lid facing up. Four M3 screws hold the lid, and two slots take zip ties for mounting in the glovebox or armrest bin. Board sizes are variables at the top of the file so I can match them to my calipers before printing.

![OpenSCAD render of the two-part enclosure: base and lid](/assets/projects/hands-free-gate-opener/enclosure-render.png)

**How I used AI.** I worked through this project with Claude. It identified my remote's model and specs from photos, compared options (HomeLink, spare remotes, a phone-triggered clicker, a DIY box), helped design the GPS trigger logic, researched parts and prices, worked out the wiring, generated the OpenSCAD enclosure and the Fritzing file (including the custom parts), and wrote the build documentation and testing plan. I made the calls on cost, standalone operation and where the box lives in the car.

## Results

The design, firmware config, wiring and enclosure v1 are done. Parts are being ordered now, and the build and gate test are still pending. The plan is a four-stage test: bench check, capture my real clicker to confirm the code, a breadboard test at the gate, then installing it in the car and tuning the trigger distances. I'm printing the case only after the breadboard opens the gate.

{% comment %}
Fill in after the build and gate test:
**What worked:**
**What failed and how I fixed it:**
{% endcomment %}

{% comment %}
## Next time
To fill in after the build and gate test.

(Links come from repo/video/cad in the front matter.)
{% endcomment %}

{% comment %}
PHOTO SHOT LIST (save to /assets/projects/hands-free-gate-opener/)

Already added and embedded above:
- clicker.jpg            Opened clicker (DIP switches blurred) beside its model label
- wiring-diagram.png     from enclosure/wiring.png
- fritzing-breadboard.png
- fritzing-schematic.png
- enclosure-render.png   OpenSCAD preview of base and lid

To take as you build:
- cover.jpg              Finished box in the glovebox or armrest with the gate in view (front matter image)
- parts-layout.jpg       ESP32, CC1101, GPS module, patch antenna and antenna wire laid out on the bench
- breadboard.jpg         The bench prototype wired with jumpers and the 25 cm antenna
- clicker-capture.png    Screenshot of the ESPHome log showing the captured clicker timings (hide the bit pattern if it reveals the code)
- gate-test.jpg          Breadboard test at the gate (or gate-test.mp4 as a short clip)
- print-in-progress.jpg  The case printing
- assembled-open.jpg     Boards installed in the printed base, lid off
- assembled-closed.jpg   Closed box with antenna wire out
- web-page.png           Phone screenshot of the GateBox page with Open gate and Auto open
- drive-through.mp4      Dash view of the gate opening as you pull up (good candidate for the Video link)
{% endcomment %}
