---
title: "Seven plugs, three adapters and a windshield"
date: 2026-12-06 12:00:00 -0600
categories: [garage]
tags: [garage, research]
description: "I have an HW4 computer on the bench and an HW3 2021 Model S in the garage. The wiring has a plan on paper. The mounting, cooling, cameras, glass and software are still a long way off."
---

Back in August, at the end of [Running down the clock on
HW3](/garage/running-down-the-clock-on-hw3/), I said that if a retrofit
program ever opened, I'd be first in line and you could bet I'd document
every connector and part number. No program has opened. I didn't wait.

Quick refresher on the car: it's a 2021 Model S Long Range, built
September 2021, on HW3 with paid FSD. It already has Tesla's Ethernet
diagnostics jumper (1783315-00-A) and RJ45 module (1681904-00-A), both
from when Tesla's gaming car computer went in. Sitting on my bench is an
HW4 car computer, part number 1800857-00-F, pulled from a 2023 Model X.

So, can you put an HW4 computer in an HW3 Palladium? The short answer is
that the wiring has a plan on paper, with some holes, and the rest is
still a long way off. I've gone through the wiring plug by plug in
Tesla's own Electrical Reference, and five of the seven multi-pin plugs
at the computer need work. That's three adapters and a two-wire power
jumper, maybe a different Front Controller, and a couple of parts I
still can't buy. The hard parts are the ones a crimper can't fix. The
HW4 box doesn't bolt into the HW3 location, the coolant ports moved, the
windshield changes, I expect every camera to change, and nothing I've
read says Tesla's software would accept the result. That includes the
question you probably care about most, whether paid FSD carries over.
Nobody knows yet.

Nothing here has been built, fitted or powered yet, apart from the
Milkweed GPS antenna, which I've already validated. Everything else is
research. If I've seen it myself, I'll say I know it. If it came from
Tesla's data or manual, I'll say that. If I'm guessing, I'll tell you,
and if nobody has an answer yet, I'll tell you what would get one.

If you want to follow along in [Tesla's Electrical
Reference](https://service.tesla.com/docs/ModelS/ElectricalReference/index.html),
pull the 2021, 2023 and 2025 Model S builds (Tesla labels them SOP14,
SOP16 and SOP17). I'm treating the 2023 build as the HW4 car, since its
"Autopilot Controller" has two power inputs, VBAT-A and VBAT-B, and its
start date fits. All my pin maps start from the 2021 build, so if you
have an HW3 Model X or a different build, check yours before trusting
mine. Tesla prices are list prices as I read the Parts Catalog on
December 6, and other prices are listings I read the same day.

**You're on your own. If you start cutting into your harness off my
notes, don't go complaining to me when the car won't wake up.**

## The computer doesn't bolt in

Both generations live in the same place, behind the front passenger
footrest panel, and that's about where the compatibility ends. I've seen
both units and their designs, and they differ the way I described in
August. HW4 mounts on a different bolt pattern, and the stud that
locates an HW3 unit sits about where it would puncture an HW4.

Tesla's Remove and Install pages for the two generations tell the same
story.

| Item | HW3 | HW4 |
|---|---|---|
| Fasteners | 2 bolts and 1 nut, 10 mm | 2 bolts and 2 nuts, 10 mm |
| Torque | Bolts 7 Nm, nut 8 Nm | Bolts 8 Nm and nuts 7 Nm on one page, swapped on another |
| Gaming computer connector | Yes | None |
| Connectors on the unit | 22 per the dash insulator page | 22 |

Tesla's 22 counts every connector at the unit, and the seven multi-pin
plugs I cover below are the ones that matter for wiring. That second nut
on HW4 suggests one more threaded stud on an HW4 body, and I don't know
whether my September 2021 body has a spot for it. I haven't compared
outside dimensions either, so I can't promise the HW4 box even fits the
space. Either way, the unit needs a mounting plate, and I haven't
designed one yet.

The plate matters for more than holding the box still. Tesla marks the
computer "locally grounded to chassis" on both builds, and none of the
seven multi-pin plugs carries a ground wire. My read is that the case
and its mount are the return path for all of the supply current, so
whatever plate I come up with has to carry that current too. Once a
plate exists, the test is a low-resistance reading from case to body.

For what it's worth, Tesla's 2021 and later Model S and X catalogs list
an HW4 service computer, 1800857-S0-J (and an -S3-J), at $3,310.00.
Nothing in the catalog says which cars it fits, and my own 1800857-00-F
didn't turn up in any row or search I ran.

There's one more wrinkle. My unit came out of a Model X, and Tesla names
the Model X plugs differently. Matched by housing and pin names, the
2023 Model X and Model S plug sets are the same with two exceptions. The
Model X MCU power plug adds a body CAN pair on cavities 5 and 6, which
are empty on the Model S. And the center display plug uses a different
Hirose housing part (GT25-8DS-HU on the X, GT25-8DS-HU/R on the S). I
expect a Model X unit to take the Model S plugs, but I don't know yet
whether it'll expect that body CAN traffic or behave like a Model S unit
once it's in my car.

## Cooling

The coolant ports moved too, the way I described in August. HW3's sit
close together near the middle of the unit, and HW4's are spread out to
the sides. No coolant lines for the swap exist yet, and I haven't found
the part numbers for the car's two computer hoses in Tesla's catalog.
The only match is a hose that shares its name with the battery supply
hose procedure (1585719-00-F, $50.00), and that's a match by name and
nothing more.

Tesla handles coolant the same way on both computers. First, a Toolbox
routine called PROC_VCFRONT_X_START-THERMAL-FILL-DRAIN-COOLANT runs on a
5 hour clock. Then you pinch off both hoses, release them over absorbent
material and plug the hoses and the computer. The HW4 page adds a hose
service plug kit (1135762-00-A) and a fluid port plug (1119171-00-A) for
that. Both pages end with a vacuum refill, which Tesla put in place of a
partial refill in a May 2026 revision "to avoid overheating." The vacuum
refill page, which doesn't name the computer, calls for at least 15 L of
coolant on hand and pulls roughly 60 to 70 cmHg.

In August I said the swap needs a full coolant drain. Now I'm less sure.
Only the routine's name mentions draining, and plugging the hoses over
absorbent material suggests they still hold coolant when they come off.
So the full drain is my guess from that name, and the vacuum refill is
the only part Tesla actually spells out.

The bigger open question is plumbing. I don't know whether my car's
hoses reach and seal on the HW4 ports, and Tesla's text gives no port
position, spacing or hose length. I also don't know whether a Model X
coldplate matches a Model S one, or what heat load and coolant flow HW4
needs.

## Wiring at the computer

Here's where it gets fun. Tesla gives every plug an X number, and the
computer has seven multi-pin plugs on both builds. Tesla reuses those
numbers between builds, so "car X149" means the plug on my 2021 harness
and "HW4 X149" means the 2023 build's plug at the computer. Two keep
their housing and pin names, two keep their housing and shuffle their
pins, and three change housing entirely.

| Plug | What it carries | What it needs |
|---|---|---|
| X149 | Autopilot power, CAN, emergency speaker | New housing, so Adapter A and the feed jumper |
| X150 | Autopilot power, CAN | New housing, so Adapter A and the feed jumper |
| X452 | MCU power, vehicle and chassis CAN | Plugs straight in, I expect |
| X453 | Audio amplifier outputs | Same housing, new pinout, Adapter B |
| X454 | Audio, A2B, Party CAN, radio Ethernet | Same housing, new pinout, Adapter B |
| X455 | eCall and, on HW4, diagnostic Ethernet | New housing, so Adapter C |
| X456 | Center display | Plugs straight in on a Model S unit, less certain on my Model X unit |

Every pin map below assumes my car matches Tesla's 2021 data and my unit
matches Tesla's 2023 Model S pins. I haven't checked either yet, so
comparing my unit's connectors with Tesla's 2023 pages is first on the
bench list.

### Adapter A and the feed jumper

The two Autopilot plugs are where Tesla gets sneaky. Between the 2021
and 2023 builds, Tesla swapped which body controller feeds which
computer plug, which is a tidy way to cross two power wires if you
aren't watching. HW4 also wants one 4.0 mm² wire per feed, where my car
uses a 2.0 mm² wire on one feed and three 0.5 mm² wires on the other.

| Build | Feed | From | To the computer |
|---|---|---|---|
| 2021 | AUTOPILOT_1 | Battery Controller X022-1, one 2.0 mm² wire | Car X149-9 |
| 2021 | AUTOPILOT_2 | Front Controller X012-2, splitting into three 0.5 mm² wires | Car X150-4, X150-5 and X150-13 |
| 2023 | AUTOPILOT_A | Front Controller X012-2, one 4.0 mm² wire | HW4 X149-1 (VBAT-A) |
| 2023 | AUTOPILOT_B | Battery Controller X026-2, 4.0 mm² | HW4 X150-1 (VBAT-B) |

Rather than drag the old, thinner feeds through an adapter, my plan
leaves them in the car and adds a feed jumper. It's two new 4.0 mm²
wires that copy the 2023 pairing, Front Controller X012-2 to VBAT-A and
Battery Controller X026-2 to VBAT-B. X012 cavity 2 is the Front
Controller's Autopilot feed on both builds, so that half should be right
for my car. X026 cavity 2 is unused in Tesla's 2021 data, though, and I
don't know whether it's live on my car. The old AUTOPILOT_2 wire comes
out of X012-2 and gets parked, and AUTOPILOT_1 stays in X022-1, unused,
with its far ends insulated.

<figure class="schematic" style="overflow-x:auto">
<svg viewBox="0 0 806 308" role="img" aria-label="Feed jumper: one wire from each controller to cavity 1 of each HW4 plug" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;min-width:560px"><rect x="0" y="0" width="806" height="308" rx="14" style="fill: #14161a; stroke: #2a2e35; stroke-width: 1"/><text x="24" y="32" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 600; fill: #b3b9c2; text-anchor: start">Feed jumper: one wire from each controller to cavity 1 of each HW4 plug</text><path d="M 183 85 C 243.3 85 313.3 159.2 355 159.2 L 451 159.2 C 492.7 159.2 562.7 85 623 85" style="fill: none; stroke: #e5484d; stroke-width: 5; stroke-linecap: round"/><path d="M 183 219 C 243.3 219 313.3 160.8 355 160.8 L 451 160.8 C 492.7 160.8 562.7 219 623 219" style="fill: none; stroke: #e5484d; stroke-width: 5; stroke-linecap: round"/><rect x="361.1" y="151.0" width="83.8" height="18.0" rx="9.0" style="fill: #0b0c0e; stroke: #5b6270; stroke-width: 1"/><rect x="24" y="64" width="150" height="70" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="57" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">2</text><text x="36" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: start">FC</text><text x="24" y="152" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Front Controller X012</text><text x="24" y="168" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Cavity 2</text><rect x="24" y="198" width="150" height="70" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="191" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="216.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="223.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">2</text><text x="36" y="218" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: start">BC</text><text x="24" y="286" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Battery Controller X026</text><text x="24" y="302" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Cavity 2</text><rect x="632" y="64" width="150" height="70" rx="10" style="fill: #9ba1a6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="57" width="44" height="9" rx="3" style="fill: #9ba1a6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">1</text><text x="770" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: end">X149</text><text x="782" y="152" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X149, gray</text><text x="782" y="168" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Cavity 1, VBAT-A</text><rect x="632" y="198" width="150" height="70" rx="10" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="191" width="44" height="9" rx="3" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="216.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="223.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">1</text><text x="770" y="218" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: end">X150</text><text x="782" y="286" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X150, natural</text><text x="782" y="302" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Cavity 1, VBAT-B</text></svg>
<figcaption><em>Feed jumper. One 4.0 mm² wire from each controller to cavity 1 of each HW4 plug. Tesla's 2023 build lengths are 1,966 mm for F1 and 2,470 mm for F2, and both get measured on the car.</em></figcaption>
</figure>

How much current each feed draws is still open. The label on my unit
reads 16 V, 10 A, and nothing says whether that's per input or total.
The first power-up on the bench answers it, with VBAT-A and VBAT-B on
separate fused leads and an ammeter in each. Tesla's 2023 wire lengths
are 1,966 mm for VBAT-A and 2,470 mm for VBAT-B, which only means
something with the unit at the factory position.

With power handled by the feed jumper, Adapter A only carries signals,
ten wires in five twisted pairs of 0.35 mm² wire. It has two car-end
male plugs, A1 for car X150 and A2 for car X149, feeding the two HW4
plugs.

<figure class="schematic" style="overflow-x:auto">
<svg viewBox="0 0 806 530" role="img" aria-label="Adapter A harness: two car-end males on the left, two HW4 plugs on the right" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;min-width:560px"><rect x="0" y="0" width="806" height="530" rx="14" style="fill: #14161a; stroke: #2a2e35; stroke-width: 1"/><text x="24" y="32" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 600; fill: #b3b9c2; text-anchor: start">Adapter A harness: two car-end males on the left, two HW4 plugs on the right</text><path d="M 183 121 C 243.3 121 313.3 262.2 355 262.2 L 451 262.2 C 492.7 262.2 562.7 103 623 103" style="fill: none; stroke: #30a46c; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 121 C 243.3 121 313.3 262.2 355 262.2 L 451 262.2 C 492.7 262.2 562.7 103 623 103" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 139 C 243.3 139 313.3 263.8 355 263.8 L 451 263.8 C 492.7 263.8 562.7 121 623 121" style="fill: none; stroke: #30a46c; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 157 C 243.3 157 313.3 265.4 355 265.4 L 451 265.4 C 492.7 265.4 562.7 157 623 157" style="fill: none; stroke: #8d5a36; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 157 C 243.3 157 313.3 265.4 355 265.4 L 451 265.4 C 492.7 265.4 562.7 157 623 157" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 175 C 243.3 175 313.3 267 355 267 L 451 267 C 492.7 267 562.7 175 623 175" style="fill: none; stroke: #8d5a36; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 103 C 243.3 103 313.3 268.6 355 268.6 L 451 268.6 C 492.7 268.6 562.7 353 623 353" style="fill: none; stroke: #3b82f6; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 103 C 243.3 103 313.3 268.6 355 268.6 L 451 268.6 C 492.7 268.6 562.7 353 623 353" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 85 C 243.3 85 313.3 270.2 355 270.2 L 451 270.2 C 492.7 270.2 562.7 371 623 371" style="fill: none; stroke: #3b82f6; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 299 C 243.3 299 313.3 271.8 355 271.8 L 451 271.8 C 492.7 271.8 562.7 317 623 317" style="fill: none; stroke: #f5d90a; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 299 C 243.3 299 313.3 271.8 355 271.8 L 451 271.8 C 492.7 271.8 562.7 317 623 317" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 317 C 243.3 317 313.3 273.4 355 273.4 L 451 273.4 C 492.7 273.4 562.7 335 623 335" style="fill: none; stroke: #f5d90a; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 281 C 243.3 281 313.3 275 355 275 L 451 275 C 492.7 275 562.7 193 623 193" style="fill: none; stroke: #8e4ec6; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 335 C 243.3 335 313.3 276.6 355 276.6 L 451 276.6 C 492.7 276.6 562.7 139 623 139" style="fill: none; stroke: #30a46c; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 441 C 243.3 441 313.3 278.2 355 278.2 L 451 278.2 C 492.7 278.2 562.7 85 623 85" style="fill: none; stroke: #e5484d; stroke-width: 5; stroke-linecap: round"/><path d="M 183 459 C 243.3 459 313.3 279.8 355 279.8 L 451 279.8 C 492.7 279.8 562.7 299 623 299" style="fill: none; stroke: #e5484d; stroke-width: 5; stroke-linecap: round"/><rect x="361.1" y="254.4" width="83.8" height="33.2" rx="9.0" style="fill: #0b0c0e; stroke: #5b6270; stroke-width: 1"/><rect x="24" y="64" width="150" height="132" rx="10" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="57" width="44" height="9" rx="3" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">6</text><rect x="171" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">7</text><rect x="171" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">9</text><rect x="171" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">10</text><rect x="171" y="154.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="161.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">11</text><rect x="171" y="172.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="179.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">12</text><text x="36" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: start">A1</text><text x="24" y="214" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">6098-7336, accepts car X150</text><text x="24" y="230" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Cavities 1 and 2 parked</text><rect x="24" y="260" width="150" height="96" rx="10" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="253" width="44" height="9" rx="3" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="278.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="285.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">1</text><rect x="171" y="296.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="303.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">5</text><rect x="171" y="314.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="321.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">6</text><rect x="171" y="332.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="339.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">11</text><text x="36" y="280" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: start">A2</text><text x="24" y="374" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">6098-5594, accepts car X149</text><text x="24" y="390" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Pending the key check</text><rect x="24" y="420" width="150" height="70" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="413" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="438.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="445.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">F1</text><rect x="171" y="456.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="463.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">F2</text><text x="36" y="440" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: start">F</text><text x="24" y="508" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Feed jumper</text><text x="24" y="524" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Two 4.0 mm² wires</text><rect x="632" y="64" width="150" height="150" rx="10" style="fill: #9ba1a6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="57" width="44" height="9" rx="3" style="fill: #9ba1a6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">1</text><rect x="623" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">3</text><rect x="623" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">4</text><rect x="623" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">11</text><rect x="623" y="154.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="161.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">12</text><rect x="623" y="172.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="179.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">13</text><rect x="623" y="190.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="197.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">20</text><text x="770" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: end">X149</text><text x="782" y="232" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X149, 6098-2769</text><text x="782" y="248" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Gray, power end of the unit</text><rect x="632" y="278" width="150" height="114" rx="10" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="271" width="44" height="9" rx="3" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="296.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="303.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">1</text><rect x="623" y="314.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="321.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">15</text><rect x="623" y="332.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="339.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">16</text><rect x="623" y="350.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="357.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">17</text><rect x="623" y="368.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="375.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">18</text><text x="770" y="298" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: end">X150</text><text x="782" y="410" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X150, 6098-2557</text><text x="782" y="426" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Natural, camera end of the unit</text></svg>
<figcaption><em>Adapter A. Two car-end males on the left, the two HW4 plugs on the right. Power arrives on the feed jumper. The bundle is taped and its length gets set on the bench.</em></figcaption>
</figure>

The pins, colors and names below are Tesla's. The joins are mine,
matched up by Tesla's pin names.

| Signal | Car pin | Car wire | HW4 pin |
|---|---|---|---|
| Chassis CAN high | Car X150-9 | Green/white | HW4 X149-3 |
| Chassis CAN low | Car X150-10 | Green | HW4 X149-4 |
| Vehicle CAN high | Car X150-11 | Brown/white | HW4 X149-12 |
| Vehicle CAN low | Car X150-12 | Brown | HW4 X149-13 |
| Radar CAN high | Car X150-7 | Blue/white | HW4 X150-17 |
| Radar CAN low | Car X150-6 | Blue | HW4 X150-18 |
| Party CAN high | Car X149-5 | Yellow/white | HW4 X150-15 |
| Party CAN low | Car X149-6 | Yellow | HW4 X150-16 |
| Emergency speaker positive | Car X149-1 | Violet | HW4 X149-20 |
| Emergency speaker negative | Car X149-11 | Green | HW4 X149-11 |
| Ultrasonic CAN high and low | Car X150-1 and X150-2 | Violet and red | None, parked |

Vehicle CAN is the join I trust least, since its circuit IDs differ
between the builds. I also don't know which unit terminates which CAN
pair. Measuring resistance across each pair on both units, unpowered,
will tell me. About 120 Ω on the HW3 unit and open on the HW4 unit means
the adapter carries a 120 Ω resistor. HW4 also has a radar Ethernet pair
on HW4 X149-5 and X149-6, and Tesla's own 2025 build leaves those empty
too, so my plan does the same. Nothing I've read says how the unit
behaves without that link.

Sourcing parts for Adapter A is where the plan gets stuck.

| Part | Part number | Where it stands |
|---|---|---|
| A1, male plug for car X150 | Sumitomo 6098-7336 | Listed at hi-1000ec, $8.04, terminals separate |
| A2, male plug for car X149 | Sumitomo 6098-5594 | Listed on eBay, 2 for $11.99, but it needs a key check first |
| HW4 X149 plug, gray | Sumitomo 6098-2769 | Quote only at TTI, 20 week lead time, not cancellable |
| HW4 X150 plug, natural | Sumitomo 6098-2557 | Listed at Auto-Click UK, £3.25 |
| Female terminals for the HW4 plugs | Sumitomo 8100-2730 | No seller found |
| Male terminals | Sumitomo 8100-3623 and 8230-4925 | Tesla pigtails, $5.00 and $1.00 each |

My pick for A2 is a guess from Tesla's part numbering. Tesla uses it at
an inline elsewhere in the car, so first I'll compare the key ribs on my
car's blue X149 plug with that inline's other half. The gray HW4 plug is
the worst of it, but with no seller for the 8100-2730 terminals, neither
HW4 plug can be built as drawn. If the natural housing happens to seat
in the gray header, it could stand in for the gray one, though I'd still
need terminals. Cutting one off a salvage HW4 Model S frunk harness is
the other option. I haven't found a ready-made HW4 pigtail or HW3 to HW4
harness for sale anywhere. The only HW4 harness I've come across is a
CAN-access harness on xnor.shop. It's sold out, and the listing doesn't
say which connectors it uses.

### Adapter B

The audio plugs keep their housings, which makes them look like the easy
pair until you read the pinout. My car's X453 and X454 carry 32 wires
between them, 24 speaker wires and 8 data wires. On the 2023 build, 22
of those 24 speaker wires sit on a different pin. Eighteen move within
their own plug and four cross over to the other plug. I checked all 32
against Tesla's data twice.

<figure class="schematic" style="overflow-x:auto">
<svg viewBox="0 0 806 792" role="img" aria-label="Adapter B harness: car-end mates on the left, HW4 plugs on the right" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;min-width:560px"><rect x="0" y="0" width="806" height="792" rx="14" style="fill: #14161a; stroke: #2a2e35; stroke-width: 1"/><text x="24" y="32" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 600; fill: #b3b9c2; text-anchor: start">Adapter B harness: car-end mates on the left, HW4 plugs on the right</text><path d="M 183 85 C 243.3 85 313.3 377.2 355 377.2 L 451 377.2 C 492.7 377.2 562.7 229 623 229" style="fill: none; stroke: #f5f5f5; stroke-width: 2; stroke-linecap: round"/><path d="M 183 103 C 243.3 103 313.3 378.8 355 378.8 L 451 378.8 C 492.7 378.8 562.7 247 623 247" style="fill: none; stroke: #3b82f6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 121 C 243.3 121 313.3 380.4 355 380.4 L 451 380.4 C 492.7 380.4 562.7 193 623 193" style="fill: none; stroke: #9ba1a6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 139 C 243.3 139 313.3 382 355 382 L 451 382 C 492.7 382 562.7 211 623 211" style="fill: none; stroke: #e5484d; stroke-width: 2; stroke-linecap: round"/><path d="M 183 157 C 243.3 157 313.3 383.6 355 383.6 L 451 383.6 C 492.7 383.6 562.7 265 623 265" style="fill: none; stroke: #30a46c; stroke-width: 2; stroke-linecap: round"/><path d="M 183 175 C 243.3 175 313.3 385.2 355 385.2 L 451 385.2 C 492.7 385.2 562.7 283 623 283" style="fill: none; stroke: #9ba1a6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 193 C 243.3 193 313.3 386.8 355 386.8 L 451 386.8 C 492.7 386.8 562.7 139 623 139" style="fill: none; stroke: #8d5a36; stroke-width: 2; stroke-linecap: round"/><path d="M 183 211 C 243.3 211 313.3 388.4 355 388.4 L 451 388.4 C 492.7 388.4 562.7 121 623 121" style="fill: none; stroke: #3b82f6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 229 C 243.3 229 313.3 390 355 390 L 451 390 C 492.7 390 562.7 355 623 355" style="fill: none; stroke: #8e4ec6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 247 C 243.3 247 313.3 391.6 355 391.6 L 451 391.6 C 492.7 391.6 562.7 337 623 337" style="fill: none; stroke: #30a46c; stroke-width: 2; stroke-linecap: round"/><path d="M 183 265 C 243.3 265 313.3 393.2 355 393.2 L 451 393.2 C 492.7 393.2 562.7 677 623 677" style="fill: none; stroke: #3b82f6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 283 C 243.3 283 313.3 394.8 355 394.8 L 451 394.8 C 492.7 394.8 562.7 695 623 695" style="fill: none; stroke: #f5f5f5; stroke-width: 2; stroke-linecap: round"/><path d="M 183 301 C 243.3 301 313.3 396.4 355 396.4 L 451 396.4 C 492.7 396.4 562.7 301 623 301" style="fill: none; stroke: #8d5a36; stroke-width: 2; stroke-linecap: round"/><path d="M 183 319 C 243.3 319 313.3 398 355 398 L 451 398 C 492.7 398 562.7 319 623 319" style="fill: none; stroke: #f5d90a; stroke-width: 2; stroke-linecap: round"/><path d="M 183 337 C 243.3 337 313.3 399.6 355 399.6 L 451 399.6 C 492.7 399.6 562.7 157 623 157" style="fill: none; stroke: #f5f5f5; stroke-width: 2; stroke-linecap: round"/><path d="M 183 355 C 243.3 355 313.3 401.2 355 401.2 L 451 401.2 C 492.7 401.2 562.7 175 623 175" style="fill: none; stroke: #e5484d; stroke-width: 2; stroke-linecap: round"/><path d="M 183 461 C 243.3 461 313.3 402.8 355 402.8 L 451 402.8 C 492.7 402.8 562.7 461 623 461" style="fill: none; stroke: #f5f5f5; stroke-width: 2; stroke-linecap: round"/><path d="M 183 479 C 243.3 479 313.3 404.4 355 404.4 L 451 404.4 C 492.7 404.4 562.7 479 623 479" style="fill: none; stroke: #e5484d; stroke-width: 2; stroke-linecap: round"/><path d="M 183 497 C 243.3 497 313.3 406 355 406 L 451 406 C 492.7 406 562.7 103 623 103" style="fill: none; stroke: #30a46c; stroke-width: 2; stroke-linecap: round"/><path d="M 183 515 C 243.3 515 313.3 407.6 355 407.6 L 451 407.6 C 492.7 407.6 562.7 85 623 85" style="fill: none; stroke: #3b82f6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 533 C 243.3 533 313.3 409.2 355 409.2 L 451 409.2 C 492.7 409.2 562.7 533 623 533" style="fill: none; stroke: #f5d90a; stroke-width: 2; stroke-linecap: round"/><path d="M 183 533 C 243.3 533 313.3 409.2 355 409.2 L 451 409.2 C 492.7 409.2 562.7 533 623 533" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 551 C 243.3 551 313.3 410.8 355 410.8 L 451 410.8 C 492.7 410.8 562.7 551 623 551" style="fill: none; stroke: #f5d90a; stroke-width: 2; stroke-linecap: round"/><path d="M 183 569 C 243.3 569 313.3 412.4 355 412.4 L 451 412.4 C 492.7 412.4 562.7 515 623 515" style="fill: none; stroke: #e5484d; stroke-width: 2; stroke-linecap: round"/><path d="M 183 587 C 243.3 587 313.3 414 355 414 L 451 414 C 492.7 414 562.7 497 623 497" style="fill: none; stroke: #6b7280; stroke-width: 2; stroke-linecap: round"/><path d="M 183 605 C 243.3 605 313.3 415.6 355 415.6 L 451 415.6 C 492.7 415.6 562.7 623 623 623" style="fill: none; stroke: #f5d90a; stroke-width: 2; stroke-linecap: round"/><path d="M 183 623 C 243.3 623 313.3 417.2 355 417.2 L 451 417.2 C 492.7 417.2 562.7 605 623 605" style="fill: none; stroke: #8e4ec6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 641 C 243.3 641 313.3 418.8 355 418.8 L 451 418.8 C 492.7 418.8 562.7 641 623 641" style="fill: none; stroke: #9ba1a6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 659 C 243.3 659 313.3 420.4 355 420.4 L 451 420.4 C 492.7 420.4 562.7 659 623 659" style="fill: none; stroke: #f5f5f5; stroke-width: 2; stroke-linecap: round"/><path d="M 183 677 C 243.3 677 313.3 422 355 422 L 451 422 C 492.7 422 562.7 587 623 587" style="fill: none; stroke: #8d5a36; stroke-width: 2; stroke-linecap: round"/><path d="M 183 695 C 243.3 695 313.3 423.6 355 423.6 L 451 423.6 C 492.7 423.6 562.7 569 623 569" style="fill: none; stroke: #3b82f6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 713 C 243.3 713 313.3 425.2 355 425.2 L 451 425.2 C 492.7 425.2 562.7 713 623 713" style="fill: none; stroke: #f5f5f5; stroke-width: 2; stroke-linecap: round"/><path d="M 183 731 C 243.3 731 313.3 426.8 355 426.8 L 451 426.8 C 492.7 426.8 562.7 731 623 731" style="fill: none; stroke: #8e4ec6; stroke-width: 2; stroke-linecap: round"/><rect x="361.1" y="369.4" width="83.8" height="65.2" rx="9.0" style="fill: #0b0c0e; stroke: #5b6270; stroke-width: 1"/><rect x="24" y="64" width="150" height="312" rx="10" style="fill: #f5f5f5; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="57" width="44" height="9" rx="3" style="fill: #f5f5f5; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">1</text><rect x="171" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">2</text><rect x="171" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">3</text><rect x="171" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">4</text><rect x="171" y="154.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="161.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">5</text><rect x="171" y="172.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="179.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">6</text><rect x="171" y="190.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="197.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">7</text><rect x="171" y="208.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="215.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">8</text><rect x="171" y="226.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="233.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">9</text><rect x="171" y="244.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="251.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">10</text><rect x="171" y="262.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="269.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">11</text><rect x="171" y="280.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="287.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">12</text><rect x="171" y="298.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="305.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">13</text><rect x="171" y="316.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="323.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">14</text><rect x="171" y="334.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="341.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">15</text><rect x="171" y="352.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="359.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">16</text><text x="36" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: start">B1</text><text x="24" y="394" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Mate for car X453</text><text x="24" y="410" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Part not identified</text><rect x="24" y="440" width="150" height="312" rx="10" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="433" width="44" height="9" rx="3" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="458.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="465.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">1</text><rect x="171" y="476.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="483.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">2</text><rect x="171" y="494.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="501.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">3</text><rect x="171" y="512.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="519.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">4</text><rect x="171" y="530.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="537.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">5</text><rect x="171" y="548.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="555.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">6</text><rect x="171" y="566.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="573.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">7</text><rect x="171" y="584.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="591.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">8</text><rect x="171" y="602.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="609.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">9</text><rect x="171" y="620.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="627.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">10</text><rect x="171" y="638.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="645.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">11</text><rect x="171" y="656.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="663.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">12</text><rect x="171" y="674.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="681.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">13</text><rect x="171" y="692.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="699.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">14</text><rect x="171" y="710.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="717.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">15</text><rect x="171" y="728.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="735.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">16</text><text x="36" y="460" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: start">B2</text><text x="24" y="770" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Mate for car X454</text><text x="24" y="786" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Hirose GT25-16DP-2.2V</text><rect x="632" y="64" width="150" height="312" rx="10" style="fill: #f5f5f5; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="57" width="44" height="9" rx="3" style="fill: #f5f5f5; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">1</text><rect x="623" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">2</text><rect x="623" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">3</text><rect x="623" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">4</text><rect x="623" y="154.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="161.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">5</text><rect x="623" y="172.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="179.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">6</text><rect x="623" y="190.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="197.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">7</text><rect x="623" y="208.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="215.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">8</text><rect x="623" y="226.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="233.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">9</text><rect x="623" y="244.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="251.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">10</text><rect x="623" y="262.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="269.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">11</text><rect x="623" y="280.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="287.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">12</text><rect x="623" y="298.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="305.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">13</text><rect x="623" y="316.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="323.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">14</text><rect x="623" y="334.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="341.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">15</text><rect x="623" y="352.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="359.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">16</text><text x="770" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: end">X453</text><text x="782" y="394" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X453, Sumitomo 6098-6203</text><text x="782" y="410" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">White</text><rect x="632" y="440" width="150" height="312" rx="10" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="433" width="44" height="9" rx="3" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="458.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="465.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">1</text><rect x="623" y="476.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="483.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">2</text><rect x="623" y="494.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="501.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">3</text><rect x="623" y="512.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="519.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">4</text><rect x="623" y="530.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="537.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">5</text><rect x="623" y="548.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="555.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">6</text><rect x="623" y="566.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="573.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">7</text><rect x="623" y="584.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="591.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">8</text><rect x="623" y="602.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="609.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">9</text><rect x="623" y="620.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="627.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">10</text><rect x="623" y="638.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="645.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">11</text><rect x="623" y="656.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="663.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">12</text><rect x="623" y="674.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="681.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">13</text><rect x="623" y="692.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="699.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">14</text><rect x="623" y="710.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="717.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">15</text><rect x="623" y="728.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="735.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">16</text><text x="770" y="460" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: end">X454</text><text x="782" y="770" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X454, Hirose GT25-16DS-HU</text><text x="782" y="786" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Black</text></svg>
<figcaption><em>Adapter B, drawn as the plug-in build. The mate for the car's X453 plug is the part I haven't found. Taped bundle, length set on the bench.</em></figcaption>
</figure>

The drawing shows a plug-in version, but I can't build it, since I
haven't found the mating part for car X453. So my plan is a re-pin
inside the car's own two plugs. The eighteen terminals that stay in
their plug just move cavities, and the four that change plug each need
the other housing's terminal.

| Wire | Car pin | HW4 pin | New terminal, from a Tesla pigtail |
|---|---|---|---|
| Pedestrian speaker positive | Car X453-11 | HW4 X454-13 | Hirose GT25H-2024SCF, $4.00 |
| Pedestrian speaker negative | Car X453-12 | HW4 X454-14 | Hirose GT25H-2024SCF, $4.00 |
| Headliner front right positive | Car X454-4 | HW4 X453-1 | Sumitomo 8240-0215, $4.50 |
| Headliner front right negative | Car X454-3 | HW4 X453-2 | Sumitomo 8240-0215, $4.50 |

A re-pin can be undone if I record the original positions, though those
four wires will have a new terminal type. I still need to work out how
the pigtails join the car wire and how to check the finished plugs.

### Adapter C

X455 is the diagnostics plug, and this one starts from parts already on
my car. Today the car's 4-way X455 plug goes into Tesla's diagnostics
jumper (1783315-00-A), and the jumper runs to the computer and the RJ45
module. Tesla's catalog note says that jumper adapts the eCall connector
from 4 pin to 7 pin for cars built before February 2022. On the car
side, X455 carries eCall standby power and the crash signal, both under
the ECALL option code, so a North American car may not have either wire.

HW4 wants an 8-way plug where the jumper ends in a 7-way. Tesla's
factory 7-way plug on the 2022 build and the 8-way HW4 plug carry the
same six circuits on the same cavities.

| Signal | Car X455 | Jumper 7-way | HW4 X455 |
|---|---|---|---|
| Diagnostic Ethernet RX negative | None | 1 | 1 |
| Diagnostic Ethernet TX positive | None | 2 | 2 |
| eCall standby power | 1 | 4 | 4 |
| Diagnostic Ethernet RX positive | None | 5 | 5 |
| Diagnostic Ethernet TX negative | None | 6 | 6 |
| Crash signal | 3 | 7 | 7 |

Tesla doesn't publish the jumper's pinout, so I took it from that
factory harness. I'm pretty confident in it, and buzzing the jumper out
with a meter will tell me for sure. If it holds, Adapter C is a plug
change only.

<figure class="schematic" style="overflow-x:auto">
<svg viewBox="0 0 806 236" role="img" aria-label="Adapter C: the jumper&#x27;s computer end re-terminated with the 8-way plug" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;min-width:560px"><rect x="0" y="0" width="806" height="236" rx="14" style="fill: #14161a; stroke: #2a2e35; stroke-width: 1"/><text x="24" y="32" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 600; fill: #b3b9c2; text-anchor: start">Adapter C: the jumper&#x27;s computer end re-terminated with the 8-way plug</text><path d="M 183 85 C 243.3 85 313.3 120 355 120 L 451 120 C 492.7 120 562.7 85 623 85" style="fill: none; stroke: #30a46c; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 103 C 243.3 103 313.3 121.6 355 121.6 L 451 121.6 C 492.7 121.6 562.7 103 623 103" style="fill: none; stroke: #f5d90a; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 103 C 243.3 103 313.3 121.6 355 121.6 L 451 121.6 C 492.7 121.6 562.7 103 623 103" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 121 C 243.3 121 313.3 123.2 355 123.2 L 451 123.2 C 492.7 123.2 562.7 121 623 121" style="fill: none; stroke: #f5d90a; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 139 C 243.3 139 313.3 124.8 355 124.8 L 451 124.8 C 492.7 124.8 562.7 139 623 139" style="fill: none; stroke: #30a46c; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 139 C 243.3 139 313.3 124.8 355 124.8 L 451 124.8 C 492.7 124.8 562.7 139 623 139" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 157 C 243.3 157 313.3 126.4 355 126.4 L 451 126.4 C 492.7 126.4 562.7 157 623 157" style="fill: none; stroke: #f5d90a; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 175 C 243.3 175 313.3 128 355 128 L 451 128 C 492.7 128 562.7 175 623 175" style="fill: none; stroke: #8e4ec6; stroke-width: 2.5; stroke-linecap: round"/><rect x="361.1" y="112.2" width="83.8" height="23.6" rx="9.0" style="fill: #0b0c0e; stroke: #5b6270; stroke-width: 1"/><rect x="24" y="64" width="150" height="132" rx="10" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="57" width="44" height="9" rx="3" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">1</text><rect x="171" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">2</text><rect x="171" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">4</text><rect x="171" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">5</text><rect x="171" y="154.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="161.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">6</text><rect x="171" y="172.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="179.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">7</text><text x="36" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: start">J</text><text x="24" y="214" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Tesla jumper 1783315-00-A</text><text x="24" y="230" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Jumper box and RJ45 lead not shown</text><rect x="632" y="64" width="150" height="132" rx="10" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="57" width="44" height="9" rx="3" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">1</text><rect x="623" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">2</text><rect x="623" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">4</text><rect x="623" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">5</text><rect x="623" y="154.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="161.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">6</text><rect x="623" y="172.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="179.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">7</text><text x="770" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: end">X455</text><text x="782" y="214" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X455, Amphenol 10155504-A008LF</text><text x="782" y="230" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Black, 8-way</text></svg>
<figcaption><em>Adapter C. The computer end of Tesla's jumper 1783315-00-A re-terminated with the 8-way plug. The jumper's own lead is used, so no length is added.</em></figcaption>
</figure>

I'll test fit the 7-way plug in the HW4 header first, and then try one
7-way terminal in an 8-way housing. I think that both will fail, so the
likely route is cutting off the 7-way plug and crimping six new
terminals into an 8-way housing. That's Amphenol 10155504-A008LF and
terminal 10155447-111LF, and several distributors list both.

### Two short jumpers on the box itself

The HW4 computer's Autopilot and MCU boards talk over two external
Ethernet jumpers, both ends on the computer, 102 mm and 258 mm long.
Tesla lists Ethernet Jumper A (2621153-00-A) and Ethernet Jumper B
(2621153-01-A) in the Model S catalog at $15.00 each. I'm fairly sure
those are the two links, but I don't know which is which, so I'd check
with Tesla parts before ordering. I also think that a bare computer
arrives without them.

## Under the hood: the body controllers

Power and some CAN traffic run through the body controllers, and an HW4
car's controllers aren't wired quite like mine. My plan assumes an AP4
Front Controller, and Tesla's catalog lists three Front Controllers for
the Model S, all at $455.00.

| Part number | Tesla's note |
|---|---|
| 1585663-00-C | Use on AP3 vehicles only, Feb 2021 to May 2024 Model S, Autopilot HW 3 only |
| 1585663-20-D | Use with AP4 vehicles only, Feb 2021 to May 2025 Model S, Autopilot HW 4 only |
| 1585663-20-E | Use with AP4 vehicles only, June 2025 and later Model S |

Those notes say a lot about which controller came in which car and
nothing about converting one. I don't know whether my car needs
1585663-20-D or whether my 2021 controller can stay, and nothing I've
read names a test for it. I also don't know whether Tesla would sell one
against my VIN.

The controller question matters because of Party CAN. My plan leaves
that wiring where it is, which works only if an AP4 Front Controller
still bridges the bus at the pins my car uses today. On my car, the
computer's Autopilot-side Party CAN pair comes from Front Controller
X011 cavities 11 and 12. On the 2023 build it comes from the Left
Controller (X035 cavities 42 and 43), and the iBooster brake booster
pair moves from the Front Controller to the Battery Controller. The 2023
build leaves Front Controller X011 cavities 11, 12, 45 and 46 empty. The
test is a continuity check on the controller's X011 header before it
goes in, across pins 9, 12 and 45 and across 10, 11 and 46. If those
read continuous, it bridges. If they don't, I move the iBooster pair to
Battery Controller X025 G3 and H3 and run Party CAN from the Left
Controller instead, though I don't know yet whether my controllers
support those pins.

A few smaller changes ride along. Tesla's 2023 data shows two 16 mm²
feeds trading places at Front Controller X014 and X015, so with an AP4
controller I expect to swap those too. The 2023 build also adds B-pillar
camera heater pins at the Left and Right Controllers (X032-29 and
X060B-7), and I don't know whether my controllers drive them.

## Cameras and the windshield

I know HW4 uses a different front windshield design. My car will need
the new windshield plus all of the supporting hardware for the rearview
mirror and camera pod. Tesla's manual calls those pieces the upper and
lower camera covers, the triple cam hood, the glare shield and the
windshield bracket.

I also know the bi-camera is HW4 only and the triple camera is HW3. The
windshield procedures screw the triple camera's mounting plate to the
glass, and Tesla lists a damaged triple camera mount as a reason for new
glass. My guess is that the mount is part of the glass or bonded to it.

Tesla's catalog lists all of these around the windshield.

| Part | Part number | Price | What I know |
|---|---|---|---|
| Windshield | 2036840-00-A | $1,238.04 | Unknown which is HW4 |
| Windshield, HWA ACC | 2139465-00-A | $1,238.04 | Unknown which is HW4 |
| Forward triple camera | 1593803-00-C | $580.00 | HW3 |
| Forward bi-camera | 1738125-00-F | $580.00 | HW4 |
| Glare shield | 1610353-99-C | $46.00 | HW3, AP3 in Tesla's Spanish description |
| Glare shield | 1610353-90-D | $47.00 | HW4 |
| Milkweed GPS antenna | 1920001-10-C | $46.00 | Validated, works on HW3 cars with the HW4 shield |
| Rearview mirror | 1610731-00-B or -00-G | $120.00 | Unknown which is HW4 |
| Upper camera cover | 1587847-90-B or -00-E | $44.00 | Unknown which is HW4 |
| Lower camera cover | 1587848-90-B or -90-D | $120.00 | Unknown which is HW4 |

I've already validated that the Milkweed GPS antenna works on the HW3
cars and needs the HW4 glare shield, and it's still the one proven piece
of this project. Tesla's manual gives the HW4 bi-camera three lens
cutouts, one of them holding a dummy camera, which is probably why the
HW4 shield still says "tricam" in its name.

Two numbers each for the mirror and both camera covers fits the mirror
and pod hardware changing, but Tesla doesn't say which one is HW4. The
second windshield, the HWA ACC one, may only be a heated wiper area
version, since that's how Tesla's manual reads HWA. The catalog's View
Supersession links and a parts lookup on an HW4 VIN should sort all of
it out. Once a new bi-camera is in, Tesla's procedure adds pitch
verification and up to 100 miles (160 km) of driving for
self-calibration.

### Every camera, from the windshield to the liftgate

I don't expect HW4 cameras to plug into my car's camera wiring. Tesla's
data shows new camera-end connectors at nearly every location, so my
plan is HW4 cameras everywhere on HW4 coax, with the car's HW3 coax left
in place and unused. The car's GPS coax is the one I'm reusing. It
should plug straight into the HW4 GPS header, since both carry code C
and the same contact, and I'm fairly confident it will.

| Location | What changes on the 2023 build | Tesla camera, my guess at the HW4 part |
|---|---|---|
| Windshield | Main and wide cameras get new plugs, wide runs through a new headliner inline | Bi-camera 1738125-00-F |
| B-pillars | New camera plugs, and the endpoint plug adds a heater pin | 1656620, $205.00 each side |
| Front fender repeaters | New camera and LED plugs, left and right swap at the computer | 1637041, $180.00 each side |
| Backup | Inline halves trade sides | 1754789-00-D, $480.00 |
| Cabin | New camera plug, now through the headliner inline | 1948005-00-A, $340.00 |
| Front fascia | Only on the 2025 build | Probably not on HW4 cars built 2023 to May 2025, so I'm leaving it out |

The HW4 manual pages for the B-pillar and repeater cameras bolt the
camera on separately, which is part of why I think that those catalog
numbers are the HW4 cameras. Tesla's catalog doesn't say so outright. I
also don't know whether my car's B-pillar appliques will take an HW4
camera, or whether I'd need HW4 repeater lamp assemblies too. After any
camera goes in, Tesla runs calibration and camera update routines, and
nothing I've read says whether those would run on my car.

At the computer, HW4 packs eight cameras and GPS into four coax plugs
where my car uses seven. Matching Tesla's pin names across the builds
gives every camera an HW4 port except the narrow forward camera, which
has no named input on HW4.

<figure class="schematic" style="overflow-x:auto">
<svg viewBox="0 0 806 602" role="img" aria-label="Coax set: HW4 computer plugs on the left, where each coax ends on the right" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;min-width:560px"><rect x="0" y="0" width="806" height="602" rx="14" style="fill: #14161a; stroke: #2a2e35; stroke-width: 1"/><text x="24" y="32" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 600; fill: #b3b9c2; text-anchor: start">Coax set: HW4 computer plugs on the left, where each coax ends on the right</text><path d="M 183 85 C 243.3 85 313.3 300.6 355 300.6 L 451 300.6 C 492.7 300.6 562.7 85 623 85" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 103 C 243.3 103 313.3 302.2 355 302.2 L 451 302.2 C 492.7 302.2 562.7 103 623 103" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 121 C 243.3 121 313.3 303.8 355 303.8 L 451 303.8 C 492.7 303.8 562.7 121 623 121" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 139 C 243.3 139 313.3 305.4 355 305.4 L 451 305.4 C 492.7 305.4 562.7 139 623 139" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 245 C 243.3 245 313.3 307 355 307 L 451 307 C 492.7 307 562.7 245 623 245" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 263 C 243.3 263 313.3 308.6 355 308.6 L 451 308.6 C 492.7 308.6 562.7 263 623 263" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 379 C 243.3 379 313.3 310.2 355 310.2 L 451 310.2 C 492.7 310.2 562.7 379 623 379" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 397 C 243.3 397 313.3 311.8 355 311.8 L 451 311.8 C 492.7 311.8 562.7 397 623 397" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 513 C 243.3 513 313.3 313.4 355 313.4 L 451 313.4 C 492.7 313.4 562.7 513 623 513" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><rect x="361.1" y="292.8" width="83.8" height="28.4" rx="9.0" style="fill: #0b0c0e; stroke: #5b6270; stroke-width: 1"/><rect x="24" y="64" width="150" height="96" rx="10" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="57" width="44" height="9" rx="3" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">1</text><rect x="171" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">2</text><rect x="171" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">3</text><rect x="171" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">4</text><text x="36" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: start">X834</text><text x="24" y="178" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">2609635-00-F</text><text x="24" y="194" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Black 4-port</text><rect x="24" y="224" width="150" height="70" rx="10" style="fill: #3b82f6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="217" width="44" height="9" rx="3" style="fill: #3b82f6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="242.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="249.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #ffffff; text-anchor: end">1</text><rect x="171" y="260.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="267.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #ffffff; text-anchor: end">2</text><text x="36" y="244" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #ffffff; text-anchor: start">X832</text><text x="24" y="312" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">2609729-00-C</text><text x="24" y="328" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Blue 2-port</text><rect x="24" y="358" width="150" height="70" rx="10" style="fill: #f5f5f5; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="351" width="44" height="9" rx="3" style="fill: #f5f5f5; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="376.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="383.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">1</text><rect x="171" y="394.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="401.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">2</text><text x="36" y="378" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: start">X836</text><text x="24" y="446" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">2621152-00-E</text><text x="24" y="462" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">White 2-port</text><rect x="24" y="492" width="150" height="70" rx="10" style="fill: #3b82f6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="485" width="44" height="9" rx="3" style="fill: #3b82f6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="510.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="517.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #ffffff; text-anchor: end">1</text><text x="36" y="512" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #ffffff; text-anchor: start">X839</text><text x="24" y="580" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Car GPS plug, direct</text><text x="24" y="596" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Blue single</text><rect x="632" y="64" width="150" height="96" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="57" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">L pillar</text><rect x="623" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Main</text><rect x="623" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Backup</text><rect x="623" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">R pillar</text><text x="770" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: end">Body</text><text x="782" y="178" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">Body right cable ends</text><text x="782" y="194" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Two direct, two inline</text><rect x="632" y="224" width="150" height="70" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="217" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="242.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="249.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Cabin</text><rect x="623" y="260.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="267.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Wide</text><text x="770" y="244" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: end">Roof</text><text x="782" y="312" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">Headliner inline X824</text><text x="782" y="328" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Far side: 2609728-00-E</text><rect x="632" y="358" width="150" height="70" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="351" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="376.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="383.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Right</text><rect x="623" y="394.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="401.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Left</text><text x="770" y="378" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: end">Frunk</text><text x="782" y="446" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">Repeater cameras</text><text x="782" y="462" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">X845 right, X844 left</text><rect x="632" y="492" width="150" height="70" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="485" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="510.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="517.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">GPS</text><text x="770" y="512" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: end">GPS</text><text x="782" y="580" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">GPS antenna X822</text><text x="782" y="596" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Existing car coax</text></svg>
<figcaption><em>Coax set. HW4 computer plugs on the left, where each coax ends on the right. Lengths are as Tesla supplies them.</em></figcaption>
</figure>

Tesla lists five camera coax cables in the Model S catalog that line up
with the HW4 plugs by harness name.

| Tesla part number | Catalog name | Price | Where it runs in my plan |
|---|---|---|---|
| 2609635-00-F | Coax cable, body right, all cameras | $6.00 | HW4 X834 to the main and right B-pillar cameras, and to the left B-pillar and backup inlines |
| 2609729-00-C | Coax cable, body left harness to headliner | $25.00 | HW4 X832 to the headliner inline |
| 2609728-00-E | Coax cable, wide and interior camera | $26.00 | Headliner inline to the wide and cabin cameras |
| 2609632-00-B | Coax cable, body left harness, B-pillar camera | $35.00 | Left B-pillar inline to the left camera |
| 2621152-00-E | Coax cable, frunk harness, side repeaters | $50.00 | HW4 X836 to both repeaters |

I'm fairly sure the first, second and last of those match the HW4 plugs,
but I'd confirm each with Tesla parts before ordering or cutting one. I
have no idea yet whether the far ends fit the HW4 cameras or whether the
lengths suit a 2021 body. The backup camera also needs liftgate coax
past its inline, and I haven't worked out which cable does that.

### Camera jumper cables

This was one I really wanted answered. Does Tesla list camera jumper
cables for HW4 cars? None that I found. Here's every jumper I did find
for the Palladium cars, so you can see what's there. They all sit in the
catalog's Coax and Specialty Cables group, next to the camera coax.

| Part number | Description | Price | Catalogs |
|---|---|---|---|
| 1621153-00-A | Jumper, car computer, frunk harness | $20.00 | Model S Feb 2021 to May 2025 |
| 2621153-00-A | Coax cable, frunk harness, Ethernet jumper A | $15.00 | Model S, both |
| 2621153-01-A | Coax cable, frunk harness, Ethernet jumper B | $15.00 | Model S, both |
| 2132209-00-A | Ethernet jumper | $20.00 | Model S and Model X June 2025 |
| 1783315-00-A | Jumper, media control unit RJ45 | $31.00 | Model S and Model X, both |
| 1533065-00-A | Coaxial cable, jumper, MCU to AP ECU | $5.50 | Model S and Model X to May 2025 |
| 2609672-00-B | Jumper A, car computer, frunk harness | $15.00 | Model X, both |
| 2609672-01-B | Jumper B, car computer, frunk harness | $15.00 | Model X, both |

None of them names a camera, and nothing I found adapts HW3 camera coax
to an HW4 computer. The Model X pair (2609672) probably does the same
job as the Model S Ethernet jumpers. The catalog only shows the first 25
results for any search, though, so one could still be hiding in there.

## What doesn't come along

Two things on my car have nowhere to land on HW4. I know HW4 cars have
no ultrasonic sensors. Tesla's 2021 data shows 12 ultrasonic sensor
plugs, and the 2023 build has none, not even an HW4 pin for the
ultrasonic CAN pair. So ultrasonic park assist goes away, and Adapter A
parks that pair. The narrow forward camera's coax has nowhere to go
either, since nothing in Tesla's HW4 data is named for a narrow camera.

## Software is the big unknown

No wiring diagram is going to answer this one. In Tesla's service
manual, a car computer swap is like for like. The Car Computer
Replacement flow in Toolbox backs up the profiles, transfers the
configuration, associates the new computer with the VIN online, runs a
Part Replacement update and restores the profiles. A third-party repair
needs the owner's approval by email plus vehicle security professional
credentials before that associate step. None of the nine procedures in
the manual's car computer section is a conversion, and nothing I read
mentions putting an HW4 computer in an HW3 car, though I never opened
two of the manual's index pages.

So I can't tell you whether Toolbox would associate an HW4 unit with a
VIN built with HW3, or whether a unit out of a 2023 Model X can be
associated with a second car at all. I also don't know what
configuration it'd expect, whether it boots on power alone, or whether
the firmware would drive. Nobody knows yet whether paid FSD carries over
to a computer fitted this way, either.

## What's still open

The open list is long. These are the ones that decide whether this ever
gets built.

| Open item | Where it stands | What settles it |
|---|---|---|
| My unit's connector positions against Tesla's 2023 Model S pages | Unknown | Compare them on the bench |
| How the unit mounts, and whether my body has a spot for HW4's second nut | Unknown, no plate yet | Design the plate |
| Coolant lines for the HW4 ports | Unknown, none designed | Design them |
| HW4 current on each feed | Unknown | Bench power-up, each feed metered |
| Whether Battery Controller X026-2 is live on my car | Unknown | No test yet |
| Whether I need an AP4 Front Controller | Unknown | No test yet |
| Which CAN pairs each unit terminates | Unknown | Unpowered resistance check on both units |
| Supply of the gray HW4 X149 plug and its terminals | Stuck | Natural housing test fit, or a salvage harness |
| Which coax cable carries which HW4 plug | Fairly sure, unconfirmed | Confirm with Tesla parts |
| Which windshield, mirror and camera cover numbers are HW4 | Unknown | Supersession links and an HW4 VIN lookup |
| Whether my B-pillar appliques take HW4 cameras | Unknown | No test yet |
| Whether Toolbox, the firmware and my paid FSD accept it | Unknown | No test yet |

If you add up the Tesla parts on my list at my planned quantities, it
comes to $241.00 at list price, before tax and shipping. That's $69.00
in terminal pigtails and $172.00 for the five coax cables and the two
Ethernet jumpers, and every one of those cables rests on a guess about
which plug it carries. It leaves out the computer, the cameras, the
glass, the mirror and camera pod, the glare shield, the Front
Controller, every non-Tesla part, the mounting plate and the coolant
lines. That's the cheap part. For scale, Tesla lists the HW4 service
computer at $3,310.00, a windshield at $1,238.04 and the bi-camera at
$580.00, and I haven't added up what the whole conversion would cost.

If the HW4 unit won't boot, getting back to HW3 depends on how far I've
gone. Adapter A plugs in between the car's harness and the unit, so it
comes right back out. The Adapter B re-pin, the feed jumper, any
controller re-pins and cutting the plug off the 1783315-00-A jumper all
change wiring that's already on the car. I'll record every original
position, but I don't know whether the car will drive or wake its center
display while the computer won't boot.

Next up is bench work, and most of it doesn't need power. I'll compare
my unit's connector positions with Tesla's 2023 Model S pages first,
since every pin map I've got leans on that. Then I'll measure across
each CAN pair on both units, buzz out the 1783315-00-A jumper and try
its 7-way plug in the HW4 header. The first power-up will be a current
measurement on each feed through separate fused leads, well before the
feed jumper goes anywhere near the car.

Nobody should take this as a parts list yet. The wiring has a plan on
paper, and the mounting plate, the coolant lines, the cameras, the glass
and the software are still a long way off. The quest log is long, and
I'll write each result up here as it comes in. If you've made it this
far, congrats!

Thanks for reading!
