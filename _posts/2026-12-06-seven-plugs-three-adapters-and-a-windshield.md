---
title: "Seven plugs, three adapters and a windshield"
date: 2026-12-06 12:00:00 -0600
categories: [garage]
tags: [garage, research]
description: "Where my HW3 to HW4 research on a 2021 Model S stands, area by area, from the computer's fit, cooling and wiring to what changes under the hood and at every camera. I've marked every claim as fact, supposition or unknown."
---

If you own an HW3 Model S or X with paid FSD, you've probably wondered
what an HW4 computer swap would really take. Mine is a 2021 Model S Long
Range, built September 2021, on HW3 with paid FSD, so I've got the same
stake. When I wrapped up [Running down the clock on
HW3](/garage/running-down-the-clock-on-hw3/) in August, I said that if a
retrofit program ever opened, you could bet I'd document every connector
and part number. I didn't wait for one, and it turns out a Model S has a
lot of connectors.

So, where does that promise stand? I've read the wiring plug by plug
from Tesla's data, and five of the seven multi-pin plugs at the computer
need work. My working sheets put an adapter on the Autopilot plugs,
re-pin the audio plugs, change the computer-end plug on Tesla's
diagnostics jumper and add a feed jumper of two power wires. My notes
assume an AP4 Front Controller (a body controller Tesla's Parts Catalog
marks for Autopilot HW 4 cars) and call for controller re-pins. Tesla's
connector data shows no HW4 pin for the ultrasonic CAN pair, so I expect
to lose ultrasonic park assist, though that last part is only a
supposition. The packaging and cooling problems from August are still
open, with no mounting plate or coolant lines designed, and the software
side is unknown. I know the car will need a new windshield, and my
working sheets assume HW4 cameras on Tesla coax cables.

Every technical claim carries one of four labels. Fact means I read it
in Tesla's Electrical Reference, Parts Catalog or service manual, or a
connector maker's catalog. Supposition means I reasoned it from facts
and nobody has confirmed it, with the number wherever I have an
estimate. Unknown means no source I found answers it, and I name the
test that settles it where there is one. Validated means I've proven it
on a car myself. Where a table says Plan, it's what my notes and working
sheets intend to do, and a plan isn't evidence.

If you want to follow along in [Tesla's Electrical
Reference](https://service.tesla.com/docs/ModelS/ElectricalReference/index.html),
pull SOP14, SOP16 and SOP17 for the 2021, 2023 and 2025 builds. Treating
the 2023 build as the HW4 build is itself a supposition, since I'm going
on its "Autopilot Controller" with power feed pins VBAT-A and VBAT-B and
a start date that fits. My pin maps start from the 2021 build, so I
can't say how much carries over to an HW3 Model X or another build.

My car already has Tesla's Ethernet diagnostics jumper 1783315-00-A and
RJ45 module 1681904-00-A, both from when Tesla's gaming car computer,
1637790-S0-G, went in. The HW4 unit I've got is 1800857-00-F, out of a
2023 Model X. Apart from the Milkweed GPS antenna, which I've already
validated, none of the conversion has been built, fitted or powered yet.

**You're on your own. If you start cutting into your harness off my
working sheets, don't go complaining to me when the car won't wake up.**

## The computer

The first question is whether the HW4 box would bolt into an HW3 car.

### Physical

Here's what Tesla's Parts Catalog lists for car computers, at list price
when I read the catalog on December 6.

| Part number | Catalog description | Price | Catalogs | Where it shows |
|---|---|---|---|---|
| 1637790-S0-G | CAR COMPUTER, LEFT HAND DRIVE, PROVISIONED, GAMING CAR COMPUTER | $2,450.00 | Model S Feb 2021 to May 2025, Model X Mar 2021 to May 2025 | Model S Car Computer group page, position 1, Sold by Tesla, Requires VIN, Security/Theft flag |
| 1800857-S0-J | FUSED, CAR COMPUTER, SERVICE, HARDWARE 4 | $3,310.00 | Model S Feb 2021 to May 2025, Model S June 2025, Model X Mar 2021 to May 2025, Model X June 2025 | Search results only, not printed on either Model S Car Computer group page |
| 1800857-S3-J | FUSED, CAR COMPUTER, SERVICE, HARDWARE 4 | $3,310.00 | Model S Feb 2021 to May 2025, Model X Mar 2021 to May 2025 | Search results only, not printed on either Model S Car Computer group page |

**Fact.** My 1800857-00-F appears in no catalog row I read, and no
search I ran returned it. 1637790-S0-G is the only car computer on that
group page, and its wording names no hardware generation.
**Supposition.** It's also missing from the June 2025 catalog, and it's
the unit in my own HW3 car, so it's probably the HW3-generation
computer. **Unknown.** No page says which cars the 1800857 numbers fit,
how S0 differs from S3, whether either may go into a car built with HW3,
or what FUSED or PROVISIONED means.

**Fact.** Tesla's service manual has a Remove and Install procedure for
each generation, Car Computer (HW3) and Car Computer (HW4). Both reach
the unit behind the front passenger footrest panel, and each
generation's dash insulator page repeats the fasteners. The two
procedures part ways on fasteners, torque and connector layout.

| Item | HW3 page | HW4 page |
|---|---|---|
| Correction code, Remove and Install | 21151001 | 21151031, flagged DRAFT |
| Fasteners | 2 bolts and 1 nut, 10 mm socket | 2 bolts and 2 nuts, 10 mm socket |
| Torque, car computer page | Bolts 7 Nm, nut 8 Nm | Bolts 8 Nm, nuts 7 Nm |
| Torque, dash insulator page | Bolts 7 Nm, nut 8 Nm | Bolts 7 Nm, nuts 8 Nm |
| Gaming MCU connector | 1 | none |
| Connectivity module connector | 1 | 1 |
| LH side connectors | 6 entertainment board, 7 AP board | 7 infotainment board, 5 Autopilot board |
| RH side connectors | 6 entertainment board, 3 AP board | 6 infotainment board, 3 Autopilot board |
| Connectors, my sum | 24 | 22 |
| Connectors, dash insulator page | 22 | 22 |
| Studs or connector IDs named | none | none |

**Fact.** No car computer page treats a mounting bracket as a separate
part to swap. **Supposition.** A nut implies a threaded stud, so the
second HW4 nut suggests one more mount point on an HW4 body. What I
described in August, a different pattern with the HW3 stud sitting about
where it would puncture an HW4 unit, still rests on my word alone, since
the manual's text gives neither the pattern nor the stud position.
**Unknown.** I don't know which HW4 torque is right, or whether a
September 2021 body has that second mount point, and I haven't found a
test for either. How the unit would be fixed in my car isn't settled,
since the mounting plate my notes assume isn't designed. I haven't
compared the two units' outside dimensions, so I can't say whether the
HW4 box fits there at all.

Tesla reuses connector IDs between builds, so "car X149" and "2021 X149"
both mean that plug on my 2021 harness. "HW4 X149" means the plug
Tesla's 2023 build uses at the computer, and a year in front of an ID
means that build's connector.

**Fact.** Neither procedure names a connector, so I can't match Tesla's
counts to connector IDs. Tesla's 2023 connector data has 21 rows for the
computer. Besides the seven multi-pin plugs, they cover four camera and
GPS coax plugs and the four ends of the two Ethernet jumpers linking the
unit's boards. The other six have the same housing and Tesla number on
both builds. My notes call them display coax (X860, X862 and X864), USB
(X803) and LTE and WiFi antenna plugs (X800 and X804). **Supposition.**
Those six should need no change. **Unknown.** Nothing says which HW3
count is right, or which connector ID, if any, is the connectivity
module connector both procedures list. I also don't know whether an HW4
unit has a socket for the HW3 gaming MCU connector, or what happens to
that connector if it doesn't. I haven't found a test for any of these.

**Fact.** Tesla's 2023 build images put HW4 X150 and X456 on the unit's
inboard edge and the other five multi-pin plugs on the outboard edge,
the right A-pillar side. The 2021 images don't draw the unit, and car
X149, X150, X452 and X455 share the frunk harness. **Supposition.** My
notes put car X149 and X150 outboard with the other two frunk harness
plugs, so car X150 is probably the only multi-pin plug that changes
side. That leans on car X452 and X455 sitting outboard, and my notes
give no basis for where those or the other three sit, so that "only" is
the shakiest part.

**Fact.** Tesla marks the unit "locally grounded to chassis" on both
builds. None of the seven multi-pin plugs carries a ground wire
(Rosenberger plugs X860, X862 and X864 each have one on cavity 2).
**Supposition.** That would make the mounting plate the return path for
all supply current. **Unknown.** Whether a plate would carry that
current stays open until one exists, and then the test is a
low-resistance path from case to body.

I matched the 2023 Model X plugs to the 2023 Model S set by housing and
pin names, and every row is a Fact.

| Function | 2023 Model X | 2023 Model S | Housing | Result |
|---|---|---|---|---|
| Autopilot, gray | X120 | X149 | Sumitomo 6098-2769 (Tesla 1626024-01-A) | Same wired cavities and pin names |
| Autopilot, natural | X126 | X150 | Sumitomo 6098-2557 (Tesla 1626024-00-A) | Same wired cavities and pin names |
| MCU power and CAN | X170 | X452 | KSE K20F00711 (Tesla 1645962-00-B) | X adds BDY-CAN_N on 5 and BDY-CAN_P on 6, empty on the S |
| Audio | X171 | X453 | Sumitomo 6098-6203 (Tesla 1043580-00-A) | Same pin names, some terminals and wire sizes differ |
| Audio and data | X174 | X454 | Hirose GT25-16DS-HU (Tesla 1660467-00-A) | Same pin names |
| Diagnostic Ethernet and eCall | X596 | X455 | Amphenol 10155504-A008LF (Tesla 1785479-00-A) | Same wired cavities and pin names |
| Center display | X456 | X456 | X is Hirose GT25-8DS-HU (Tesla 1660464-00-A), S is GT25-8DS-HU/R (Tesla 1614951-00-A) | Same 8 pin names, different housing |

**Fact.** X170 and X171 are power steering (EPAS) plugs in the Model S
data. **Supposition.** A Model X HW4 unit would accept the Model S HW4
plug set. **Unknown.** I don't know whether it expects body CAN on those
two cavities or behaves like a Model S unit once it's in my car. Nothing
I've read explains why the two display plugs carry different part
numbers, so I can't say whether car X456 seats in a Model X unit.

### Cooling

**Fact.** Tesla's two procedures describe two coolant hoses on the car
computer coldplate assembly, and in both you clamp them, release them
over absorbent material, and plug both hoses and the computer. Only the
HW4 page names the two spring locks that hold the hoses on. The HW3 page
adds a pull-push-pull test on each hose coupling, and its Remove steps
are the only ones that take off the rear underhood apron, though the HW4
Install steps put it back. Tesla's HW4 page lists eight coolant tools in
its 19-line Required Tools list, and names two of them as special tools
at the top of the page. Here they are as printed, with the job I'd guess
for each, since no step names a tool number.

| Part number | Name as printed | Likely job, my supposition | Where the HW4 page lists it |
|---|---|---|---|
| 1135762-00-A | Kit, Service Plugs, Cooling Hose | Plugs the two hoses | Special tool and tool list |
| 1119171-00-A | Car Computer Fluid Port Plug | Plugs the coldplate ports | Special tool and tool list |
| 1115177-00-B | PLIERS, HOSE PINCH-OFF, 10" | Clamps the two hoses | Tool list |
| 1050448-00-B | Vacuum Refill Tool | Vacuum refill, named on Tesla's vacuum refill page | Tool list |
| 1130942-00-B | COOLANT RESERVOIR PRESSURE TEST ADAPTER | Refill cap on the coolant bottle | Tool list |
| 1076148-00-A | ASSY, SERVICE BATTERY COOLANT WASTE RESERVOIR | Coolant service | Tool list |
| 1065131-00-A | KIT, BATTERY COOLANT DRAIN & FILL | Coolant service | Tool list |
| 1463565-00-A | TOOL, FLEXIBLE FUNNEL | Coolant top off | Tool list |

**Unknown.** I can't say whether the HW3 page lists the same tools.
**Supposition.** If it does carry fluid port plug 1119171-00-A, the
ports are probably the same size and style on both units. **Unknown.**
Tesla's text gives no port position, spacing or hose length, and the
step photos couldn't be enlarged. I've got nothing that compares the two
units side by side, so what I described in August, HW3's ports close
together near the middle and HW4's spread out to the sides, is still
open. I also don't know whether my car's hoses reach and seal on the HW4
ports, or whether my Model X unit's coldplate matches a Model S one. No
Tesla page I read gives the unit's heat load or coolant flow, and I've
found nothing that says how I'd check any of this. No coolant lines are
designed, and my working sheets leave them out of scope.

### Wiring

I started by counting what plugs into the computer. **Fact.** Tesla's
connector data shows seven multi-pin plugs at the car computer on both
builds. Two keep their housing and pin names, two change only their
pinout, and three change housing.

**Supposition.** Every pin map on my working sheets assumes that my car
matches Tesla's 2021 data and my unit uses Tesla's 2023 Model S pins,
since nothing has been inspected yet.

Here's what each plug carries and what it needs.

| Plug, both builds | What it carries | What it needs | Status |
|---|---|---|---|
| X149 | Autopilot power, CAN, emergency speaker | Changes housing, so Adapter A and the feed jumper | Plan |
| X150 | Autopilot power, CAN | Changes housing, so Adapter A and the feed jumper | Plan |
| X452 | MCU power, vehicle and chassis CAN | Plugs straight in | Supposition |
| X453 | Audio amplifier outputs | Same housing, new pinout, Adapter B | Plan |
| X454 | Audio, A2B, Party CAN, radio Ethernet | Same housing, new pinout, Adapter B | Plan |
| X455 | eCall standby and crash signal, diagnostic Ethernet on the 2023 build | Changes housing, so Adapter C | Plan |
| X456 | Center display I2C and DisplayPort AUX | Plugs straight in on a Model S unit, less certain on my Model X unit | Supposition |

**Unknown.** Nothing I've read says what A2B or Party CAN carry.
**Fact.** In Tesla's data, car X454's Party CAN pair is separate from
car X149's.

Tesla lists these housings on the two builds.

| Plug | 2021 build | 2023 build | Ways, 2021 then 2023 |
|---|---|---|---|
| X149 | Sumitomo 6098-5611 (Tesla 1042614-02-A), blue | Sumitomo 6098-2769 (Tesla 1626024-01-A), gray | 18 then 20 |
| X150 | Sumitomo 6098-4008 (Tesla 1039297-00-A), white | Sumitomo 6098-2557 (Tesla 1626024-00-A), natural | 16 then 20 |
| X452 | KSE K20F00711 (Tesla 1645962-00-B), black | Same part | 10 |
| X453 | Sumitomo 6098-6203 (Tesla 1043580-00-A), white | Same housing | 16 |
| X454 | Hirose GT25-16DS-HU (Tesla 1660467-00-A), black | Same housing | 16 |
| X455 | Amphenol 10142348-004LF (Tesla 1582608-00-A), black | Amphenol 10155504-A008LF (Tesla 1785479-00-A), black | 4 then 8 |
| X456 | Hirose GT25-8DS-HU/R (Tesla 1614951-00-A), black | Same part | 8 |

**Fact.** The three X452 supplies come from the same body controller
pins on both builds, Front Controller X012-4 and X011-3 and Battery
Controller X022-4.

**Adapter A.** The plan for the Autopilot plugs is ten signal wires in
five twisted pairs of 0.35 mm² wire, from two car-end male housings, A1
for car X150 and A2 for car X149, to the two HW4 plugs. Both HW4 supply
pins get new wires from the feed jumper instead, so Adapter A carries no
power. **Unknown.** I don't know which Battery Controller output is live
for the feed jumper or how much current each feed draws, though a bench
measurement on each feed would settle the current.

My working sheets draw Adapter A like this, and for position on a real
plug, go by the numbers molded on each housing.

<figure class="schematic" style="overflow-x:auto">
<svg viewBox="0 0 806 530" role="img" aria-label="Adapter A harness: two car-end males on the left, two HW4 plugs on the right" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;min-width:560px"><rect x="0" y="0" width="806" height="530" rx="14" style="fill: #14161a; stroke: #2a2e35; stroke-width: 1"/><text x="24" y="32" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 600; fill: #b3b9c2; text-anchor: start">Adapter A harness: two car-end males on the left, two HW4 plugs on the right</text><path d="M 183 121 C 243.3 121 313.3 262.2 355 262.2 L 451 262.2 C 492.7 262.2 562.7 103 623 103" style="fill: none; stroke: #30a46c; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 121 C 243.3 121 313.3 262.2 355 262.2 L 451 262.2 C 492.7 262.2 562.7 103 623 103" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 139 C 243.3 139 313.3 263.8 355 263.8 L 451 263.8 C 492.7 263.8 562.7 121 623 121" style="fill: none; stroke: #30a46c; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 157 C 243.3 157 313.3 265.4 355 265.4 L 451 265.4 C 492.7 265.4 562.7 157 623 157" style="fill: none; stroke: #8d5a36; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 157 C 243.3 157 313.3 265.4 355 265.4 L 451 265.4 C 492.7 265.4 562.7 157 623 157" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 175 C 243.3 175 313.3 267 355 267 L 451 267 C 492.7 267 562.7 175 623 175" style="fill: none; stroke: #8d5a36; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 103 C 243.3 103 313.3 268.6 355 268.6 L 451 268.6 C 492.7 268.6 562.7 353 623 353" style="fill: none; stroke: #3b82f6; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 103 C 243.3 103 313.3 268.6 355 268.6 L 451 268.6 C 492.7 268.6 562.7 353 623 353" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 85 C 243.3 85 313.3 270.2 355 270.2 L 451 270.2 C 492.7 270.2 562.7 371 623 371" style="fill: none; stroke: #3b82f6; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 299 C 243.3 299 313.3 271.8 355 271.8 L 451 271.8 C 492.7 271.8 562.7 317 623 317" style="fill: none; stroke: #f5d90a; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 299 C 243.3 299 313.3 271.8 355 271.8 L 451 271.8 C 492.7 271.8 562.7 317 623 317" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 317 C 243.3 317 313.3 273.4 355 273.4 L 451 273.4 C 492.7 273.4 562.7 335 623 335" style="fill: none; stroke: #f5d90a; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 281 C 243.3 281 313.3 275 355 275 L 451 275 C 492.7 275 562.7 193 623 193" style="fill: none; stroke: #8e4ec6; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 335 C 243.3 335 313.3 276.6 355 276.6 L 451 276.6 C 492.7 276.6 562.7 139 623 139" style="fill: none; stroke: #30a46c; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 441 C 243.3 441 313.3 278.2 355 278.2 L 451 278.2 C 492.7 278.2 562.7 85 623 85" style="fill: none; stroke: #e5484d; stroke-width: 5; stroke-linecap: round"/><path d="M 183 459 C 243.3 459 313.3 279.8 355 279.8 L 451 279.8 C 492.7 279.8 562.7 299 623 299" style="fill: none; stroke: #e5484d; stroke-width: 5; stroke-linecap: round"/><rect x="361.1" y="254.4" width="83.8" height="33.2" rx="9.0" style="fill: #0b0c0e; stroke: #5b6270; stroke-width: 1"/><rect x="24" y="64" width="150" height="132" rx="10" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="57" width="44" height="9" rx="3" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">6</text><rect x="171" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">7</text><rect x="171" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">9</text><rect x="171" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">10</text><rect x="171" y="154.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="161.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">11</text><rect x="171" y="172.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="179.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">12</text><text x="36" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: start">A1</text><text x="24" y="214" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">6098-7336, accepts car X150</text><text x="24" y="230" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Cavities 1 and 2 parked</text><rect x="24" y="260" width="150" height="96" rx="10" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="253" width="44" height="9" rx="3" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="278.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="285.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">1</text><rect x="171" y="296.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="303.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">5</text><rect x="171" y="314.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="321.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">6</text><rect x="171" y="332.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="339.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">11</text><text x="36" y="280" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: start">A2</text><text x="24" y="374" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">6098-5594, accepts car X149</text><text x="24" y="390" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Pending the key check</text><rect x="24" y="420" width="150" height="70" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="413" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="438.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="445.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">F1</text><rect x="171" y="456.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="463.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">F2</text><text x="36" y="440" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: start">F</text><text x="24" y="508" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Feed jumper</text><text x="24" y="524" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Two 4.0 mm² wires</text><rect x="632" y="64" width="150" height="150" rx="10" style="fill: #9ba1a6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="57" width="44" height="9" rx="3" style="fill: #9ba1a6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">1</text><rect x="623" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">3</text><rect x="623" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">4</text><rect x="623" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">11</text><rect x="623" y="154.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="161.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">12</text><rect x="623" y="172.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="179.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">13</text><rect x="623" y="190.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="197.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">20</text><text x="770" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: end">X149</text><text x="782" y="232" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X149, 6098-2769</text><text x="782" y="248" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Gray, power end of the unit</text><rect x="632" y="278" width="150" height="114" rx="10" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="271" width="44" height="9" rx="3" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="296.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="303.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">1</text><rect x="623" y="314.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="321.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">15</text><rect x="623" y="332.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="339.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">16</text><rect x="623" y="350.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="357.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">17</text><rect x="623" y="368.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="375.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">18</text><text x="770" y="298" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: end">X150</text><text x="782" y="410" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X150, 6098-2557</text><text x="782" y="426" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Natural, camera end of the unit</text></svg>
<figcaption><em>Adapter A. Two car-end males on the left, the two HW4 plugs on the right. Power arrives on the feed jumper. The bundle is taped and its length gets set on the bench.</em></figcaption>
</figure>

My notes and working sheets list these Adapter A parts, at the prices I
read on December 6.

| Part | Part number | Qty | Where found | Status |
|---|---|---|---|---|
| A1, male 16-way, accepts car X150 | Sumitomo 6098-7336 | 1 | Listed at hi-1000ec, $8.04, 155 in stock, terminals separate | Mate is Fact, listing Supposition, about 90% |
| A2, male 18-way, for car X149 | Sumitomo 6098-5594 (Tesla 1042613-00-A) | 1 | Listed by an eBay seller in the United States, 2 for $11.99 | Unknown until the key check |
| A2 fallback, board header | Sumitomo 6098-6212 or 6098-6885 | n/a | No listing found | Plan |
| HW4 X149, gray | Sumitomo 6098-2769 (Tesla 1626024-01-A) | 1 | TTI, quote only, 20 week lead time, not cancellable | Part is Fact, price and supply Unknown |
| HW4 X150, natural | Sumitomo 6098-2557 (Tesla 1626024-00-A) | 1 | Listed at Auto-Click UK, £3.25, housing only | Part is Fact, listing Supposition |
| Second source for both HW4 plugs | Sumitomo 6099-0400 (natural) and 6099-0401 (gray) | n/a | Cut from a Model 3 or Model Y HW4 harness | Supposition, about 65% that the header is the same |
| Male terminal, 0.64 mm | Sumitomo 8100-3623 | 8, or 10 with the resistor | Tesla pigtail 1099529-00-A, $5.00 each | Fact for part and price, Plan for quantity |
| Male terminal, 1.5 mm, A2 cavities 1 and 11 | Sumitomo 8230-4925 | 2 | Tesla pigtail 2187342-00-A, $1.00 each | Fact for part and price, Plan for quantity |
| Female terminal, 1.0 mm, HW4 signal cavities | Sumitomo 8100-2730 | 10 | No Tesla pigtail, no seller found | Unknown |
| Resistor, 120 Ω, 0.25 W | Generic | 1 | Only if the HW3 unit terminated the ultrasonic CAN | Unknown until measured |
| Wire, 0.35 mm² thin-wall | Automotive | 5 pairs | Length set on the bench | Plan, length Unknown until measured |
| Ready-made HW4 pigtail or HW3 to HW4 kit | None found | n/a | Not found as of December 6 | Unknown |

In the pin map, the pins, colors and pin names are Tesla's data and the
joins are my plan.

| Signal | Car pin | Car wire | HW4 pin | HW4 pin name |
|---|---|---|---|---|
| Chassis CAN high | Car X150-9 | Green/white | HW4 X149-3 | CH-CAN-H-Ex |
| Chassis CAN low | Car X150-10 | Green | HW4 X149-4 | CH-CAN-L-Ex |
| Vehicle CAN high | Car X150-11 | Brown/white | HW4 X149-12 | VH-CAN-H-Ex |
| Vehicle CAN low | Car X150-12 | Brown | HW4 X149-13 | VH-CAN-L-Ex |
| Radar CAN high | Car X150-7 | Blue/white | HW4 X150-17 | PRIMARY-RADAR-CAN-H-Ex |
| Radar CAN low | Car X150-6 | Blue | HW4 X150-18 | PRIMARY-RADAR-CAN-L-Ex |
| Party CAN high | Car X149-5 | Yellow/white | HW4 X150-15 | PARTY-CAN-H-Ex |
| Party CAN low | Car X149-6 | Yellow | HW4 X150-16 | PARTY-CAN-L-Ex |
| Emergency speaker positive | Car X149-1 | Violet | HW4 X149-20 | EMERG-AUD-OUT_P |
| Emergency speaker negative | Car X149-11 | Green | HW4 X149-11 | EMERG-AUD-OUT_N |
| Ultrasonic CAN high | Car X150-1 | Violet | none, parked at A1-1 | none |
| Ultrasonic CAN low | Car X150-2 | Red | none, parked at A1-2 | none |
| Old feed AUTOPILOT_2 | Car X150-4, car X150-5, car X150-13 | Violet, 0.5 mm² each | none, cavities left empty | none |
| Old feed AUTOPILOT_1 | Car X149-9 | Brown, 2.0 mm² | none, cavity left empty | none |
| Pair Tesla lists as not drawn | Car X150-3 and car X150-8 | Yellow/white and white, 0.35 mm² | none, A1-3 and A1-8 not used | none |
| Radar Ethernet | none in my plan | n/a | HW4 X149-5 and HW4 X149-6, left empty | AP-RADAR-100BT1_P and AP-RADAR-100BT1_N |

**Supposition.** The joins go by pin name, so I'm assuming each car pair
is the bus its HW4 pin expects. I trust vehicle CAN least, since its
circuit IDs differ between builds. **Unknown.** I don't know which unit
terminates which CAN pair, and an unpowered resistance reading across
each pair on both units' headers would settle it. The Party CAN pair
also depends on whether an AP4 Front Controller, if my car gets one,
still bridges Party CAN at X011-11 and X011-12, and a continuity check
on that controller's X011 header before install settles it. My notes tie
the emergency speaker pair to option DRLH and not ECALL, so I'll check
my car's optional wires for it.

**Fact.** Tesla's 2021 data lists two wires at car X150-3 and car X150-8
as not drawn, running to X966M cavities 9 and 10, the inline that
carries the radar Ethernet pair on the 2023 build. Tesla's 2025 build
data leaves HW4 X149-5 and HW4 X149-6 empty too. **Unknown.** I don't
know whether my car has those two wires or what Tesla's not-drawn
marking means, and nothing I've read says how an HW4 unit behaves
without the radar Ethernet link.

**Fact.** Tesla's 2021 data uses Sumitomo 6098-5594 (Tesla 1042613-00-A)
as inline connector X982M. **Unknown.** I've made 6098-5594 my candidate
for the blue car X149 plug, since car X149 (Tesla 1042614-02-A) shares a
Tesla base number with X982F (Tesla 1042614-00-A), though the colors may
be keyed differently. The first check compares the key ribs and slots on
car X149 with those on X982F (Sumitomo 6098-5604), the usual mate for
6098-5594.

**Unknown.** With the gray 6098-2769 quote only and no seller found for
terminal 8100-2730, neither HW4 plug of Adapter A can be built as drawn.
If the natural 6098-2557 that HW4 X150 uses enters the gray header, it
could stand in for the gray housing (a test fit would show that), though
I'd still be missing the terminal. My notes also suggest cutting the
gray plug from a salvage HW4 Model S frunk harness (3486408).
**Unknown.** Two CAN-access harnesses on xnor.shop, one for HW4 cars and
one for the HW3 Model S, are both sold out. The listings don't say which
connectors they use or whether they pass through at the computer, and
asking the seller would settle it.

**Adapter B.** The audio plugs keep their housings, which makes them
look like the easy pair until you read the pinout. **Fact.** In Tesla's
2021 data, car X453 and car X454 hold 32 wires, 24 speaker wires and 8
data wires, with the data wires all in car X454. In Tesla's 2023 data,
22 of the 24 speaker wires sit on a different pin, 18 inside their own
plug and 4 in the other plug. The other 2 speaker wires and the 8 data
wires keep their pin. I re-checked all 32 rows against Tesla's connector
data on December 6, and they held up. Tesla's 2021 data labels the radio
Ethernet wire at car X454-12 CAU20-B, the same circuit ID it gives car
X454-2. The 2022 and 2023 builds and the wire's far end call it CAU51-A,
so I matched that row by pin name.

My working sheets draw the 32-wire map as the plug-in adapter.

<figure class="schematic" style="overflow-x:auto">
<svg viewBox="0 0 806 792" role="img" aria-label="Adapter B harness: car-end mates on the left, HW4 plugs on the right" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;min-width:560px"><rect x="0" y="0" width="806" height="792" rx="14" style="fill: #14161a; stroke: #2a2e35; stroke-width: 1"/><text x="24" y="32" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 600; fill: #b3b9c2; text-anchor: start">Adapter B harness: car-end mates on the left, HW4 plugs on the right</text><path d="M 183 85 C 243.3 85 313.3 377.2 355 377.2 L 451 377.2 C 492.7 377.2 562.7 229 623 229" style="fill: none; stroke: #f5f5f5; stroke-width: 2; stroke-linecap: round"/><path d="M 183 103 C 243.3 103 313.3 378.8 355 378.8 L 451 378.8 C 492.7 378.8 562.7 247 623 247" style="fill: none; stroke: #3b82f6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 121 C 243.3 121 313.3 380.4 355 380.4 L 451 380.4 C 492.7 380.4 562.7 193 623 193" style="fill: none; stroke: #9ba1a6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 139 C 243.3 139 313.3 382 355 382 L 451 382 C 492.7 382 562.7 211 623 211" style="fill: none; stroke: #e5484d; stroke-width: 2; stroke-linecap: round"/><path d="M 183 157 C 243.3 157 313.3 383.6 355 383.6 L 451 383.6 C 492.7 383.6 562.7 265 623 265" style="fill: none; stroke: #30a46c; stroke-width: 2; stroke-linecap: round"/><path d="M 183 175 C 243.3 175 313.3 385.2 355 385.2 L 451 385.2 C 492.7 385.2 562.7 283 623 283" style="fill: none; stroke: #9ba1a6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 193 C 243.3 193 313.3 386.8 355 386.8 L 451 386.8 C 492.7 386.8 562.7 139 623 139" style="fill: none; stroke: #8d5a36; stroke-width: 2; stroke-linecap: round"/><path d="M 183 211 C 243.3 211 313.3 388.4 355 388.4 L 451 388.4 C 492.7 388.4 562.7 121 623 121" style="fill: none; stroke: #3b82f6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 229 C 243.3 229 313.3 390 355 390 L 451 390 C 492.7 390 562.7 355 623 355" style="fill: none; stroke: #8e4ec6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 247 C 243.3 247 313.3 391.6 355 391.6 L 451 391.6 C 492.7 391.6 562.7 337 623 337" style="fill: none; stroke: #30a46c; stroke-width: 2; stroke-linecap: round"/><path d="M 183 265 C 243.3 265 313.3 393.2 355 393.2 L 451 393.2 C 492.7 393.2 562.7 677 623 677" style="fill: none; stroke: #3b82f6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 283 C 243.3 283 313.3 394.8 355 394.8 L 451 394.8 C 492.7 394.8 562.7 695 623 695" style="fill: none; stroke: #f5f5f5; stroke-width: 2; stroke-linecap: round"/><path d="M 183 301 C 243.3 301 313.3 396.4 355 396.4 L 451 396.4 C 492.7 396.4 562.7 301 623 301" style="fill: none; stroke: #8d5a36; stroke-width: 2; stroke-linecap: round"/><path d="M 183 319 C 243.3 319 313.3 398 355 398 L 451 398 C 492.7 398 562.7 319 623 319" style="fill: none; stroke: #f5d90a; stroke-width: 2; stroke-linecap: round"/><path d="M 183 337 C 243.3 337 313.3 399.6 355 399.6 L 451 399.6 C 492.7 399.6 562.7 157 623 157" style="fill: none; stroke: #f5f5f5; stroke-width: 2; stroke-linecap: round"/><path d="M 183 355 C 243.3 355 313.3 401.2 355 401.2 L 451 401.2 C 492.7 401.2 562.7 175 623 175" style="fill: none; stroke: #e5484d; stroke-width: 2; stroke-linecap: round"/><path d="M 183 461 C 243.3 461 313.3 402.8 355 402.8 L 451 402.8 C 492.7 402.8 562.7 461 623 461" style="fill: none; stroke: #f5f5f5; stroke-width: 2; stroke-linecap: round"/><path d="M 183 479 C 243.3 479 313.3 404.4 355 404.4 L 451 404.4 C 492.7 404.4 562.7 479 623 479" style="fill: none; stroke: #e5484d; stroke-width: 2; stroke-linecap: round"/><path d="M 183 497 C 243.3 497 313.3 406 355 406 L 451 406 C 492.7 406 562.7 103 623 103" style="fill: none; stroke: #30a46c; stroke-width: 2; stroke-linecap: round"/><path d="M 183 515 C 243.3 515 313.3 407.6 355 407.6 L 451 407.6 C 492.7 407.6 562.7 85 623 85" style="fill: none; stroke: #3b82f6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 533 C 243.3 533 313.3 409.2 355 409.2 L 451 409.2 C 492.7 409.2 562.7 533 623 533" style="fill: none; stroke: #f5d90a; stroke-width: 2; stroke-linecap: round"/><path d="M 183 533 C 243.3 533 313.3 409.2 355 409.2 L 451 409.2 C 492.7 409.2 562.7 533 623 533" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 551 C 243.3 551 313.3 410.8 355 410.8 L 451 410.8 C 492.7 410.8 562.7 551 623 551" style="fill: none; stroke: #f5d90a; stroke-width: 2; stroke-linecap: round"/><path d="M 183 569 C 243.3 569 313.3 412.4 355 412.4 L 451 412.4 C 492.7 412.4 562.7 515 623 515" style="fill: none; stroke: #e5484d; stroke-width: 2; stroke-linecap: round"/><path d="M 183 587 C 243.3 587 313.3 414 355 414 L 451 414 C 492.7 414 562.7 497 623 497" style="fill: none; stroke: #6b7280; stroke-width: 2; stroke-linecap: round"/><path d="M 183 605 C 243.3 605 313.3 415.6 355 415.6 L 451 415.6 C 492.7 415.6 562.7 623 623 623" style="fill: none; stroke: #f5d90a; stroke-width: 2; stroke-linecap: round"/><path d="M 183 623 C 243.3 623 313.3 417.2 355 417.2 L 451 417.2 C 492.7 417.2 562.7 605 623 605" style="fill: none; stroke: #8e4ec6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 641 C 243.3 641 313.3 418.8 355 418.8 L 451 418.8 C 492.7 418.8 562.7 641 623 641" style="fill: none; stroke: #9ba1a6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 659 C 243.3 659 313.3 420.4 355 420.4 L 451 420.4 C 492.7 420.4 562.7 659 623 659" style="fill: none; stroke: #f5f5f5; stroke-width: 2; stroke-linecap: round"/><path d="M 183 677 C 243.3 677 313.3 422 355 422 L 451 422 C 492.7 422 562.7 587 623 587" style="fill: none; stroke: #8d5a36; stroke-width: 2; stroke-linecap: round"/><path d="M 183 695 C 243.3 695 313.3 423.6 355 423.6 L 451 423.6 C 492.7 423.6 562.7 569 623 569" style="fill: none; stroke: #3b82f6; stroke-width: 2; stroke-linecap: round"/><path d="M 183 713 C 243.3 713 313.3 425.2 355 425.2 L 451 425.2 C 492.7 425.2 562.7 713 623 713" style="fill: none; stroke: #f5f5f5; stroke-width: 2; stroke-linecap: round"/><path d="M 183 731 C 243.3 731 313.3 426.8 355 426.8 L 451 426.8 C 492.7 426.8 562.7 731 623 731" style="fill: none; stroke: #8e4ec6; stroke-width: 2; stroke-linecap: round"/><rect x="361.1" y="369.4" width="83.8" height="65.2" rx="9.0" style="fill: #0b0c0e; stroke: #5b6270; stroke-width: 1"/><rect x="24" y="64" width="150" height="312" rx="10" style="fill: #f5f5f5; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="57" width="44" height="9" rx="3" style="fill: #f5f5f5; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">1</text><rect x="171" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">2</text><rect x="171" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">3</text><rect x="171" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">4</text><rect x="171" y="154.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="161.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">5</text><rect x="171" y="172.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="179.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">6</text><rect x="171" y="190.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="197.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">7</text><rect x="171" y="208.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="215.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">8</text><rect x="171" y="226.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="233.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">9</text><rect x="171" y="244.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="251.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">10</text><rect x="171" y="262.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="269.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">11</text><rect x="171" y="280.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="287.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">12</text><rect x="171" y="298.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="305.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">13</text><rect x="171" y="316.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="323.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">14</text><rect x="171" y="334.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="341.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">15</text><rect x="171" y="352.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="359.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">16</text><text x="36" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: start">B1</text><text x="24" y="394" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Mate for car X453</text><text x="24" y="410" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Part not identified</text><rect x="24" y="440" width="150" height="312" rx="10" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="433" width="44" height="9" rx="3" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="458.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="465.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">1</text><rect x="171" y="476.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="483.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">2</text><rect x="171" y="494.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="501.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">3</text><rect x="171" y="512.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="519.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">4</text><rect x="171" y="530.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="537.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">5</text><rect x="171" y="548.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="555.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">6</text><rect x="171" y="566.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="573.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">7</text><rect x="171" y="584.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="591.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">8</text><rect x="171" y="602.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="609.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">9</text><rect x="171" y="620.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="627.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">10</text><rect x="171" y="638.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="645.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">11</text><rect x="171" y="656.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="663.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">12</text><rect x="171" y="674.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="681.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">13</text><rect x="171" y="692.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="699.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">14</text><rect x="171" y="710.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="717.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">15</text><rect x="171" y="728.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="735.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">16</text><text x="36" y="460" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: start">B2</text><text x="24" y="770" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Mate for car X454</text><text x="24" y="786" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Hirose GT25-16DP-2.2V</text><rect x="632" y="64" width="150" height="312" rx="10" style="fill: #f5f5f5; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="57" width="44" height="9" rx="3" style="fill: #f5f5f5; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">1</text><rect x="623" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">2</text><rect x="623" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">3</text><rect x="623" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">4</text><rect x="623" y="154.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="161.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">5</text><rect x="623" y="172.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="179.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">6</text><rect x="623" y="190.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="197.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">7</text><rect x="623" y="208.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="215.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">8</text><rect x="623" y="226.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="233.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">9</text><rect x="623" y="244.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="251.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">10</text><rect x="623" y="262.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="269.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">11</text><rect x="623" y="280.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="287.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">12</text><rect x="623" y="298.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="305.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">13</text><rect x="623" y="316.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="323.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">14</text><rect x="623" y="334.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="341.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">15</text><rect x="623" y="352.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="359.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">16</text><text x="770" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: end">X453</text><text x="782" y="394" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X453, Sumitomo 6098-6203</text><text x="782" y="410" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">White</text><rect x="632" y="440" width="150" height="312" rx="10" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="433" width="44" height="9" rx="3" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="458.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="465.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">1</text><rect x="623" y="476.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="483.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">2</text><rect x="623" y="494.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="501.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">3</text><rect x="623" y="512.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="519.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">4</text><rect x="623" y="530.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="537.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">5</text><rect x="623" y="548.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="555.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">6</text><rect x="623" y="566.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="573.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">7</text><rect x="623" y="584.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="591.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">8</text><rect x="623" y="602.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="609.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">9</text><rect x="623" y="620.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="627.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">10</text><rect x="623" y="638.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="645.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">11</text><rect x="623" y="656.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="663.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">12</text><rect x="623" y="674.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="681.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">13</text><rect x="623" y="692.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="699.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">14</text><rect x="623" y="710.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="717.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">15</text><rect x="623" y="728.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="735.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">16</text><text x="770" y="460" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: end">X454</text><text x="782" y="770" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X454, Hirose GT25-16DS-HU</text><text x="782" y="786" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Black</text></svg>
<figcaption><em>Adapter B, drawn as the plug-in build. The mate for the car's X453 plug is the part I haven't found. Taped bundle, length set on the bench.</em></figcaption>
</figure>

These four wires change plug, so each needs the other housing's
terminal.

| Wire | Circuit | Car pin and wire, 2021 data | HW4 pin | New terminal |
|---|---|---|---|---|
| Pedestrian speaker positive | AUD44 | Car X453-11, blue 0.5 mm² | HW4 X454-13 | Hirose GT25H-2024SCF |
| Pedestrian speaker negative | AUD45 | Car X453-12, white 0.5 mm² | HW4 X454-14 | Hirose GT25H-2024SCF |
| Headliner front right positive | AUD42 | Car X454-4, blue 0.5 mm² | HW4 X453-1 | Sumitomo 8240-0215 |
| Headliner front right negative | AUD43 | Car X454-3, green 0.5 mm² | HW4 X453-2 | Sumitomo 8240-0215 |

A re-pin applies the same map inside the car's own two plugs, with four
Tesla pigtails for the wires that change plug. It's the route my working
sheets carry. **Unknown.** Nothing in my notes or sheets covers the
pigtails' lead size or stock, how they join the car wire, how to release
terminals or how to check a finished re-pin. Adapter A's unpowered
resistance check also settles Party CAN termination on car X454.

The two routes need these Adapter B parts, at the prices I read on
December 6.

| Route | Part | Part number | Qty and where found | Status |
|---|---|---|---|---|
| Re-pin | Pigtails for the two wires moving into car X454 | Hirose GT25H-2024SCF (Tesla 2026190-00-A) | 2, Tesla pigtail, $4.00 each | Fact for part and price, Plan for quantity |
| Re-pin | Pigtails for the two wires moving into car X453 | Sumitomo 8240-0215 (Tesla 2187340-00-A) | 2, Tesla pigtail, $4.50 each | Fact for part and price, Plan for quantity |
| Re-pin | Terminals that move within their own plug | Existing terminals stay on their wires | 18 | Plan |
| Re-pin | Mating part | None needed | 0 | Plan |
| Plug-in | B1, accepts car X453 | Not identified | 1, none found apart from the header on a scrap HW3 computer | Unknown |
| Plug-in | B2, accepts car X454 | Hirose GT25-16DP-2.2V | 1, Hirose catalog board header, stock not checked | Supposition |
| Plug-in | HW4 X453 plug | Sumitomo 6098-6203 (Tesla 1043580-00-A) | 1, TTI out of stock at an order quantity of 1,000, AliExpress listing at 10 for $14.72 | Part is Fact, sourcing Supposition |
| Plug-in | HW4 X454 plug | Hirose GT25-16DS-HU (Tesla 1660467-00-A) | 1, Mouser and DigiKey listings on my sheets, no price or stock | Part is Fact, sourcing Supposition |
| Plug-in | Terminals for HW4 X453 | Sumitomo 8240-0215, and Tesla uses 8240-0213 on the 1.00 mm² front left door pair (HW4 X453-9 and X453-10) | 16 on my sheets, Tesla pigtail 2187340-00-A at $4.50 each for 8240-0215, none listed for 8240-0213 | Plan |
| Plug-in | Terminals for HW4 X454 | Hirose GT25H-2024SCF | 16, Tesla pigtail 2026190-00-A at $4.00 each | Plan |

**Adapter C.** It starts from the Ethernet diagnostics jumper
1783315-00-A and RJ45 module 1681904-00-A that are already on my car.
**Fact.** In Tesla's 2021 data, car X455 is a 4-way plug with two wires,
eCall standby power and the crash signal, both under option code ECALL.
Tesla's service manual has an Ethernet Diagnostics Retrofit (HW3 Model S
only) section that lists both parts and connects the jumper to X455 on
the computer. My notes add that the car's X455 plug goes into the
jumper's box and the jumper's other end to the RJ45 module.
**Supposition.** A North American car may have neither eCall wire, and
checking the car's optional wires would settle it.

The plan changes only the jumper's computer end, a 7-way plug where HW4
takes an 8-way. **Fact.** Tesla's factory 7-way plug at X455 on the 2022
build (SOP15 in Tesla's data) and the 8-way HW4 X455 carry the same six
circuits on the same cavities, with different plug bodies and terminals.
**Supposition.** Tesla doesn't publish the jumper's pinout, so I've
taken it from that factory harness, and I'd put that at about 95%. If it
holds, Adapter C is a plug change only, and buzzing the jumper out
against the cavity table is how I'll find out.

Adapter C is drawn from my working sheets too.

<figure class="schematic" style="overflow-x:auto">
<svg viewBox="0 0 806 236" role="img" aria-label="Adapter C: the jumper&#x27;s computer end re-terminated with the 8-way plug" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;min-width:560px"><rect x="0" y="0" width="806" height="236" rx="14" style="fill: #14161a; stroke: #2a2e35; stroke-width: 1"/><text x="24" y="32" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 600; fill: #b3b9c2; text-anchor: start">Adapter C: the jumper&#x27;s computer end re-terminated with the 8-way plug</text><path d="M 183 85 C 243.3 85 313.3 120 355 120 L 451 120 C 492.7 120 562.7 85 623 85" style="fill: none; stroke: #30a46c; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 103 C 243.3 103 313.3 121.6 355 121.6 L 451 121.6 C 492.7 121.6 562.7 103 623 103" style="fill: none; stroke: #f5d90a; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 103 C 243.3 103 313.3 121.6 355 121.6 L 451 121.6 C 492.7 121.6 562.7 103 623 103" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 121 C 243.3 121 313.3 123.2 355 123.2 L 451 123.2 C 492.7 123.2 562.7 121 623 121" style="fill: none; stroke: #f5d90a; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 139 C 243.3 139 313.3 124.8 355 124.8 L 451 124.8 C 492.7 124.8 562.7 139 623 139" style="fill: none; stroke: #30a46c; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 139 C 243.3 139 313.3 124.8 355 124.8 L 451 124.8 C 492.7 124.8 562.7 139 623 139" style="fill: none; stroke: #f5f5f5; stroke-width: 1; stroke-dasharray: 5 9; stroke-linecap: butt"/><path d="M 183 157 C 243.3 157 313.3 126.4 355 126.4 L 451 126.4 C 492.7 126.4 562.7 157 623 157" style="fill: none; stroke: #f5d90a; stroke-width: 2.5; stroke-linecap: round"/><path d="M 183 175 C 243.3 175 313.3 128 355 128 L 451 128 C 492.7 128 562.7 175 623 175" style="fill: none; stroke: #8e4ec6; stroke-width: 2.5; stroke-linecap: round"/><rect x="361.1" y="112.2" width="83.8" height="23.6" rx="9.0" style="fill: #0b0c0e; stroke: #5b6270; stroke-width: 1"/><rect x="24" y="64" width="150" height="132" rx="10" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="57" width="44" height="9" rx="3" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">1</text><rect x="171" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">2</text><rect x="171" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">4</text><rect x="171" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">5</text><rect x="171" y="154.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="161.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">6</text><rect x="171" y="172.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="179.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">7</text><text x="36" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: start">J</text><text x="24" y="214" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Tesla jumper 1783315-00-A</text><text x="24" y="230" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Jumper box and RJ45 lead not shown</text><rect x="632" y="64" width="150" height="132" rx="10" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="57" width="44" height="9" rx="3" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">1</text><rect x="623" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">2</text><rect x="623" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">4</text><rect x="623" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">5</text><rect x="623" y="154.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="161.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">6</text><rect x="623" y="172.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="179.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">7</text><text x="770" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: end">X455</text><text x="782" y="214" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X455, Amphenol 10155504-A008LF</text><text x="782" y="230" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Black, 8-way</text></svg>
<figcaption><em>Adapter C. The computer end of Tesla's jumper 1783315-00-A re-terminated with the 8-way plug. The jumper's own lead is used, so no length is added.</em></figcaption>
</figure>

My notes and working sheets carry these Adapter C parts, with listings
as I read them on December 6.

| Part | Part number | Qty | Where found | Status |
|---|---|---|---|---|
| Ethernet diagnostics jumper | Tesla 1783315-00-A | n/a | On the car, list price $31.00 if a spare is wanted | Part and price are Fact, on the car per my notes |
| RJ45 module | Tesla 1681904-00-A | n/a | On the car, no catalog price found | Part is Fact, on the car per my notes |
| Car X455 plug, 4-way | Amphenol 10142348-004LF (Tesla 1582608-00-A) | n/a | On the car, stays in the jumper box | Part is Fact, staying in the jumper box is Plan |
| Jumper plug at the computer end, 7-way | Amphenol 10142348-007LF type, terminal 10141272-111LF | n/a | On the jumper, type taken from Tesla's factory harness | Supposition |
| HW4 X455 plug, 8-way, the fallback | Amphenol 10155504-A008LF (Tesla 1785479-00-A) | 1 | RS in packs of 5 at about £1.23 each, element14 China 4 in stock, DigiKey 16 to 18 week lead time | Part is Fact, listings Supposition |
| Terminal for the 8-way plug | Amphenol 10155447-111LF | 6 | Farnell cut tape from €0.175, RS has stock but sells from 500 | Part is Fact, listings Supposition |
| Ready-made HW4 X455 pigtail | None found | n/a | Not found for sale as of December 6 | Unknown |

The six circuits line up by cavity like this, and the jumper column
rests on the pinout supposition.

| Signal | Pin name | Car X455 cavity | Jumper 7-way cavity | HW4 X455 cavity |
|---|---|---|---|---|
| Diagnostic Ethernet RX negative | DIAG-ETH-RX_N | none | 1 | 1 |
| Diagnostic Ethernet TX positive | DIAG-ETH-TX_P | none | 2 | 2 |
| eCall standby power | PSTANDBY-HV-SUP | 1 | 4 | 4 |
| Diagnostic Ethernet RX positive | DIAG-ETH-RX_P | none | 5 | 5 |
| Diagnostic Ethernet TX negative | DIAG-ETH-TX_N | none | 6 | 6 |
| Crash signal from the restraint module | RCM-ENS-IN | 3 | 7 | 7 |
| No wire | none | 2 and 4 | 3 | 3 and 8 |

My working sheets say to test fit the jumper's 7-way plug in the HW4
X455 header first, then try one 7-way terminal in an 8-way housing,
before cutting the plug off to crimp six new terminals. **Unknown.** I'd
put the plug seating at about 10 to 15% and the 7-way terminal locking
at 20% or less, so I think that the cut and crimp is where this ends up.
Nothing I've read says whether the jumper's lead reaches the HW4 header.

**Board links.** My working sheets also carry two short Ethernet
jumpers. **Fact.** Tesla's 2023 data joins the computer's Autopilot and
MCU boards with two external single-pair Ethernet jumpers, both ends on
the computer. Tesla's Parts Catalog lists Ethernet Jumper A
(2621153-00-A) and Ethernet Jumper B (2621153-01-A) in both Model S
catalogs at $15.00 each, list price when I read the catalog on December
6. **Supposition.** I think that the unit needs both, and that a bare
computer comes with neither. I'd put it at about 85% that the two
catalog jumpers are these two links. **Unknown.** Which is which isn't
stated, so I'd confirm with Tesla parts before ordering, with the same
salvage frunk harness as the fallback.

Tesla's 2023 data names the four ends like this (2021 X837 is the backup
camera coax plug), with lengths from my notes.

| 2023 connector | Device | Rosenberger part | Key and color | Joins to |
|---|---|---|---|---|
| 2023 X838 | Autopilot Controller | E6K10A-1CAZ5-A (Tesla 1533784-00-A) | Key A, black | 2023 X829, 102 mm |
| 2023 X829 | MCU & Gateway | E6K10A-1CAZ5-C (Tesla 1533784-02-A) | Key C, light blue | 2023 X838 |
| 2023 X837 | Autopilot Controller | E6K10A-1CAZ5-B (Tesla 1533784-01-A) | Key B, white | 2023 X828, 258 mm |
| 2023 X828 | MCU & Gateway | E6K10A-1CAZ5-D (Tesla 1533784-03-A) | Key D, violet | 2023 X837 |

**Supposition.** My notes have one jumper on the 2021 harness, 2021 X838
(key A) to 2021 X829 (key B), 348 mm long, which Tesla's 2021 connector
data doesn't show wired. **Fact.** The key C housing that 2023 X829 uses
sits at the MCU in Tesla's 2021 data as 2021 X877, with one wire to a
device it calls Ethernet Diagnostic, and Tesla marks that wire as not
drawn. **Unknown.** I don't know whether my car has the X877 lead, what
it is, or where it would go on an HW4 unit.

**Supposition.** I'm reading catalog part 1533065-00-A (MCU TO AP ECU)
as a board link on its name alone. **Unknown.** Nothing I found says
whether catalog part 1621153-00-A (JUMPER-CAR COMPUTER-FRUNK HARNESS) is
that 2021 board link.

**Sides and lengths.** Harness reach depends on which edge of the unit
each HW4 plug sits on. **Fact.** Where both builds run a circuit to the
same far end, my notes of Tesla's lengths put the 2023 wire 39 to 78 mm
shorter on local runs. **Supposition.** Since the 2021 wires run longer,
if car X150 really is the only plug that changes side, the rest should
reach with slack as long as the unit sits where the factory mounts it.
X455 is the exception, because there the diagnostics jumper's lead has
to reach. **Unknown.** The pairs crossing to HW4 X150 need the path
between the two HW4 Autopilot headers plus 100 mm, and that path hasn't
been measured.

My notes plan a bench harness for the first power-up, with fused leads
from one current-limited supply at about 15 V to HW4 X452-9, X452-7,
X452-10, VBAT-A and VBAT-B, plus an ammeter on each VBAT lead. It adds a
case ground of 6 mm² or larger, the diagnostic Ethernet pairs and both
board links, and calls for coolant through the cold plate for anything
longer than a short power-up. I wrote that plan before the Ethernet
diagnostics jumper 1783315-00-A and the feed jumper entered the design.
Those Ethernet pairs would need an HW4 X455 plug and four terminals even
if the jumper's 7-way plug seats, and neither my notes nor my working
sheets count them.

## Under the hood

Past the bulkhead are the coolant loop and the computer's power feeds.

### Cooling

**Fact.** Section 1830 of the service manual has no procedure named for
the computer's hoses or coldplate, and outside the two computer pages
the hoses come up in the battery supply hose procedure (code 18303602).
It clamps them, releases 2 spring locks, plugs them and pulls them
through a bulkhead grommet. Both computer pages run the routine
PROC_VCFRONT_X_START-THERMAL-FILL-DRAIN-COOLANT before any disassembly,
on a 5 hour clock. They end their coolant work with a vacuum refill,
which a May 8, 2026 revision put in place of a partial refill "to avoid
overheating." **Supposition.** Since only the routine's name mentions
draining, and both pages plug the hoses over absorbent material, the
hoses probably still hold coolant when they come off. So the full
coolant drain I described in August rests on that name alone.
**Unknown.** The manual doesn't say whether those hoses differ between
HW3 and HW4 cars.

The vacuum refill page (code 18300400, flagged DRAFT) gives these
figures without naming the computer.

| Step | As Tesla gives it |
|---|---|
| Before refilling | Run the same routine, verify the coolant loops show Series, disconnect LV power, fit the vacuum refill cap |
| Coolant to have ready | At least 15 L |
| Vacuum | Roughly 60 to 70 cmHg |
| Leak hold | 30 seconds |
| Further evacuation | 3 more minutes |
| Refill | Open the refill valve until the gauge reads zero |
| Air purge | Reconnect LV, stop Thermal Fill/Drain, run TEST_VCFRONT_X_THERMAL-COOLANT-AIR-PURGE for about 10 minutes |
| Final level | Top the bottle to the Max line |
| Equipment | 1050448-00-B |

**Fact.** Both Model S catalogs print the same 27 rows in the 1830 Hoses
group, and none names the car computer or a coldplate. No thermal row I
read carries an HW or AP note, and a "coolant hose" search found nothing
until a retry listed only other models' parts. The row that shares its
name with the battery supply hose procedure is 1585719-00-F, at $50.00
list price when I read the catalog on December 6.

**Unknown.** No page says which numbers are the computer's two hoses,
and 1585719-00-F matches only by name. My searches for "hose car
computer", "car computer coolant" and "cold plate" came back empty, but
only after the site had started refusing my requests with HTTP 403. I
can't tell a true zero from a catalog that had stopped talking to me.

### Electrical

**Fact.** A Model S runs power and some CAN traffic through body
controllers. Between the two builds, Tesla swapped which computer plug
each controller feeds, which is a tidy way to cross two power wires if
you aren't watching. Tesla's 2021 data calls the four I deal with Body
Controller Front, Battery, Left and Right, and its 2023 data calls them
the Front, Battery, Left and Right Controllers.

Side by side, the two builds feed the Autopilot plugs like this, with
Tesla's pin names.

| Build | Feed | Controller pin | Wire | At the computer |
|---|---|---|---|---|
| 2021 | AUTOPILOT_1 | Battery Controller X022-1 | Brown 2.0 mm², one wire | Car X149-9 (12V0-BAT-20A), Sumitomo 8240-0214 |
| 2021 | AUTOPILOT_2 | Front Controller X012-2 | Violet 2.0 mm², then three violet 0.5 mm² | Car X150-4, car X150-5 and car X150-13 (12V0-BAT-5A), Sumitomo 8100-3625 |
| 2023 | AUTOPILOT_A | Front Controller X012-2 | Violet 4.0 mm², one direct wire | HW4 X149-1 (VBAT-A), 4.8 mm blade |
| 2023 | AUTOPILOT_B | Battery Controller X026-2 | 4.0 mm², two wires joined at inline X956 | HW4 X150-1 (VBAT-B), 4.8 mm blade |

Adapter A carries no power, so my working sheets add the feed jumper,
two new 4.0 mm² wires that copy the 2023 build's pairing.
**Supposition.** That pairing should be right for my car, since X012
cavity 2 is the Front Controller's Autopilot feed on both builds.

The feed jumper drawing comes from my working sheets.

<figure class="schematic" style="overflow-x:auto">
<svg viewBox="0 0 806 308" role="img" aria-label="Feed jumper: one wire from each controller to cavity 1 of each HW4 plug" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;min-width:560px"><rect x="0" y="0" width="806" height="308" rx="14" style="fill: #14161a; stroke: #2a2e35; stroke-width: 1"/><text x="24" y="32" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 600; fill: #b3b9c2; text-anchor: start">Feed jumper: one wire from each controller to cavity 1 of each HW4 plug</text><path d="M 183 85 C 243.3 85 313.3 159.2 355 159.2 L 451 159.2 C 492.7 159.2 562.7 85 623 85" style="fill: none; stroke: #e5484d; stroke-width: 5; stroke-linecap: round"/><path d="M 183 219 C 243.3 219 313.3 160.8 355 160.8 L 451 160.8 C 492.7 160.8 562.7 219 623 219" style="fill: none; stroke: #e5484d; stroke-width: 5; stroke-linecap: round"/><rect x="361.1" y="151.0" width="83.8" height="18.0" rx="9.0" style="fill: #0b0c0e; stroke: #5b6270; stroke-width: 1"/><rect x="24" y="64" width="150" height="70" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="57" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">2</text><text x="36" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: start">FC</text><text x="24" y="152" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Front Controller X012</text><text x="24" y="168" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Cavity 2</text><rect x="24" y="198" width="150" height="70" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="191" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="216.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="223.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">2</text><text x="36" y="218" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: start">BC</text><text x="24" y="286" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Battery Controller X026</text><text x="24" y="302" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Cavity 2</text><rect x="632" y="64" width="150" height="70" rx="10" style="fill: #9ba1a6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="57" width="44" height="9" rx="3" style="fill: #9ba1a6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">1</text><text x="770" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: end">X149</text><text x="782" y="152" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X149, gray</text><text x="782" y="168" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Cavity 1, VBAT-A</text><rect x="632" y="198" width="150" height="70" rx="10" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="191" width="44" height="9" rx="3" style="fill: #e9dfc6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="216.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="223.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: start">1</text><text x="770" y="218" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: end">X150</text><text x="782" y="286" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">HW4 X150, natural</text><text x="782" y="302" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Cavity 1, VBAT-B</text></svg>
<figcaption><em>Feed jumper. One 4.0 mm² wire from each controller to cavity 1 of each HW4 plug. Tesla's 2023 build lengths are 1,966 mm for F1 and 2,470 mm for F2, and both get measured on the car.</em></figcaption>
</figure>

The jumper itself is just two wires, one for each Autopilot plug.

| Wire | From | To | Size | Status |
|---|---|---|---|---|
| F1 | Front Controller X012-2 | HW4 X149-1 (VBAT-A), gray Sumitomo 6098-2769 | 4.0 mm² | Plan |
| F2 | Battery Controller X026-2, unused in Tesla's 2021 data | HW4 X150-1 (VBAT-B), natural Sumitomo 6098-2557 | 4.0 mm² | Plan, live output Unknown |

My working sheets list these jumper parts as of December 6, except the
seal at X026 cavity 2, which Tesla's 2023 data lists.

| Part | Part number | Qty | Where found | Status |
|---|---|---|---|---|
| Wire, 4.0 mm² automotive thin-wall | None given | 4.5 m, to be measured, only 64 mm over Tesla's two lengths | Any automotive supplier, no price | Plan |
| Terminal at the computer, 4.8 mm | Sumitomo 8240-4932 (Tesla 1116842-00-A) | 2 | Tesla's Parts Catalog pigtail at $5.00 list each, or loose | Fact for part and price, Plan for quantity, stock Unknown |
| Terminal and seal at X012-2 | AMP 1241418-4, seal AMP 1394512-1 | 1 each | Tesla's 2023 data at that cavity, not sourced yet | Fact for parts, Plan for quantity, source Unknown |
| Housing X012, gray | AMP 2-1564330-1 (Tesla 1559062-01-A) | Already fitted | Same on both builds | Fact |
| Terminal at X026-2 | KSE K80F90301 | 1 | Tesla's 2023 data, in a later housing, also on 16 mm² wires | Fact for part, Plan for quantity, fit Unknown |
| Seal at X026-2 | PIA PIA-SEAL | None listed | Tesla's 2023 data at that cavity | Fact |

**Supposition.** Tesla's 2023 lengths in my notes, 1,966 mm for VBAT-A
and 2,470 mm for the VBAT-B wire, would only hold with the unit at the
factory position, and there's no mounting plate designed yet. The
pigtail's lead reads as 3.0 mm² from its catalog description, and my
notes don't cover joining it to 4.0 mm² wire.

**Unknown.** My working sheets have the unit's label reading 16 V, 10 A.
That's a rating, and nothing says whether the 10 A is per input or
total, so the HW4 draw on each feed is open. The test is a bench run
with VBAT-A (HW4 X149 cavity 1) and VBAT-B (HW4 X150 cavity 1) on
separate fused leads and an ammeter in each, logging each feed
separately before fitting the feed jumper.

That still leaves a fair bit open on the feed jumper.

| Open on the feed jumper | Status | Test |
|---|---|---|
| Which Battery Controller output is live under an HW4 configuration, X026-2 or X022-1 | Unknown | None named |
| Whether KSE K80F90301 fits my car's X026 housing | Unknown | None named |
| Whether the two VBAT inputs are interchangeable | Unknown | None named |
| What the controller outputs can supply (the 2021 pin names are only names) | Unknown | None named |
| Length of both wires on my car, and whether 2,470 mm covers one VBAT-B segment or both | Unknown | Measure, no procedure given |
| How the two new wires would be routed to the computer, and what has to come out | Unknown | None named |
| Source and price of the two controller-end terminals | Unknown | None named |

Both old feeds stay in the car, so each needs handling at its
controller, the computer and Adapter A, and my notes say to insulate the
retired ends.

| Old feed | At the controller | At the computer | At Adapter A | Status |
|---|---|---|---|---|
| AUTOPILOT_2 | De-pinned from X012-2 on its existing AMP 1241414-1 terminal and AMP 1394511-1 seal, and parked | Car X150-4, car X150-5 and car X150-13 unused | A1-4, A1-5 and A1-13 left empty | Plan |
| AUTOPILOT_1 | Stays in X022-1 on its existing terminal and seal, unused, and can stay live | Car X149-9 unused | A2-9 left empty | Plan |

The whole-car review in my notes assumes an AP4 Front Controller,
1585663-20-D, and fitting one is still only a plan. **Fact.** Tesla's
Parts Catalog lists three Front Controller numbers, all at $455.00, list
price when I read the catalog on December 6, and no Front Controller is
in any catalog total on my working sheets. None of the three appears in
any build of Tesla's Electrical Reference that I pulled, and my notes
carry 1585663-20-D on a single line.

Between them, the two Model S catalogs list these three Front
Controllers, and 1585663-20-E is the only one in the June 2025 catalog.

| Part number | Description | Price | Note line |
|---|---|---|---|
| 1585663-00-C | FRONT CONTROLLER ASSEMBLY | $455.00 | Use on AP3 vehicles only Feb 2021 to May 2024 Model S Autopilot HW 3 only |
| 1585663-20-D | FRONT CONTROLLER ASSEMBLY GEN 4, AP4 | $455.00 | Use with AP4 vehicles only Feb 2021 to May 2025 Model S Autopilot HW 4 only |
| 1585663-20-E | FRONT CONTROLLER ASSEMBLY | $455.00 | Use with AP4 vehicles only. June 2025+ Model S only |

**Fact.** Neither the note lines nor Tesla's service manual procedure
for replacing the front body controller mentions converting a car.
**Unknown.** I don't know whether my car needs 1585663-20-D or whether
my 2021 controller could stay. I also can't say where my notes got the
number, what the part does, or whether Tesla would supply one against my
VIN or has stock, and no source names a test for any of it.

**Fact.** Tesla's Parts Catalog lists one Battery Controller in both
Model S catalogs, 1588205-00-D at $260.00, list price when I read the
catalog on December 6. No Left, Right or Battery Controller row carries
an AP note. Tesla's connector data shows X026 cavity 2 and X025 cavities
G3 and H3 as the 2023 build's only Battery Controller additions. The
2023 build drops X022 cavity 1 (AUTOPILOT_1), X025 cavity C2 (the
battery backup siren) and X025 cavity E5 (turn signal sync to the left
headlight).

My notes set the bench supply at about 15 V. **Supposition.** Their
reason, with no source cited, is that the 2021-on Model S low-voltage
system is lithium at a nominal 15 to 16 V. **Fact.** Tesla's Parts
Catalog lists LV battery 1598486-00-G, described as "LV LI-ION BATTERY",
at $395.00, list price on the same day, in both Model S catalogs. It
shows up on a group page in the June 2025 catalog, but in the Feb 2021
to May 2025 catalog I only found it by searching. No Model S row gives a
voltage. **Unknown.** The older catalog's 12V Battery and Fittings group
was listed, but I never opened it, and I saw no fuse rows in either
catalog.

Tesla's data shows where each build sources the computer's
Autopilot-side Party CAN pair and the pair for the iBooster (the brake
booster), with my plan in the last row.

| Build | Pair | Lands at | Comes from | Status |
|---|---|---|---|---|
| 2021 | Computer | Car X149-5 (PARTY-CAN-H), car X149-6 (PARTY-CAN-L) | Front Controller X011-11 (P), X011-12 (N) | Fact |
| 2023 | Computer | HW4 X150-15 (PARTY-CAN-H-Ex), HW4 X150-16 (PARTY-CAN-L-Ex) | Left Controller X035-43 (P), X035-42 (N) | Fact |
| 2021 | iBooster | iBooster X117-10 and X117-18 | Front Controller X011-45 (N), X011-46 (P) | Fact |
| 2023 | iBooster | The iBooster | Battery Controller X025-G3 (N), X025-H3 (P) | Fact |
| My plan | Computer | HW4 X150-15 and HW4 X150-16, through Adapter A | Front Controller X011-11 and X011-12 | Plan |

My plan leaves the computer's pair on X011 cavities 11 and 12, so if my
car gets an AP4 Front Controller, it hangs on what that controller does
there. **Fact.** The 2023 build leaves Front Controller X011 cavities
11, 12, 45 and 46 empty, and on both builds cavities 9 and 10 carry a
Party CAN pair to the Right Controller. **Unknown.** I don't know
whether an AP4 Front Controller still bridges Party CAN at cavities 11,
12, 45 and 46. The test is a continuity check on its X011 header before
install, with pins 9, 12 and 45 on the negative side and 10, 11 and 46
on the positive side. If each group reads continuous, the controller
bridges the bus.

My notes list a few more controller changes, and none of their unknowns
has a test named.

| Where | What changes | Applies when | Status |
|---|---|---|---|
| Front Controller X014-1 and X015-1 | Trade the 16 mm² Right Controller and EPAS_2 feeds, which Tesla's data shows reversed on the 2023 build | AP4 Front Controller fitted | Supposition, housing fit Unknown |
| Front Controller X011-45 and X011-46 | Move the iBooster pair to Battery Controller X025-G3 and X025-H3, Molex 34803-3411 in both | Continuity check finds no bridge | Plan, G3 and H3 support Unknown |
| Front Controller X011-11 and X011-12 | Splice into another Party CAN pair, or run Left Controller X035-43 to HW4 X150-15 and X035-42 to HW4 X150-16 | Continuity check finds no bridge | Plan, X035 support Unknown |
| Front Controller X010-H2 | Turn signal sync to the right headlight, unused on the 2023 build | AP4 Front Controller fitted | Unknown whether the AP4 controller drives it |
| Left Controller X032-29, Right Controller X060B-7 | B-pillar camera heater pins, added on the 2023 build | With the camera work | Fact, support on my car Unknown |

**Fact.** The 2023 build drops the Right Controller's Park CAN, vehicle
CAN to the computer, chassis CAN and ultrasonic pins. It also wires
display tilt, trailer circuits and a spare input at the Left Controller,
and two liftgate fog light pins at the Right Controller, and the 2021
build wires none of them. **Supposition.** In my notes those extra pins
are unrelated, and X035 cavities 42 and 43, X032 cavity 29 and X060B
cavity 7 are the only Left and Right Controller additions that relate to
HW4.

## Cameras by location

**Supposition.** I don't expect HW4 cameras to plug into the camera
wiring my 2021 Model S already has, though no source checks whether the
2021 and 2023 camera-end connectors would mate.

My working sheets assume HW4 cameras everywhere without naming one, so
camera part numbers and prices come from Tesla's Parts Catalog, at list
price when I read it on December 6. **Fact.** No row shows stock, or
whether Tesla would sell the part against my VIN, or whether it fits.

**Fact.** Tesla's HW4 bi-camera, B-pillar, side repeater and rear camera
procedures each call for the Gateway (Unlock) procedure,
PROC_DAS_X_CLEAR-CALIBRATION and PROC_DAS_X_UPDATE-CAMERA once the new
camera is in. The interior camera page needs Service Mode on before a
replacement camera is connected, then Update Camera for HW4 cameras.
**Unknown.** No source says whether these routines, or HW4 cameras at
all, would configure or run on my car with an HW4 computer, and Tesla's
connector data doesn't say whether any 2021 camera would work on it
electrically.

### Windshield

For my car, I know it will need a new windshield, and all of the
supporting hardware for the rearview mirror, camera pod. **Fact.**
Tesla's service manual calls those pieces the upper and lower camera
covers, the triple cam hood, the glare shield and the windshield
bracket. My catalog searches for camera pod, shroud, camera cover and
mirror cover found no current Model S row for the windshield cameras
named camera pod, triple cam hood, camera hood or shroud. **Unknown.** I
can't say whether either catalog lists one, since result lists stop at
25 rows and the tricam searches returned no rows, possibly because the
site was refusing requests.

Tesla's Parts Catalog lists these parts around the windshield, where
both means the Feb 2021 to May 2025 and the June 2025 Model S catalogs.

| Part | Part number | Price | Catalogs | What the page says |
|---|---|---|---|---|
| Windshield glass assembly | 2036840-00-A | $1,238.04 | Both | No hardware text |
| Windshield, HWA ACC, left hand drive | 2139465-00-A | $1,238.04 | Feb 2021 to May 2025 | No hardware text. The manual reads HWA as Heated Wiper Area |
| Forward triple camera | 1593803-00-C | $580.00 | Feb 2021 to May 2025 | No hardware text |
| Forward bi-camera | 1738125-00-F | $580.00 | Both | No hardware text. The manual's procedure is titled HW4 |
| AP tricam glare shield, interiors | 1610353-99-C | $46.00 | Feb 2021 to May 2025 | AP3 in Tesla's Spanish description only |
| Autopilot tricam glare shield | 1610353-90-D | $47.00 | Both | No hardware text |
| Rearview mirror | 1610731-00-B | $120.00 | Feb 2021 to May 2025 | No hardware text |
| Rearview mirror | 1610731-00-G | $120.00 | Both | No hardware text |
| Upper camera cover | 1587847-90-B | $44.00 | Feb 2021 to May 2025 | The manual pictures HW3 and HW4 covers without numbers |
| Upper camera cover | 1587847-00-E | $44.00 | Both | Same manual figures |
| Lower camera cover | 1587848-90-B | $120.00 | Feb 2021 to May 2025 | No hardware text |
| Lower camera cover | 1587848-90-D | $120.00 | Both | No hardware text |
| Milkweed GNSS antenna | 1920001-10-C | $46.00 | Both | The manual pictures HW3 and HW4 antennas without numbers |
| GNSS antenna | 1599097-00-B | $45.00 | Feb 2021 to May 2025, search row only | The manual pictures HW3 and HW4 antennas without numbers |

**Fact.** No group-page row here has a note line, and Tesla's Model X
catalogs list the two forward cameras the same way. The bi-camera is
also in the Model 3 Jan 2024 catalog, which no page I read calls HW4
only. Among the windshield-area procedures in Tesla's service manual,
only the forward facing bi-camera has HW4 in its title (17221002), and
the triple camera only comes out as part of the windshield procedures.
The bi-camera page adds pitch verification and up to 100 miles (160 km)
of manual driving for self-calibration. **Supposition.** The triple
camera 1593803-00-C is probably the HW3-era part and the bi-camera
1738125-00-F the HW4 one, going by which catalog keeps each and that HW4
title.

**Fact.** Tesla's two windshield procedures (10200302 and 10200301)
never mention HW3, HW4 or camera bracket versions. Both hold the triple
camera's mounting plate to the glass with 4 screws at 0.8 Nm, the same
fixing the bi-camera uses. The Remove and Install page (10200301) lists
a damaged or separating triple camera mount as a reason for new glass.
The cleaning procedure, Clean Forward Camera View, has one HW4-specific
line, telling technicians to clean the notch too on HW4 vehicles without
saying what part the notch is on.

**Supposition.** I think that the mount is part of the glass or bonded
to it. On Tesla's pages alone, the matching screws and torque hint that
one mount carries either camera, and nothing there changes what I know
about needing new glass. Tesla listing two numbers each for the mirror
and both camera covers, and the manual drawing separate HW3 and HW4
upper covers, partly back up what I know about the mirror and pod
hardware. **Unknown.** No Tesla page I read says what separates the two
windshields or ties either one to HW3 or HW4. The test is opening the
catalog's View Supersession links for 2036840-00-A and 2139465-00-A,
plus a VIN-specific parts lookup. No page says whether the bi-camera
seats on my 2021 car's mount either, or how to check.

**Validated.** I've already validated that the Milkweed GPS antenna
works on the HW3 cars and needs the HW4 glare shield.

**Fact.** Milkweed 1920001-10-C is the only antenna printed on the GPS
Antenna page of either Model S catalog. Tesla's service manual pictures
paired HW3 and HW4 GNSS antennas on its antenna page (21320102), each
held to the glare shield by one screw at 0.8 Nm and 2 retaining tabs.

**Fact.** Tesla's Spanish description of 1610353-99-C reads "Pantalla
antideslumbrante para tricámara AP3 MSP2, UB", and both shields share
position 1 on the Feb 2021 to May 2025 Rearview Mirror page.
**Supposition.** That AP3, with Tesla's Front Controller note lines
pairing AP3 and Autopilot HW 3, makes 1610353-99-C probably the HW3-era
shield. I read 1610353-90-D, the one the June 2025 catalog keeps, as the
HW4 shield my result calls for, though -99-C could just as well be an
earlier revision of the same part. Tricam in either name doesn't rule
out HW4, since the manual gives the HW4 bi-camera 3 lens cutouts, one
with a dummy camera. **Unknown.** Tesla's pages don't say which glare
shield or antenna number goes with HW4. The test is View Supersession
for 1610353-99-C, 1920001-10-C and 1599097-00-B, plus a VIN-specific
parts lookup for the glare shield.

In Tesla's connector data the windshield cameras and GPS antenna change
plugs on the 2023 build, and the heater and mirror plugs don't.

| Location | 2021 build (SOP14) | 2023 build (SOP16) | What changes | Status |
|---|---|---|---|---|
| Main camera | 2021 X867, Rosenberger 59K27D-1M4Z4-A (Tesla 1090267-00-A) | 2023 X867, Rosenberger 59Z066-L00-A (Tesla 1783747-00-A) | New housing, same ID | Fact |
| Main, computer end | Car X866-1, Rosenberger 59Z113-000-A (Tesla 1043845-00-A) | HW4 X834-2, AMP 2-2298721-1 (Tesla 1762547-00-A) | Cavity 2 of a 4-way plug | Fact |
| Wide camera | 2021 X868-1, Rosenberger 59Z127-000-A (Tesla 1099356-00-A) | 2023 X869, Rosenberger 59Z143-000-B (Tesla 1517951-01-A) | Its own plug, through inline X824 | Fact |
| Wide, inline | None | X824F, Rosenberger 59Z155-000-E (Tesla 1779627-04-A), and X824M, Rosenberger 59Z120-C00-E (Tesla 1049861-04-A) | New headliner inline | Fact |
| Wide, computer end | Car X865-1, Rosenberger 59Z115-000-A (Tesla 1048705-00-A) | HW4 X832-2, AMP 2-2306868-3 (Tesla 1693518-02-A) | Shares X832 with the cabin camera | Fact |
| Narrow camera | 2021 X868-2 to car X865-2 | None | No narrow pin | Fact |
| GPS antenna | 2021 X822, Rosenberger 59K27D-1M4Z4-C (Tesla 1090267-02-A) | 2023 X822, Rosenberger 59Z006-T00-C (Tesla 1073368-02-A) | New housing, same ID | Fact |
| GPS, computer end | Car X839, Rosenberger 59Z113-000-C (Tesla 1043845-02-A) | HW4 X839, Rosenberger 59Z153-000-C (Tesla 1711896-02-A) | New housing, same 59K16B-1M4T4 terminal | Fact |
| Glass heater | X143, AMP 1-1718333-1 (Tesla 1015004-00-A) | Same | None | Fact |
| Mirror | X408A, AMP 1-1534113-1 (Tesla 1015001-00-A) | Same | None | Fact |

My working sheets park car X865 cavity 2 and plug the car's own GPS coax
straight into HW4 X839 with no Tesla cable. **Supposition.** Car X839
should enter the HW4 X839 header directly, since both carry code C and
the same 59K16B-1M4T4 contact, and I'd put that at about 80%.

My working sheets put HW4 cameras at the windshield, with 2609635-00-F
from HW4 X834 to the main camera, 2609729-00-C from HW4 X832 to inline
X824, and 2609728-00-E from there to the wide camera. They don't list
the glass, glare shield, antenna, mirror or camera covers.

### B-pillars

Each B-pillar also carries a plug Tesla calls the Authentication
Endpoint (a grand name for power, ground and a CAN pair), and Tesla's
connector data gives both sets of plugs on both builds.

| Location | 2021 build (SOP14) | 2023 build (SOP16) | What changes | Status |
|---|---|---|---|---|
| Cameras, X840 left and X842 right | Rosenberger 59Z006-T00-B (Tesla 1073368-01-A) | AMP 2291859-2 (Tesla 1783441-01-A) | New housing, terminal AMP 2306475-1 | Fact |
| Left inline, X843F | Rosenberger 59Z163-000-C (Tesla 1045759-02-A) | Rosenberger 59Z231-000-C (Tesla 1807477-02-A) | New housing | Fact |
| Left inline, X843M | Rosenberger 59Z176-C01-C (Tesla 1045760-02-A) | Same housing | New terminal, 59S10O-102A4 | Fact |
| Computer end | Car X835-1 left, X835-2 right, Rosenberger 59Z115-000-B (Tesla 1048705-01-A) | HW4 X834-1 left, X834-4 right | Into the 4-way plug | Fact |
| Endpoints, X478 left and X477 right | AMP 3-1355397-3 (Tesla 1092852-00-A), 4-way | Amphenol 10155504-A006LF (Tesla 1768314-00-A), 6-way | Adds a Heater + pin | Fact |

**Fact.** Tesla lists B-pillar cameras 1656620-0L-B, 1656620-0R-B and
1656620-0R-C at $205.00 each in the Feb 2021 to May 2025 catalog, and
1656620-0L-C and 1656620-0R-C in June 2025. The manual's B-pillar camera
procedures are titled HW4 (17221102 left, 17221202 right), with none for
HW3. Its applique procedure says that on newer HW4 cars only, 2 bolts at
0.6 Nm hold the camera to the applique, with an O-ring. **Supposition.**
The 1656620 cameras may be the separately bolted HW4 ones. **Unknown.**
Tesla doesn't print what separates -B from -C, and nothing I've read
says whether my car's appliques take an HW4 camera.

Tesla's connector data lands each endpoint wire with the same colors and
circuits on both builds, apart from the 2023-only Heater +, and every
row is a Fact.

| Circuit | 2021 pin | 2023 pin | Left X478 | Right X477 |
|---|---|---|---|---|
| Heater + | none | 1 | Red, ++DAS21-A from X032-29 | Red, ++DAS20-A from X060B-7 |
| VBAT | 1 | 2 | Violet, SEC21-A to X032-5 | Blue, SEC22-A to X051-42 |
| CAN low | 3 | 3 | Yellow, CSE04-A to X988M-2 | Green, CSE06-A to X488-13 |
| Unused | n/a | 4 | none | none |
| Ground | 2 | 5 | Black, GLH55-A to G660-1 | Black, GRH48-A to G640-1 |
| CAN high | 4 | 6 | Green, CSE03-A to X988M-1 | White, CSE05-A to X488-15 |

My notes have a re-pin for when HW4 endpoint and heater assemblies go
in, adding the heater wire to cavity 1. **Supposition.** The re-pin
would be needed, going by the Heater + pin name and its
CAMERA_HEATER_B_PILLAR destination. **Unknown.** I don't know whether my
car's controllers drive X032-29 and X060B-7, or how I'd find out.

For the B-pillars, my working sheets need HW4 cameras, 2609635-00-F from
HW4 X834 to the right camera and to inline X843, and 2609632-00-B from
X843 to the left camera.

### Front fender repeaters

Tesla's connector data gives the repeater cameras and turn signal LEDs
new plugs on the 2023 build and swaps left and right at the computer.

| Location | 2021 build (SOP14) | 2023 build (SOP16) | What changes | Status |
|---|---|---|---|---|
| Left camera, X844 | Rosenberger 59Z163-000-F (Tesla 1045759-05-A) | Rosenberger 59K2LK-1M4A4-C (Tesla 1484148-02-A) | New housing | Fact |
| Right camera, X845 | Rosenberger 59Z163-000-B (Tesla 1045759-01-A) | Rosenberger 59K2LK-1M4A4-C (Tesla 1484148-02-A) | New housing | Fact |
| Computer end, X836 | Car X836, Rosenberger 59Z115-000-F (Tesla 1048705-05-A) | HW4 X836, AMP 2-2357600-2 (Tesla 1739637-01-A) | Left and right swap cavities | Fact |
| LEDs, X276 left and X277 right | Yazaki 7283-4110-40 (Tesla 1015420-00-B) | Delphi 35126363 (Tesla 1496687-00-A), terminal AMP 7-1452668-1 | New housing, same pins | Fact |

**Fact.** Tesla's HW4 side repeater camera procedure (17221302) holds
the camera on 2 bolts, and its HW3 repeater procedure (17403002) has no
step that separates the camera. Tesla lists repeater cameras
1637041-0L-B and 1637041-0R-B at $180.00 each in both catalogs. The Feb
2021 to May 2025 catalog also lists two repeater lamp assemblies per
side at $260.00 each (1588283-00-D and 1755420-00-C left, 1588284-00-D
and 1755421-00-C right). Tesla's repeater coax overlay procedure has no
hardware label and names a brown X836, the color of car X836 (HW4 X836
is white). **Supposition.** The two lamp numbers per side may be the HW3
and HW4 repeaters, and 1637041 may be the separately replaceable HW4
camera. **Unknown.** Tesla doesn't print which lamp, or which overlay
procedure, goes with which hardware, and the color is the overlay's only
link to a build. I don't know whether I'd need HW4 repeater lamp
assemblies at all.

My notes have both LED plugs re-terminated if HW4 repeater assemblies go
in, with the pins unchanged (1 turn 12 V, 2 ground). **Supposition.** I
think that the re-pin would be needed, though my only reason is the
housing change.

On my working sheets the repeaters get HW4 cameras and 2621152-00-E from
HW4 X836 to both.

### Backup camera

Tesla's connector data runs the backup camera through these plugs on
both builds.

| Location | 2021 build (SOP14) | 2023 build (SOP16) | What changes | Status |
|---|---|---|---|---|
| Camera plug | X831, Rosenberger 59Z113-000-D (Tesla 1043845-03-A) | X831F, Rosenberger 59Z153-000-D (Tesla 1711896-03-A) | New housing | Fact |
| Inline, camera side | X826M, Rosenberger 59Z114-000-K (Tesla 1043846-09-A) | X826F, Rosenberger 59Z153-000-K (Tesla 1711896-09-A) | Halves trade sides | Fact |
| Inline, body side | X826F, Rosenberger 59Z073-C00-K (Tesla 1043843-09-A) | X826M, Rosenberger 59Z118-C00-K (Tesla 1058577-09-A) | Halves trade sides | Fact |
| Computer end | Car X837-1 | HW4 X834-3 | 2023 X837 is a board-link Ethernet plug | Fact |

**Fact.** The manual's HW3 rear camera procedure (17222002) has no
calibration. Tesla lists two backup cameras at $480.00 each,
1487924-00-E (Feb 2021 to May 2025 only) and 1754789-00-D (both
catalogs, VIN required). **Supposition.** That makes 1754789-00-D most
likely the HW4 camera and 1487924-00-E the HW3 one. **Unknown.** Nothing
says which, if either, of Tesla's two liftgate cables suits an HW4
backup camera, or whether the car's own liftgate cable can meet the
2023-build body-side X826, with no test for either.

At the back, my working sheets have an HW4 camera and 2609635-00-F
again, this time from HW4 X834 to inline X826, and stop there.

### Cabin camera

Tesla's connector data shows the cabin camera run and its separate power
and LED plug on both builds.

| Location | 2021 build (SOP14) | 2023 build (SOP16) | What changes | Status |
|---|---|---|---|---|
| Camera, X830 | Rosenberger AMZ001-000-C (Tesla 1610835-02-A) | Rosenberger AMZW17-000-D (Tesla 1764851-03-B) | New housing, now through inline X824 | Fact |
| Computer end | Car X833-1, Rosenberger 59Z113-000-B (Tesla 1043845-01-A) | HW4 X832-1 | Shares X832 with the wide camera | Fact |
| Power and LED, X460 | AMP 2-1718333-1 (Tesla 1015004-01-A) | Same | None | Fact |

**Fact.** Tesla lists interior cameras 1588124-S0-J at $335.00 (Feb 2021
to May 2025 only) and 1948005-00-A at $340.00 (both catalogs, VIN
required). The manual pictures an HW3 and an HW4 occupant camera on the
upper cover page without numbers. **Supposition.** 1948005-00-A is
probably the HW4-era camera. **Unknown.** Tesla doesn't say which
hardware 1588124-S0-J goes with.

On my working sheets the cabin camera is an HW4 one on the wide camera's
cables, 2609729-00-C and 2609728-00-E.

### Front fascia camera

**Fact.** Only the 2025 build has a front fascia camera device or pin,
and the 2023 Model X has neither. 2025 X850 runs through 2025 inline
X865 to cavity 1 of 2025 X833 at the computer, and the June 2025 catalog
lists fascia camera assembly 2091893-00-B at $200.00. **Supposition.**
HW4 cars built from 2023 to May 2025 probably have no front bumper
camera.

My working sheets leave the fascia camera out. **Unknown.** No Tesla
cable is identified for 2025 X833, and nothing says whether a 2023 unit
like mine has an unused header matching 2025 X833. The test is comparing
the unit's connector positions with the 2023 connector pages.

### Coax to the computer

**Fact.** The 2021 build has seven camera and GPS coax plugs at the
computer, with ten cavities for nine cameras and GPS. The 2023 build has
four for eight cameras and GPS, and Tesla's 2023 Model X data shows the
same four housings and pin names, numbered X890, X868, X870 and X869.
**Supposition.** My Model X unit should accept the Model S coax plug
set, and the same position check would settle it.

Matching Tesla's pin names across the builds gives every camera an HW4
port except the narrow one.

| Camera | Car plug, 2021 build | HW4 plug, 2023 build | HW4 pin name | Status |
|---|---|---|---|---|
| Main | X866-1 | X834-2 | MAIN-CAM-EX_P | Fact |
| Wide | X865-1 | X832-2 | WIDE-CAM-EX_P | Fact |
| Narrow | X865-2 | None, parked | None | Fact for the data, Supposition for no input |
| Left B-pillar | X835-1 | X834-1 | L-FF-SIDE-CAM-EX_P | Fact |
| Right B-pillar | X835-2 | X834-4 | R-FF-SIDE-CAM-EX_P | Fact |
| Backup | X837-1 | X834-3 | BUC-CAM-EX_P | Fact |
| Cabin | X833-1 | X832-1 | SELFIE-CAM-EX_P | Fact |
| Left repeater | X836-1 | X836-2 | L-FF-REAR-CAM-EX_P | Fact |
| Right repeater | X836-2 | X836-1 | R-FF-REAR-CAM-EX_P | Fact |
| GPS | X839-1 | X839-1 | GPS-ANT-Ex | Fact |

My working sheets use the five 26xxxxx camera coax cables Tesla lists in
both Model S catalogs as jumpers from the HW4 computer to HW4 cameras,
and leave the car's HW3 camera coax in place, unused. **Supposition.** I
take those five to be the set used on HW4 cars. My sheets add both
board-link Ethernet jumpers to the set, and here's its coax as a
drawing.

<figure class="schematic" style="overflow-x:auto">
<svg viewBox="0 0 806 602" role="img" aria-label="Coax set: HW4 computer plugs on the left, where each coax ends on the right" xmlns="http://www.w3.org/2000/svg" style="width:100%;height:auto;min-width:560px"><rect x="0" y="0" width="806" height="602" rx="14" style="fill: #14161a; stroke: #2a2e35; stroke-width: 1"/><text x="24" y="32" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 600; fill: #b3b9c2; text-anchor: start">Coax set: HW4 computer plugs on the left, where each coax ends on the right</text><path d="M 183 85 C 243.3 85 313.3 300.6 355 300.6 L 451 300.6 C 492.7 300.6 562.7 85 623 85" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 103 C 243.3 103 313.3 302.2 355 302.2 L 451 302.2 C 492.7 302.2 562.7 103 623 103" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 121 C 243.3 121 313.3 303.8 355 303.8 L 451 303.8 C 492.7 303.8 562.7 121 623 121" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 139 C 243.3 139 313.3 305.4 355 305.4 L 451 305.4 C 492.7 305.4 562.7 139 623 139" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 245 C 243.3 245 313.3 307 355 307 L 451 307 C 492.7 307 562.7 245 623 245" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 263 C 243.3 263 313.3 308.6 355 308.6 L 451 308.6 C 492.7 308.6 562.7 263 623 263" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 379 C 243.3 379 313.3 310.2 355 310.2 L 451 310.2 C 492.7 310.2 562.7 379 623 379" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 397 C 243.3 397 313.3 311.8 355 311.8 L 451 311.8 C 492.7 311.8 562.7 397 623 397" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><path d="M 183 513 C 243.3 513 313.3 313.4 355 313.4 L 451 313.4 C 492.7 313.4 562.7 513 623 513" style="fill: none; stroke: #9ba1a6; stroke-width: 3; stroke-linecap: round"/><rect x="361.1" y="292.8" width="83.8" height="28.4" rx="9.0" style="fill: #0b0c0e; stroke: #5b6270; stroke-width: 1"/><rect x="24" y="64" width="150" height="96" rx="10" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="57" width="44" height="9" rx="3" style="fill: #2a2d33; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">1</text><rect x="171" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">2</text><rect x="171" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">3</text><rect x="171" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: end">4</text><text x="36" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: start">X834</text><text x="24" y="178" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">2609635-00-F</text><text x="24" y="194" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Black 4-port</text><rect x="24" y="224" width="150" height="70" rx="10" style="fill: #3b82f6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="217" width="44" height="9" rx="3" style="fill: #3b82f6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="242.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="249.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #ffffff; text-anchor: end">1</text><rect x="171" y="260.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="267.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #ffffff; text-anchor: end">2</text><text x="36" y="244" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #ffffff; text-anchor: start">X832</text><text x="24" y="312" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">2609729-00-C</text><text x="24" y="328" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Blue 2-port</text><rect x="24" y="358" width="150" height="70" rx="10" style="fill: #f5f5f5; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="351" width="44" height="9" rx="3" style="fill: #f5f5f5; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="376.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="383.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">1</text><rect x="171" y="394.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="401.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #0b0c0e; text-anchor: end">2</text><text x="36" y="378" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #0b0c0e; text-anchor: start">X836</text><text x="24" y="446" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">2621152-00-E</text><text x="24" y="462" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">White 2-port</text><rect x="24" y="492" width="150" height="70" rx="10" style="fill: #3b82f6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="77" y="485" width="44" height="9" rx="3" style="fill: #3b82f6; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="171" y="510.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="160" y="517.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #ffffff; text-anchor: end">1</text><text x="36" y="512" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #ffffff; text-anchor: start">X839</text><text x="24" y="580" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Car GPS plug, direct</text><text x="24" y="596" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: start">Blue single</text><rect x="632" y="64" width="150" height="96" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="57" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="82.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="89.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">L pillar</text><rect x="623" y="100.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="107.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Main</text><rect x="623" y="118.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="125.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Backup</text><rect x="623" y="136.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="143.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">R pillar</text><text x="770" y="84" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: end">Body</text><text x="782" y="178" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">Body right cable ends</text><text x="782" y="194" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Two direct, two inline</text><rect x="632" y="224" width="150" height="70" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="217" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="242.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="249.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Cabin</text><rect x="623" y="260.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="267.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Wide</text><text x="770" y="244" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: end">Roof</text><text x="782" y="312" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">Headliner inline X824</text><text x="782" y="328" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Far side: 2609728-00-E</text><rect x="632" y="358" width="150" height="70" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="351" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="376.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="383.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Right</text><rect x="623" y="394.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="401.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">Left</text><text x="770" y="378" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: end">Frunk</text><text x="782" y="446" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">Repeater cameras</text><text x="782" y="462" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">X845 right, X844 left</text><rect x="632" y="492" width="150" height="70" rx="10" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="685" y="485" width="44" height="9" rx="3" style="fill: #1b1e23; stroke: rgba(255,255,255,0.35); stroke-width: 1"/><rect x="623" y="510.0" width="12" height="6" rx="2" style="fill: #c9ccd1"/><text x="646" y="517.0" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 600; fill: #f2f4f7; text-anchor: start">GPS</text><text x="770" y="512" style="font-family: Arial, Helvetica, sans-serif; font-size: 13px; font-weight: 700; fill: #f2f4f7; text-anchor: end">GPS</text><text x="782" y="580" style="font-family: Arial, Helvetica, sans-serif; font-size: 12px; font-weight: 600; fill: #f2f4f7; text-anchor: end">GPS antenna X822</text><text x="782" y="596" style="font-family: Arial, Helvetica, sans-serif; font-size: 11px; font-weight: 500; fill: #8f96a1; text-anchor: end">Existing car coax</text></svg>
<figcaption><em>Coax set. HW4 computer plugs on the left, where each coax ends on the right. Lengths are as Tesla supplies them.</em></figcaption>
</figure>

Tesla's catalog prices the set's coax cables, with the liftgate pair and
the car's GPS coax after them, and the Status column covers only the
fit.

| Tesla part number | Catalog name | Price | Run on my sheets | Status |
|---|---|---|---|---|
| 2609635-00-F | COAX CABLE-BODY RIGHT-LEFT HAND DRIVE-ALL CAMERAS | $6.00 | HW4 X834 to main and right B-pillar cameras, inline X843 and inline X826 | Supposition |
| 2609729-00-C | COAX CABLE-BODY LEFT HARNESS-TO HEADLINER | $25.00 | HW4 X832 to inline X824 | Supposition |
| 2609728-00-E | COAX CABLE-WIDE AND INTERIOR CAMERA | $26.00 | Inline X824 to wide and cabin cameras | Supposition |
| 2609632-00-B | COAX CABLE-BODY LEFT HARNESS-B-PILLAR CAMERA | $35.00 | Inline X843 to left B-pillar camera | Supposition |
| 2621152-00-E | COAX CABLE-FRUNK HARNESS-SIDE REPEATERS | $50.00 | HW4 X836 to both repeaters | Supposition |
| 1609641-00-C | COAX CABLE-LIFTGATE RIGHT-BACKUP CAMERA | $15.00 | Not on my sheets | Unknown |
| 1609641-00-A | COAXIAL CABLE-BACKUP CAMERA-LIFTGATE HARNESS | $4.00 | Not on my sheets | Unknown |
| None | The car's own GPS coax | n/a | Car X839 into HW4 X839 | Supposition |

**Fact.** Tesla's 2023 connector data puts HW4 X834 on the Body Right
harness, X832 on Body Left and X836 on the Frunk harness, and the cable
names carry the same harness names. The catalog lists no end connectors
for any of them. **Supposition.** I'd put the match of 2609635-00-F,
2609729-00-C and 2621152-00-E to their HW4 plugs at about 85%. The test
is to confirm with Tesla parts which plug each 26xxxxx cable carries
before ordering or cutting one. I can't put a percentage on whether the
far ends of 2609632-00-B and 2609728-00-E fit HW4 cameras and inline
connectors. My notes mark the lengths as not verified, and nothing I've
read says how to check the far ends or the lengths. **Unknown.** Nothing
says which build's connectors each cable carries, since HW4 X836 and the
main camera plug change housing again on the 2025 build, and the same
Tesla parts check would settle it. My notes don't cover routing these
cables through a 2021 body or what trim has to come out, and I haven't
found a test for that.

My working sheets also record a route I didn't choose, fitting FAKRA
plugs (codes B, D, A and F) to cut HW4 cables so the car's coax stays,
which needs crimp tooling. **Supposition.** A neutral code Z plug should
enter a coded jack, and I'd put that at about 80%. **Unknown.** The
double 8 mm plug housing for car X835, X836 and X865 isn't identified,
and neither is whether two single plugs seat side by side in one.

So, which camera jumper cables does Tesla list for HW4 cars, and where
did HW3 list them? **Supposition.** I remember HW3 listing camera jumper
cables under wiring and under car computer. **Fact.** The short answer
is none that I found, since no jumper row on the searches that loaded
names a camera or video jumper for a 2021 or later Model S or Model X.
The only Model S camera jumper any search printed is 1127304-00-B, from
the Feb 2012 to Mar 2016 catalog. No Model S or Model X row puts AP3,
AP4, HW4 or Hardware 4 beside a jumper or camera cable either, though
some Model Y camera coax rows print AP4.0. Nothing on the pages or
searches I read adapts HW3 camera coax to an HW4 computer, and no camera
or Autopilot retrofit kit turned up.

**Fact.** The jumper rows turned up in my searches for jumper, camera
jumper, jumper car computer, coax, car computer, computer, AP ECU and
windshield assembly, and on Tesla's group pages. Every page loaded on my
second read late on December 6. Every 2021 and later Model S and Model X
wiring, Ethernet or computer jumper row I found sits under 17
Electrical, 1710 Harnesses, in Coax and Specialty Cables with the camera
coax. The Feb 2021 to May 2025 Model S Car Computer group, under 21
Infotainment, 2110 Car Computer, lists seven parts and no cable. Here
are the jumper rows and where each is filed.

| Part number | Description | Price | Model | Group |
|---|---|---|---|---|
| 1621153-00-A | JUMPER-CAR COMPUTER-FRUNK HARNESS | $20.00 | Model S Feb 2021 to May 2025 | Coax and Specialty Cables |
| 2621153-00-A | COAX CABLE-FRUNK HARNESS-ETHERNET JUMPER A | $15.00 | Model S, both catalogs | Coax and Specialty Cables |
| 2621153-01-A | COAX CABLE-FRUNK HARNESS-ETHERNET JUMPER B | $15.00 | Model S, both catalogs | Coax and Specialty Cables |
| 2132209-00-A | ETHERNET JUMPER | $20.00 | Model S and Model X June 2025 | Coax and Specialty Cables |
| 1783315-00-A | JUMPER-MEDIA CONTROL UNIT RJ45 | $31.00 | Model S and Model X, both catalogs | Coax and Specialty Cables |
| 1533065-00-A | COAXIAL CABLE-JUMPER-HMTD MCU TO AP ECU | $5.50 | Model S, Model X and Model Y | Coax and Specialty Cables |
| 1533065-00-A | COAXIAL CABLE-JUMPER-HMTD MCU TO AP ECU | $5.50 | Model 3 Jun 2017 to Dec 2023 | Car Computer |
| 2609672-00-B | JUMPER-A-CAR COMPUTER-FRUNK HARNESS | $15.00 | Model X, both catalogs | Coax and Specialty Cables |
| 2609672-01-B | JUMPER-B-CAR COMPUTER-FRUNK HARNESS | $15.00 | Model X, both catalogs | Coax and Specialty Cables |
| 1115483-00-B | JUMPER HARNESS-VIDEO CAR COMPUTER | $7.00 | Model 3 Jun 2017 to Dec 2023 | Coax and Specialty Cables |
| 1806516-00-B | JUMPER FOR ETHERNET CAR COMPUTER | $21.00 | Model 3 Jan 2024 and Model Y | Coax and Specialty Cables |
| 1127304-00-B | ASSEMBLY,HARN,MDLS,JUMPER, HSD CAMERA | $9.00 | Model S Feb 2012 to Mar 2016 | Touchscreen |

**Fact.** The windshield assembly search added two windshield harness
retrofit jumpers, for the Model 3 and Model Y. The only Tesla text I
found that ties a named jumper to HW3 is the service manual's Ethernet
Diagnostics Retrofit (HW3 Model S only) section. Its jumper,
1783315-00-A, has a note in the Feb 2021 to May 2025 catalog saying it
adapts the eCall connector from 4 pin to 7 pin for cars built before Feb
2022 with 1637790-xx-A/B/C/D car computers. Neither text mentions
cameras. Six 16xxxxx camera coax parts carry a "Use on harness" note
(1621152-00-A, 1609632-00-A, 1609633-00-A, 1609634-00-A, 1609635-00-A
and 1609641-00-A), and they appear only in the Feb 2021 to May 2025
catalog, while backup coax 1609641-00-C is in both.

**Supposition.** I think that the 1533065-00-A rows are what I remember,
since it's the only jumper part listed under both Harnesses and, in the
Model 3 catalog, Car Computer. Its name (MCU TO AP ECU) does read like a
link between the computer's boards. The six noted 16xxxxx cables
probably belong to the HW3-era set. The Model X pair 2609672-00-B and
2609672-01-B probably does the same job as the Model S 2621153 pair.
**Unknown.** Whether my Model X unit takes the Model S jumpers isn't
stated, so I'd confirm with Tesla parts before ordering. I can't tell
whether late HW3 cars from 2022 already used the 26xxxxx cables, and my
September 2021 car sits in a catalog span that lists both families.

**Unknown.** I can't say what sits under the terms I never searched,
which are camera, coaxial and autopilot each on its own, harness camera,
Ethernet, MCU, video, HSD, camera cable, interior camera, cabin camera
and fascia camera. Empty result pages proved unreliable once group pages
started refusing me on my first read, and the June 2025 Car Computer
group was only partly read. The test is to run those searches, plus
searches by number for 2609672, 2621153, 1621153, 1533065, 1115483,
1806516, 2132209, 1783315 and 1681904. **Fact.** Lists shorter than the
25-row cap can leave parts out, since the 24-row jumper search missed
2621153-00-A, 2621153-01-A and 1621153-00-A, which other searches
printed. **Supposition.** Searches that hit the cap may have had more
matching rows.

## What has no HW4 path

Tesla's connector data shows two things on the 2021 build with no pin to
land on in the 2023 build. Here's what the data says and what I take
from it, with no percentage on either supposition.

| What | What Tesla's data shows | What follows | Status |
|---|---|---|---|
| Ultrasonic CAN pair, 0.35 mm², car X150-1 and X150-2 | No PARK-ECU-CAN pin on HW4 X149 or HW4 X150 | The sensors have no data path to an HW4 unit, so ultrasonic park assist is lost | Fact for the data, Supposition for what follows |
| Narrow camera coax, 2021 X868-2 to car X865-2 | Nothing named for a narrow camera on the 2023 or 2025 build | The HW4 computer has no narrow camera input, so the coax has nowhere to go | Fact for the data, Supposition for what follows |

**Fact.** The 2021 build lists 12 ultrasonic sensor plugs, and the 2023
and 2025 builds list none. The eight camera cavities on HW4 X832, X834
and X836 are named for other cameras.

The whole-car review in my notes compared every car computer connector,
every Front, Battery, Left and Right Controller connector, the Party,
chassis, vehicle, park and radar CAN wiring, and the cameras. **Fact.**
Tesla's connector data has 26 distinct car computer connector numbers
across both builds, 21 on the 2023 build. **Supposition.** Beyond all
that, my notes count 294 other device plugs, 221 unchanged and 73
different. They judge those 73 unrelated to the computer (trailer, tilt
display, far-side airbag, HV pack internals, drive-unit oil pumps,
liftgate fog lights, seat controllers and connector part-number
revisions).

My working sheets park both, ending the ultrasonic pair at cavities 1
and 2 of Adapter A's car-end plug A1 and leaving the old camera coax
unused. **Unknown.** I don't know whether the HW3 unit terminated the
ultrasonic bus. The unpowered resistance check that Adapter A waits on
settles it, and with it whether the parked pair gets a resistor.

**Fact.** On the 2023 build the Right Controller also drops Park CAN at
X057 cavities 10 and 11 (the far end of that pair) and its vehicle CAN
branch to the computer at X057 cavities 24 and 25. It drops chassis CAN
at X050A cavities 11, 12, 24 and 25 too, plus 16 ultrasonic sensor pins.
Chassis CAN and vehicle CAN both keep pins on HW4 X149. **Unknown.**
Neither Tesla's data nor my notes show where an HW4 build's computer
joins those two buses, or whether my car's vehicle CAN pair carries what
the unit expects, with no test named for either.

## Software

**Fact.** In Tesla's service manual a car computer swap is like for
like, and Car Computer (Remove and Replace) has no step, note or part
list for an HW4 computer in an HW3 car. The replacement page has its own
correction codes, 21153202 for HW3 and 21153302 for HW4, and both run
through the Car Computer Replacement flow in Toolbox, Tesla's service
software. That flow backs up the profiles and runs a factory reset.
After the physical swap and an LV maintainer step, it transfers the
configuration and associates the new computer with the VIN, which is
confirmed online. Then it runs a Part Replacement OTA update, reinstalls
the software and restores the profiles.

**Fact.** A third party repair needs the owner's approval by email, plus
vehicle security professional credentials before the associate step.
None of the nine procedures in section 2115 is a conversion, and the
only Retrofit title for the car computer in the manual's contents is a
SIM card retrofit that leaves the hardware alone. The Ethernet
Diagnostics Retrofit (HW3 Model S only) sits inside the replacement page
and adds the diagnostics jumper and RJ45 module. **Unknown.** I never
opened two index pages, Global Refresh for 2021+ Model S and Vehicle
Cameras and Autopilot, so when I say there's no conversion procedure,
that only holds for the pages I read. My sources leave each of these
questions open.

| Question | Status | Test |
|---|---|---|
| Whether Toolbox would associate an HW4 unit with a VIN built with HW3 and transfer its configuration | Unknown | None named |
| Whether my unit, out of a 2023 Model X, can be associated with a second VIN | Unknown | None named |
| What vehicle configuration an HW4 unit would expect in my car | Unknown | None named |
| Whether the unit boots from supply alone or also needs CAN traffic or a display | Unknown | None named |
| Whether Tesla firmware configures, boots or drives on this combination | Unknown | None named |
| Whether my paid FSD would carry over to an HW4 unit fitted this way | Unknown | None named |

## What's still open

Here are the open items that decide whether this gets built, or how. The
last column has the test my notes or Tesla's own pages give, and none of
those tests has been run.

| Area | Open item | Status | Test that settles it |
|---|---|---|---|
| Unit | Whether the connector positions on 1800857-00-F match Tesla's 2023 Model S pages | Unknown | Compare the unit's connector positions with those pages |
| Unit | A Model X unit taking the Model S plug set | Supposition | None named beyond the position check |
| Unit | Whether a Model X unit expects body CAN on HW4 X452-5 and HW4 X452-6 (X170 on the Model X) | Unknown | No test named yet |
| Unit | Whether a Model X unit behaves like a Model S unit in my car | Unknown | No test named yet |
| Mounting | How the unit would be fixed in my car, since no plate is designed | Unknown | No test named yet |
| Mounting | Whether a September 2021 body has a stud or mount point for HW4's second nut | Unknown | No test named yet |
| Mounting | The plate as the return path for all supply current | Supposition | Once a plate is designed, confirm a low-resistance path from the unit case to the body |
| Cooling | What coolant lines the HW4 ports need, since none are designed | Unknown | No test named yet |
| Cooling | Where the ports sit on each unit | Unknown | No test named yet |
| Cooling | Whether the car's hoses reach and seal on the HW4 ports | Unknown | No test named yet |

The power and adapter items are in better shape, since most of them at
least have a named test. For the CAN pairs, about 120 Ω on the HW3 unit
and open on the HW4 unit means the adapter carries a terminator.

| Area | Open item | Status | Test that settles it |
|---|---|---|---|
| Power | HW4 current on each feed, with the label reading 16 V, 10 A | Unknown | Measure VBAT-A and VBAT-B separately on the bench before fitting the feed jumper |
| Power | Which Battery Controller output is live under HW4 (X026-2 or X022-1) | Unknown | No test named yet |
| Power | Whether KSE K80F90301 fits this car's X026 housing | Unknown | No test named yet |
| Power | Whether the two VBAT inputs are interchangeable on the board | Unknown | No test named yet |
| Power | Whether my car needs AP4 Front Controller 1585663-20-D, or the 2021 controller can stay | Unknown | No test named yet |
| Power | Whether that controller bridges Party CAN at X011 | Unknown | Before install, check continuity on its X011 header across pins 9, 12 and 45 and across 10, 11 and 46 |
| Power | Whether my car's X014 and X015 housings fit an AP4 Front Controller | Unknown | No test named yet |
| Adapters | Which CAN pairs each unit terminates | Unknown | Measure each pair on both unit headers, unpowered |
| Adapter A | Whether my car's vehicle CAN pair carries what the unit expects on HW4 X149-12 and X149-13 | Unknown | No test named yet |
| Adapters | Which optional wires my car has, since a North American car may have neither eCall wire | Supposition | Check the car for the eCall pair on car X455 and the emergency speaker pair on car X149 |
| Adapters | Which connectors xnor.shop's two sold-out CAN-access harnesses use, and if they pass through at the computer | Unknown | Ask xnor.shop |
| Adapter A | Whether a 6098-5594 male accepts the blue car X149 plug | Unknown | Compare the blue plug's key ribs and slots with the X982F plug at the center console |
| Adapter A | Supply of the gray 6098-2769, which is quote only | Unknown | Try a natural 6098-2557 in the gray header, or cut one from a salvage HW4 Model S frunk harness (3486408) |
| Adapter A | A seller for the ten 8100-2730 terminals | Unknown | No test named yet |
| Adapter A | Length of the wires that cross to HW4 X150 | Unknown | Measure the path between the HW4 X149 and X150 headers on the unit and add 100 mm |
| Adapter C | Whether the 7-way plug on jumper 1783315-00-A seats and latches in HW4 X455 (about 10 to 15%) | Unknown | Test fit on the bench |
| Adapter C | Whether the jumper's 7-way terminals lock in an 8-way housing (20% or less) | Unknown | Try one terminal before cutting |
| Adapter C | Pinout of jumper 1783315-00-A | Supposition, about 95% | Buzz it out by continuity against the cavity table before building |
| Adapters | Every adapter wire against the pin tables | Plan | Continuity check, pin to pin, before first connection |

Only six of the fourteen camera, glass, mirror and software items have a
named test.

| Area | Open item | Status | Test that settles it |
|---|---|---|---|
| Cameras | Which HW4 plug each 26xxxxx cable carries (three coax cables, two Ethernet jumpers) | Supposition, about 85% | Confirm with Tesla parts which plug each cable carries, before ordering or cutting |
| Cameras | Which Ethernet jumper fits which board link | Unknown | None named beyond the plug check |
| Cameras | Whether the HW4 cables' far ends fit HW4 cameras and inline connectors, and their lengths suit a 2021 body | Supposition | No test named yet |
| Cameras | Liftgate coax for an HW4 backup camera past inline X826 | Unknown | No test named yet |
| Cameras | Whether bi-camera 1738125-00-F seats on my 2021 car's windshield mount | Unknown | No test named yet |
| Cameras | Whether my car's B-pillar appliques take HW4 B-pillar cameras | Unknown | No test named yet |
| Cameras | Whether my Left and Right Controllers drive the B-pillar heater pins X032-29 and X060B-7 | Unknown | No test named yet |
| Cameras | Which repeater lamp assembly goes with HW4, and whether my car needs one at all | Unknown | No test named yet |
| Cameras | Whether Tesla lists a Model S or X camera jumper, adapter or kit under searches that never ran | Unknown | Run those searches, such as camera, coaxial, harness camera, video and HSD |
| Glass | Which windshield goes with HW4 (2036840-00-A or 2139465-00-A) | Unknown | Open Tesla's View Supersession links and run a VIN-specific parts lookup |
| Mirror | Which glare shield goes with HW4 (1610353-90-D, or 1610353-99-C, which Tesla's Spanish description marks AP3) | Unknown | Open Tesla's View Supersession links and run a VIN-specific parts lookup |
| Mirror | Which upper camera cover goes with HW4 (1587847-00-E or 1587847-90-B) | Unknown | Open Tesla's View Supersession links for 1587847-90-B, 1610731-00-B and 1587848-90-B |
| Mirror | What separates mirrors 1610731-00-B and 1610731-00-G, and lower camera covers 1587848-90-B and 1587848-90-D | Unknown | The same three links |
| Software | Whether the unit boots on supply alone, and whether Toolbox, the firmware and my paid FSD accept it | Unknown | No test named yet |

If you add up the Tesla catalog parts on the parts list in my working
sheets at my planned quantities, they come to $241.00 at list price when
I read the catalog on December 6, before tax and shipping. Of that,
$69.00 is terminal pigtails and $172.00 is the five coax cables and the
two Ethernet board-link jumpers, and every coax row rests on a
supposition. For $111.00 of the $172.00 it's the plug match, which I'd
put at about 85%, and for the two far-side cables ($61.00) it's whether
the far ends fit, which I haven't put a number on. The total leaves out
every non-Tesla part, the AP4 Front Controller, the computer, the
cameras, the glass, the mirror hardware and camera pod, the glare
shield, the mounting plate and the coolant lines. It also leaves out the
plug-in Adapter B parts, the backup camera's liftgate coax, the
controller and camera re-pin parts, and four unpriced parts. Those four
are the gray 6098-2769 housing, the 8100-2730 signal terminals, and the
AMP 1241418-4 and KSE K80F90301 controller terminals. So I'd treat
$241.00 as a sum of list prices and nothing more, and I haven't worked
out what the whole conversion would cost.

If the HW4 unit won't boot, getting back to HW3 depends on how far the
car work has gone. My working sheets keep every harness in the car, with
Adapter A plugging in between the car X149 and car X150 plugs and the
HW4 unit. The Adapter B re-pin, the feed jumper, the controller re-pins
and the Adapter C fallback of cutting the plug off the 1783315-00-A
jumper all change wiring that's already on the car. **Supposition.** My
working sheets say the re-pin is reversible if the original positions
are recorded, though four of those wires get a new terminal type.
**Unknown.** Nothing I've read says whether the other three changes can
be undone, or whether the car will drive or wake its center display
while the computer won't boot.

Next up is bench work, most of it unpowered. I'll compare the connector
positions on my 1800857-00-F with Tesla's 2023 Model S pages, and I
think that the position check matters more than any other, since every
pin map in my working sheets leans on it. Then I'll measure across each
CAN pair on both units' headers, measure the path between the HW4 X149
and X150 headers, and buzz out the 1783315-00-A jumper before trying its
7-way plug in the HW4 X455 header. The first power-up is a current
measurement on each feed through separate fused leads, before the feed
jumper goes near the car.

The mounting plate, the coolant lines, the cameras, the glass and the
software are still wide open, so the quest log is long, and I'll write
each result up here as it comes in. If you've made it this far,
congrats!

Thanks for reading!
