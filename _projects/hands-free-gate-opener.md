---
title: Hands-Free Parking Gate Opener
summary: A GPS-triggered box in my car that opens my apartment parking gate automatically.
date: 2026-12-01
dates: December 2026
status: Working prototype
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

**Concept.** A small standalone box powered from the car's USB port, with three boards:

- an **ESP32** (30-pin DevKit) running the logic,
- a **NEO-6M GPS** (GY-GPS6MV2) for position and speed,
- a **CC1101 radio** (blue V2.0 board) that sends the same 300 MHz code as my clicker.

Parts cost about $20 to $40, and I already owned the ESP32.

**Key decisions.**

- **DIY box over HomeLink or a spare remote.** Much cheaper, and it can be fully automatic. A spare Linear 308911 visor remote, pressed by the ESP32 through a PC817 optocoupler, stayed in reserve as a fallback in case the CC1101 couldn't open the gate.
- **Generate the signal with a CC1101 instead of pressing a remote.** The clicker uses simple on-off keying: 10 bits, where a 0 is a short pulse and a long gap, a 1 is the reverse, with about a 21 ms pause between repeats. Because it's a fixed code, the CC1101 can send the same pattern. It can also listen, so I recorded my real clicker and confirmed the bit order before the box ever transmitted.
- **GPS geofence in the box, not a phone app.** No iPhone, app or cell signal needed. The box makes its own Wi-Fi network (GateBox) with a status page, an Open gate button and an Auto open switch, so the phone is only an optional manual button.
- **ESPHome firmware.** Built-in CC1101 driver, GPS support, the web page and over-the-air updates, all from one YAML file. Secrets (the DIP code, passwords and the gate coordinates) live in a separate `secrets.yaml` that never goes into git.

Since Dec 16 the GateBox page is my own phone-first home screen, built into the firmware so it needs no internet. It shows what the next open is waiting for, a big **Hold to open gate** button (held for 1 second so a pocket tap can't open the gate), the Auto open switch, distances, speed and satellites. An **Engineering** button opens the dashboard described below.

![GateBox home page on a phone (left) and the engineering dashboard in phone layout (right), both from the simulator with made-up numbers](/assets/projects/hands-free-gate-opener/gatebox-phone.jpg)

**The trigger logic.**

- *Arriving:* after the car has been more than 150 m away, open once while driving under 40 km/h within 60 m of either of two entry points (I approach from the north and from the south). If the car is heading for the gate, it opens earlier: about 15 seconds out at the current speed, up to 130 m away and under 70 km/h, so the gate is already open when I get there.
- *Drove past:* for 10 minutes after an arrival open, if the car drives away from the gate instead of in, arrival re-arms, so the U-turn back opens it again.
- *Leaving:* open once the car is driving inside a 40 m circle around an exit point just inside the gate, if the trip started at home (the first GPS fix was near the gate, or the car sat parked there for 2 minutes). "Driving" means above 4 km/h in 2 of the last 16 seconds and at least 10 m from where the car sat still, which GPS drift while parked never does, so the exit circle can cover my parking spot.
- *After a power cut:* near home the box can't tell coming from going, so it arms both directions and whichever circle the car reaches first wins. Driving through the exit circle cancels the arrival side, so it doesn't open again outside.
- *Safety:* it never transmits without a GPS fix, each trigger fires once and has to re-arm, and the Auto open switch turns everything off (for valet or lending out the car).
- *Extra presses:* every auto open is a burst of 3 presses, 0.8 s apart and finished within 5 s, because a single press can be missed. Pressing while the gate is already opening doesn't stop it (I checked with the clicker), so the extras are safe.

**Electronics.** Twelve female-to-female jumpers straight onto the header pins. The CC1101 runs on SPI (SCK 18, MISO 19, MOSI 23, CSN 5), with GDO0 on GPIO4 to transmit and GDO2 on GPIO16 to record the clicker, and it gets 3.3 V only. The GPS sends position on GPIO26 and takes 5 V from VIN, since this DevKit has a single 3V3 pin and the GPS board has its own regulator.

![Jumper wiring for my actual boards: 30-pin ESP32 DevKit, blue CC1101 V2.0 and GY-GPS6MV2](/assets/projects/hands-free-gate-opener/wiring-real.png)

Before I had the parts, I also drew the design in Fritzing (breadboard and schematic views, with custom parts I didn't have in the library).

![Fritzing breadboard view](/assets/projects/hands-free-gate-opener/fritzing-breadboard.png)

![Fritzing schematic view](/assets/projects/hands-free-gate-opener/fritzing-schematic.png)

**Bring-up tools.** A listen-only bring-up firmware checks the radio and GPS without ever transmitting, and a double-click *Gate Monitor* window turns the ESP32's USB log into plain English: whether the radio answers, GPS fix and satellites, and each captured radio burst judged as clicker or noise, with a check against the code in `secrets.yaml` so the code itself never has to be read out.

**Gate Map editor.** Typing coordinates into a config file and reflashing got old fast, so I added a small map app that runs on my PC (double-click *Gate Map*). It shows a satellite map with draggable pins for both entries and the exit, the open, arm and exit circles, and sliders for each distance and the max speed. **Save** writes the settings (with a backup every time), and **Update the box** reflashes the ESP32 over USB or over the GateBox Wi-Fi. When the PC is on GateBox it can also show the car's live position as a dot on the map, and the map can be saved for offline use, since GateBox has no internet. The app itself uses only Python's standard library and a bundled copy of Leaflet.

![Gate Map editor with demo points (not my real gate): entry and exit pins, their circles, and the distance sliders](/assets/projects/hands-free-gate-opener/gate-map.jpg)

![Live view: the car's position from the box as a blue dot, with its status and distances (demo points)](/assets/projects/hands-free-gate-opener/gate-map-live.jpg)

![Street map view after Update the box finished over USB (demo points)](/assets/projects/hands-free-gate-opener/gate-map-update.jpg)

**Reliability update.** After the first drives I tightened the logic so a wrong open, or a missed one, is much harder:

- The GPS is now read every second. ESPHome's default was every 20 s, which at 30 km/h is about 170 m, enough to skip right over a 60 m circle.
- Nothing opens with fewer than 4 satellites or a poor fix (HDOP 8 or more), and any jump faster than 250 km/h is thrown out as a glitch.
- Arrival arms only after 5 good seconds in a row beyond the arm distance, and both directions need the car to be driving, so a parked car never opens the gate.
- It never auto-opens twice within 90 s, and that timer is kept in flash so a quick power cycle can't reset it.
- The box keeps its last 20 events in flash: every open, every miss with its reason (too fast, not armed, weak GPS, or "missed exit" and "missed arrival" with the closest the car got to the point), and how long the GPS took to lock after power-on. The GateBox page shows the last event and the GPS fix time, and Gate Map has a **Drive log** that plots each open and miss on the map so I can tune the circles from real drives.
- For faster mornings, the box saves where the car is parked and sends that position to the GPS at the next power-on (u-blox `UBX-AID-INI` over the RX wire), so it starts searching near the right satellites.
- The GPS is set to its car (automotive) mode, and the box sends the gate code 25 times, about one second like holding the clicker, instead of 10.

![Gate Map Drive log: opens in green and misses in red, each with time, distance, speed and satellites (demo events and points)](/assets/projects/hands-free-gate-opener/gate-map-drive-log.jpg)

**Engineering dashboard.** To debug the logic from the driver's seat, the box also serves an engineering dashboard at `192.168.4.1/#eng`. It shows the decision engine live, with every check in the arrival and exit guard chains and which one is blocking an open, plus a geofence map in metres from the gate (never coordinates), a GPS sky plot with the raw NMEA text, and radio and ESP32 health. It can record the last hour and replay it later. A PC simulator runs the same page against a scripted drive through a Python port of the gate logic, with a self-test that checks both opens happen and a GPS glitch is ignored.

It has since gained a HUD look, with a boot sequence, a radar sweep and a TRANSMITTING flash when the radio sends. A second launcher, *GateBox USB Dashboard*, serves the same live view on my PC over the USB cable, view-only and without joining the GateBox Wi-Fi.

![Engineering dashboard with the HUD look, from the simulator (made-up location): system health, the decision engine's guard chains and the geofence map](/assets/projects/hands-free-gate-opener/dashboard-hud.jpg)

**CAD.** A parametric OpenSCAD enclosure, about 81 × 65 × 34 mm, printed in two parts in PETG or ASA because PLA softens in a parked car. The ESP32 sits on end ledges with room underneath for the Dupont plugs, the radio and GPS share a back bay, and the GPS patch antenna sits in a pocket under the lid facing up. Board sizes are variables at the top of the file. Version 1 was sized for a 38-pin board before I knew which ESP32 I had, which is why the permanent build below has a new case.

![OpenSCAD render of the two-part enclosure: base and lid](/assets/projects/hands-free-gate-opener/enclosure-render.png)

**Permanent build (designed, not yet built).** Jumper wires loosen with vibration and heat in a car, so the permanent version solders the circuit onto a carrier board. I compared three options: a soldered perfboard, a custom PCB, and leaving the jumpers in a box. I chose perfboard because I only need one unit, it's the cheapest, and it's ready in a day or two instead of two to three weeks for a PCB order with a 5-board minimum.

- **Compact carrier.** All eight CC1101 signals sit on one pin row of the ESP32 and all four GPS signals on the other, so the radio and GPS can sit right behind the pins they use. That fits everything on a 23 × 24 hole carrier (58.4 × 61 mm) cut from a 7 × 9 cm protoboard, with 12 short wires and every module in female-header sockets so it can still be swapped out. The circuit is unchanged, so the firmware is too.
- **Snap-on case v2.3.** 66 × 68 × 34 mm with no screws. The lid's pegs clamp the modules down, four bumps on the lid click into grooves in the walls, the SMA antenna exits through a slot in the back wall, and the GPS patch sits under the lid facing the sky. A small window in the lid shows the GPS board's blue LED, so I can see it has a fix without opening the case.
- **CAD assembly and fit check.** The whole box (case, carrier, sockets and all three modules) is modeled as a STEP assembly I can open in Fusion 360. The fit check found no interference: the USB plug clears its opening by 1.25 mm and the SMA its slot by 0.43 mm. It also caught two layout errors before I soldered anything: the CC1101's SMA connector sits about 2.5 mm off its header center, and the GPS socket belonged one row over. Both are fixed in layout v2.2.
- **Custom PCB as a backup.** I also had the same layout drawn as a two-layer KiCad board that drops into the same case. It passes the design rule check and the Gerbers are ready, at an estimated $7 to $15 for 5 boards including shipping and tariff. I haven't ordered it.

![Solder map for the compact perfboard carrier: top and bottom views and the 12-wire table](/assets/projects/hands-free-gate-opener/perfboard-layout.png)

![Exploded view of the CAD assembly: lid with pegs, ESP32, CC1101 and GPS above the perfboard carrier and the snap-on case](/assets/projects/hands-free-gate-opener/cad-exploded.png)

![KiCad render of the alternative custom PCB (not ordered)](/assets/projects/hands-free-gate-opener/pcb-render.png)

**How I used AI.** I worked through this project with Claude. It identified my remote's model and specs from photos, compared options (HomeLink, spare remotes, a phone-triggered clicker, a DIY box), helped design the GPS trigger logic, researched parts, drew the wiring for my actual boards, generated the OpenSCAD cases, the Fritzing file (including custom parts), the perfboard solder map and the KiCad PCB, wrote and debugged the ESPHome firmware and the bring-up monitor, built the Gate Map editor and its drive log, hardened the trigger logic after each miss, built the phone home page, the engineering dashboard and its simulator, built the STEP assembly and fit check, and wrote the build documentation. I made the calls on cost, standalone operation, where the box lives in the car and how big the circles should be, and I did the wiring, flashing and every test at the gate.

## Results

It works. On December 13, 2026 the box opened the gate hands-free on a test drive, both coming in and going out.

**What worked:**

- **Capturing the clicker.** With the CC1101 listening, I recorded my real clicker. Its pulses came in at about 490 µs short and 1470 µs long, close to the 500/1500 µs I designed for, and the pattern decoded to my DIP switch setting with switch 1 sent first and ON = 1. That confirmed both assumptions in the firmware before the box sent anything.
- **The gate test.** The box opened the gate from the Open gate button on its GateBox page.
- **A 433 MHz board at 300 MHz.** My CC1101 board is marked 433M, so I expected weak range at 300 MHz and had a 315 MHz board in mind as a backup. The range turned out to be fine.
- **Hands-free.** On the test drive the GPS triggers opened the gate on arrival and on exit, with the box's status ("Ready: will open on arrival", "Opened on exit") shown live on the GateBox page.

**What failed and how I fixed it:**

- **Couldn't flash the ESP32.** Every micro-USB cable I had was charge-only. A real data cable plus the CP210x USB driver fixed it.
- **One 3V3 pin.** The 30-pin DevKit has a single 3V3 pin, so instead of splicing two power wires I moved the GPS to VIN.
- **Logging in from my iPhone.** The iPhone's Wi-Fi sign-in popup can't show a page login box, so I dropped the page login (the WPA2 Wi-Fi password already keeps strangers out) and open the GateBox page in Safari.
- **Tuning by reflashing.** Every distance change meant editing coordinates and numbers by hand and reflashing. The Gate Map editor replaced that with dragging pins and one button.
- **The first real miss (Dec 14).** One night the exit didn't fire, and neither did the arrival after a power cut. The exit needed 2 seconds in a row above 6 km/h inside a 25 m circle, which the short, slow pull-out from my spot rarely reached, and the HDOP limit of 5 blocked opens right after leaving covered parking. After a power cut, the box only armed the leaving side near home. I replaced the speed rule with the "driving" rule, grew the exit circle to 40 m, raised the HDOP limit to 8, made power-on near home arm both ways, and added "missed exit" and "missed arrival" entries to the log so the next miss explains itself.
- **Gate opened too late (Dec 16 road test).** Coming in from the south, the gate was still opening when I got there, so the Tesla drove past it, and the U-turn back didn't reopen it. The log showed why: I was doing 57 km/h, so the arrival speed limit held the open back until 15 m out, and at 35 km/h the 60 m circle was only about 6 seconds of warning. I added the 15-second lead while heading for the gate, the 10-minute re-arm after a drive-past, and extra presses, and raised the arrival limit to 40 km/h.
- **The Auto open switch did nothing.** While working on the Dec 16 fixes I found the logic never actually read the switch. Now off means no auto opens, and the log records each skipped pass.
- **Too much time on air.** My first version of the extra presses was 5 presses 4 s apart, about 21 s of transmitting. That's longer than FCC Part 15.231(a)(2) allows a manually started transmitter, which has to stop within 5 seconds of release. I cut it to a 3-press burst that finishes within 5 s.
- **Events logged on the wrong day.** On the Dec 17 drive the GPS reported a date six days old, so the log showed the drive as Dec 11. The box now ignores any GPS date earlier than the firmware's build date.
- **GPS read too slowly.** ESPHome was only reading the GPS every 20 s, long enough at 30 km/h to drive straight through a 60 m circle between readings. I set it to read every second and added the satellite, HDOP and glitch checks above.
- **GPS drift while parked.** With an exit circle that covers my parking spot, a parked car's GPS drift could look like movement and open the gate. Both directions now need the car to be driving, which drift never matches.

On Dec 16 it worked from the glovebox both ways, and I picked the center console as the box's permanent spot. It still runs on jumper wires. The permanent carrier and case are designed but not yet soldered or printed.

## Next time

- **Finish the permanent build.** Solder the compact carrier, print the snap-on case and test it in the car. Next time I'd pin down the exact boards and measure them before starting any CAD. The first case was sized for a 38-pin board before I knew which ESP32 I had.
- **Cold starts.** Satellite orbit data goes stale after about 4 hours, so even with a backup cell the GPS needs around 27 s after a night off. The box now turns on the GPS's AssistNow Autonomous orbit prediction and has a quick-leave rule for the first 90 s after power-on. Next is a CR2032 backup-cell mod to keep the GPS memory alive overnight, then an external antenna if mornings are still slow.

{% comment %}
PHOTO SHOT LIST (save to /assets/projects/hands-free-gate-opener/)

Already added and embedded above:
- clicker.jpg, wiring-real.png, fritzing-breadboard.png, fritzing-schematic.png,
  gate-map.jpg, gate-map-live.jpg, gate-map-update.jpg, gate-map-drive-log.jpg (all demo points in Denver), gatebox-phone.jpg, dashboard-hud.jpg (simulator),
  enclosure-render.png, perfboard-layout.png, cad-exploded.png, pcb-render.png

Still to take (never show DIP switches, coordinates, passwords or the bit pattern):
- cover.jpg              Box in the car with the gate in view (then set cover: in front matter)
- breadboard.jpg         The jumper-wired prototype on the bench
- gate-monitor.png       Gate Monitor window showing a GPS fix (crop out lat/lon)
- carrier-soldered.jpg   The soldered perfboard carrier with modules in their sockets
- assembled.jpg          Carrier in the printed snap-on case
- drive-through.mp4      Dash view of the gate opening as you pull up (good for video:)
{% endcomment %}
