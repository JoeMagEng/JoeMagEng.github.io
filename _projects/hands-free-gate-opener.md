---
title: Hands-Free Parking Gate Opener
summary: A GPS-triggered box in my car that opens my apartment parking gate automatically.
date: 2026-12-01
dates: December 2026
status: Working prototype
tags: [ESP32, RF, GPS, CAD, AI]
cover: /assets/projects/hands-free-gate-opener/cover.jpg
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

**Concept.** A small standalone box in the center console, powered from the car's USB port, with three boards:

- an **ESP32** (30-pin DevKit) running the logic,
- a **NEO-6M GPS** (GY-GPS6MV2) for position and speed,
- a **CC1101 radio** (blue V2.0 board) that sends the same 300 MHz code as my clicker.

Parts cost about $20 to $40, and I already owned the ESP32.

**Key decisions.**

- **DIY box over HomeLink or a spare remote.** Much cheaper, and it can be fully automatic.
- **Generate the signal with a CC1101 instead of pressing a remote.** The clicker uses simple on-off keying: 10 bits, where a 0 is a short pulse and a long gap and a 1 is the reverse. Because it's a fixed code, the CC1101 can send the same pattern. It can also listen, so I recorded my real clicker and confirmed the bit order before the box ever transmitted.
- **GPS geofence in the box, not a phone app.** No iPhone, app or cell signal needed. The box makes its own Wi-Fi network (GateBox) for its pages, so the phone is only an optional manual button.
- **ESPHome firmware.** CC1101 driver, GPS support, web pages and over-the-air updates from one YAML file. Secrets (the DIP code, passwords and the gate coordinates) live in a separate `secrets.yaml` that never goes into git.

**How it decides.** The GPS is read every second, and the box opens the gate in these cases:

- *Arriving:* after the car has been more than 150 m away, it opens while driving under 40 km/h within 60 m of either of two entry points (I approach from the north and from the south). If the car is heading for the gate, it opens earlier, about 15 seconds out at the current speed (up to 130 m and under 70 km/h), so the gate is already open when I get there.
- *Drove past:* for 10 minutes after an arrival open, if the car drives away instead of in, arrival re-arms so the U-turn back opens it again.
- *Leaving:* it opens once the car is driving inside a 40 m circle around an exit point just inside the gate, if the trip started at home. "Driving" means above 4 km/h in 2 of the last 16 seconds and at least 10 m from where the car sat still, which GPS drift while parked never does.
- *After a power cut:* near home it can't tell coming from going, so it arms both directions and whichever circle the car reaches first wins.

Guards keep it from opening by mistake: no open with fewer than 4 satellites or an HDOP of 8 or more, jumps faster than 250 km/h are thrown out, a parked car never opens the gate, there's a 90 s cooldown kept in flash, and the Auto open switch turns it all off. Each open is a burst of 3 presses, 0.8 s apart and done within 5 s, which keeps it inside the FCC Part 15.231 limit and covers a missed press. The box keeps its last 20 events in flash, including every miss with its reason.

**Electronics.** Twelve wires from the ESP32 to the two modules. The CC1101 runs on SPI (SCK 18, MISO 19, MOSI 23, CSN 5), with GDO0 on GPIO4 to transmit and GDO2 on GPIO16 to record the clicker, and it gets 3.3 V only. The GPS sends position on GPIO26, takes commands on GPIO27 and runs from VIN, since this DevKit has a single 3V3 pin.

![Wiring for my actual boards: 30-pin ESP32 DevKit, blue CC1101 V2.0 and GY-GPS6MV2](/assets/projects/hands-free-gate-opener/wiring-real.png)

**Permanent build.** Jumper wires loosen with vibration and heat in a car, so the permanent version moves the same circuit onto a soldered carrier in a printed case. I picked perfboard over a custom PCB because I only need one unit, it's the cheapest, and it's ready in a day or two.

- **Compact carrier.** All eight CC1101 signals sit on one pin row of the ESP32 and all four GPS signals on the other, so each module sits right behind the pins it uses. Everything fits on a 23 × 24 hole carrier (58.4 × 61 mm) with 12 short wires, and every module plugs into female-header sockets so it can be swapped.
- **Snap-on case.** 66 × 68 × 34 mm with no screws. Pegs on the lid clamp the modules down, bumps on the lid click into grooves in the walls, the SMA antenna exits through a slot in the back wall, the GPS patch sits under the lid facing the sky, and a small window shows the GPS fix LED.
- **CAD assembly and fit check.** The whole box (case, carrier, sockets and all three modules) is modeled as a STEP assembly I can open in Fusion 360. The fit check found no interference: the USB plug clears its opening by 1.25 mm and the SMA its slot by 0.43 mm. It also caught two layout errors before I soldered anything: the CC1101's SMA sits about 2.5 mm off its header center, and the GPS socket belonged one row over.

![CAD assembly of the permanent build with a see-through case: ESP32, CC1101 and GPS on the perfboard carrier](/assets/projects/hands-free-gate-opener/cad-assembled.png)

![Exploded view: lid with clamping pegs, the three modules, the carrier and the snap-on case](/assets/projects/hands-free-gate-opener/cad-exploded.png)

![Section through the USB opening, showing the ESP32 on its sockets and the lid pegs clamping it](/assets/projects/hands-free-gate-opener/cad-section-usb.png)

![Solder map for the compact perfboard carrier: top and bottom views and the 12-wire table](/assets/projects/hands-free-gate-opener/perfboard-layout.png)

I also had the same layout drawn as a two-layer KiCad board that drops into the same case, in case I ever build more than one. It passes the design rule check and the Gerbers are ready, but I haven't ordered it.

![KiCad render of the alternative custom PCB (not ordered)](/assets/projects/hands-free-gate-opener/pcb-render.png)

**Software around the box.**

- **GateBox home page.** A phone-first page served by the box itself, with no internet needed: what the next open is waiting for, a **Hold to open gate** button (held 1 s so a pocket tap can't open it), the Auto open switch, distances, speed and satellites.
- **Engineering dashboard** at `192.168.4.1/#eng`. It shows the decision engine live, with every check in the arrival and exit guard chains and which one is blocking an open, plus a geofence map in metres from the gate (never coordinates), a GPS sky plot with raw NMEA, and radio and ESP32 health. It records the last hour for replay. The same live view also runs on my PC over the USB cable, and a PC simulator runs it against a scripted drive through a Python port of the gate logic, with a self-test.
- **Gate Map.** A PC app with a satellite map where I drag the entry and exit pins and the circle sizes, then press **Update the box** to reflash over USB or Wi-Fi. Its **Drive log** plots every open and miss from the box's event log, so I tune the circles from real drives.
- **Gate Monitor.** A bring-up window that turns the ESP32's USB log into plain English, including whether a captured radio burst matches the clicker, without ever showing the code.

![GateBox home page on a phone (left) and the engineering dashboard in phone layout (right), from the simulator with made-up numbers](/assets/projects/hands-free-gate-opener/gatebox-phone.jpg)

![Engineering dashboard from the simulator (made-up location): system health, the decision engine's guard chains and the geofence map](/assets/projects/hands-free-gate-opener/dashboard-hud.jpg)

![Gate Map with its Drive log: opens in green and misses in red, each with time, distance, speed and satellites (demo events and points)](/assets/projects/hands-free-gate-opener/gate-map-drive-log.jpg)

**How I used AI.** I worked through this project with Claude. It identified my remote's model and specs from photos, compared options, helped design the GPS trigger logic, researched parts, drew the wiring for my actual boards, wrote and debugged the ESPHome firmware, built the Gate Map, the GateBox page, the engineering dashboard and its simulator, generated the perfboard solder map, the CAD assembly and fit check and the KiCad PCB, dug through the drive logs after each miss, and wrote the build documentation. I made the calls on cost, standalone operation, where the box lives in the car and how big the circles should be, and I did the wiring, flashing and every test at the gate.

## Results

It works. On December 13, 2026 the box opened the gate hands-free on a test drive, both coming in and going out, and it has handled most of my daily drives since. Each miss below led to a fix.

**What worked:**

- **Capturing the clicker.** I recorded my real clicker with the CC1101. Its pulses came in at about 490 µs short and 1470 µs long, close to the 500/1500 µs I designed for, and the pattern decoded to my DIP switch setting with switch 1 sent first and ON = 1, confirming both assumptions before the box sent anything.
- **A 433 MHz board at 300 MHz.** My CC1101 board is marked 433M, so I expected weak range at 300 MHz. The range turned out to be fine.
- **Opening early.** On the Dec 17 drive the gate opened about 125 m out at 47 km/h, so it was open by the time I reached it.

**What failed and how I fixed it:**

- **Couldn't flash the ESP32.** Every micro-USB cable I had was charge-only. A real data cable and the CP210x driver fixed it.
- **GPS read too slowly.** ESPHome read the GPS every 20 s, long enough at 30 km/h to drive straight through a 60 m circle. Now it reads every second.
- **The exit didn't fire (Dec 14).** The old rule needed 2 seconds in a row above 6 km/h inside 25 m, which my short, slow pull-out rarely reached, and an HDOP limit of 5 blocked opens right after leaving covered parking. I replaced it with the "driving" rule, a 40 m exit circle and an HDOP limit of 8, and made power-on near home arm both ways.
- **Opened too late (Dec 16).** Coming in from the south at 57 km/h, the speed limit held the open back until 15 m out, so I drove past the gate, and the U-turn back didn't reopen it. That's where the 15-second lead, the drive-past re-arm and the extra presses came from. The same work showed the Auto open switch had never actually been read.
- **Too much time on air.** My first extra presses were 5 presses 4 s apart, about 21 s of transmitting, past the 5-second limit for this kind of transmitter. Now it's a 3-press burst under 5 s.
- **Events logged on the wrong day.** The GPS once reported a date six days old. The box now ignores any GPS date earlier than its firmware build.

**In progress (not on the box yet):**

- **Stopped at the gate.** On Dec 18, after a drive-past and a U-turn, I ended up sitting at the closed gate and nothing opened, because no rule covered a car that was already there. A new rule opens the gate when the car stops within 30 m of either side, even if the GPS goes weak or only gets its first fix there, and presses again up to 3 times while I wait. It passes the simulator tests but hasn't been flashed or driven yet.
- **Slow morning GPS lock.** Mornings take 1 to 3 minutes to lock. The cause is the GPS board's tiny backup cell, which never charges enough to keep its memory overnight, plus the weak sky view in the console. I added a "GPS memory kept/lost" readout to confirm it (also not flashed yet), and the fix is a $1 CR2032 coin-cell mod.

The box still runs on jumper wires. The permanent carrier and case are designed and checked in CAD but not yet soldered or printed.

## Next time

- **Finish the permanent build.** Solder the carrier, print the case and install it in the console. I'd also measure the exact boards before starting any CAD. My first case was sized for a board I didn't end up using.
- **Fix the cold start in hardware first.** Do the coin-cell mod, then move the GPS patch onto the dash or add an active antenna if mornings are still slow.
- **Plan for the stopped car from day one.** The misses all came from cases my first rules never imagined: a slow pull-out, a drive-past, a car sitting at the gate. Next time I'd write those scenarios into the simulator before the first drive.

{% comment %}
PHOTO SHOT LIST (save to /assets/projects/hands-free-gate-opener/)

On the page now: clicker.jpg, wiring-real.png, cover.jpg + cad-assembled.png + cad-exploded.png + cad-section-usb.png (CAD renders),
perfboard-layout.png, pcb-render.png, gatebox-phone.jpg, dashboard-hud.jpg (simulator), gate-map-drive-log.jpg (demo points).

Still to take (never show DIP switches, coordinates, passwords or the bit pattern):
- cover.jpg              Replace the CAD cover with the finished box in the console
- carrier-soldered.jpg   The soldered perfboard carrier with modules in their sockets
- assembled.jpg          Carrier in the printed snap-on case
- drive-through.mp4      Dash view of the gate opening as you pull up (good for video:)
{% endcomment %}
