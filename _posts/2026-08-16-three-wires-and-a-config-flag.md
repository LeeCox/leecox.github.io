---
title: "Three wires and a config flag"
date: 2026-08-16 10:00:00 -0500
categories: [garage]
tags: [garage, research]
description: "Matrix headlights on a Palladium Model S or X: what the light actually needs from the car, why the connector changed, why the Model 3 gets this without an adapter, and what you give up."
---

The Palladium refresh Model S and X launched in the middle of the Covid
supply chain mess, and Tesla "simplified" a bunch of things to keep the
line moving. The Global headlight, the ambient lighting, the taillight
design, and the motorized tilt screen all got cut or changed. Later
build years put most of it back. So there are a lot of 2021 and early
2022 cars driving around missing features their own platform already
supports.

The Matrix headlight is the one people ask me about most, and it's the
one I'd do first. The light output isn't close.

*(Disclaimer: I used to make the aftermarket adapters for this. I don't
anymore, so there's nothing here for me to sell you. The engineering is
the same either way.)*

## What changed in Feb 22

Matrix lights came to the Model S in the 2022.5 refresh and the Model X
in the 2023.5. Both got a different front harness. The connector went
to 3 pin where the earlier cars have a 14 or 6 pin, and in most cases
that's the only change in the entire harness.

Three circuits is all a Matrix light uses. Power, LIN, Ground. No high
beam, no low beam, no turn signal, no DRL. Tesla pushed the blinker
across the LIN bus when they made the switch, so the analog blinker
circuit goes away on these cars. Everything the light does now arrives
as a command over LIN.

*(Updated December 2026: the part numbers, wire colors and diagrams
below are read from Tesla's
[Electrical Reference](https://service.tesla.com/docs/ModelS/ElectricalReference/index.html)
connector data. It's Tesla's data and my layout, so check it against
your own car before you crimp anything.)*

### Model S

On the 2021 car the headlight connector is X261 on the left and X262 on
the right, and only four of the fourteen cavities are populated: pin 1
LIN, pin 4 the blue turn signal, pin 6 Power, pin 9 Ground. The Matrix
cars keep the same two connector IDs on a 3 pin housing: pin 1 Power,
pin 2 LIN, pin 3 Ground. Pull SOP14 for the 2021 schematic and SOP15
for the 2022 one and you can see the whole change in a single page.
SOP15 starts on February 14, 2022. Pin 4 is labeled TURN_SIGNAL_SYNC at
the controller, and it's the one that has nowhere to go on a Matrix
light. On the Matrix cars both controller pins it came from are empty.
In an adapter it ends at the car's own plug. The adapter side gets no
pin in that position, so the blue wire never enters it.

Here's what is on each end of the swap.

| | 2021 car (SOP14) | Matrix car (SOP15 and later) |
|---|---|---|
| Connector | X261 left, X262 right | X261 left, X262 right |
| Housing | AMP 1719105-1, black, 14 cavities | Delphi 35126369, black, 3 cavities |
| Tesla part number | 1015046-00-A | 1496688-00-A |
| Populated cavities | 1, 4, 6, 9 | 1, 2, 3 |
| Power and Ground terminal | AMP 964273-2 (Tesla 2026167-00-A), 2.8 mm | AMP 7-1452671-1 (Tesla 2026036-00-A), 1.2 mm |
| Power and Ground seal | AMP 963293-1 | AMP 967067-1 |
| LIN terminal | AMP 969005-2 (Tesla 2026361-00-A), 1.6 mm | AMP 7-1452665-1 (Tesla 2026173-00-A), 1.2 mm |
| LIN seal | AMP 1394133-1 | AMP 967067-2 |
| Power and Ground wire | 1.5 mm² | 1.0 mm² |
| LIN wire | 0.35 mm² | 0.35 mm² |

Look at the wire sizes. Tesla feeds a Matrix light on 1.0 mm² where the
2021 harness has 1.5 mm², so the older car's wiring is heavier than
what these lights ship with. The terminals are a different family on
each end too, which means an adapter is two different crimps.

The left and right lights don't share wire colors, and they don't share
a controller. The left light runs from the Battery body controller and
the right one from the Front.

| Circuit | 2021 pin | Matrix pin | Left wire | Left controller pin | Right wire | Right controller pin |
|---|---|---|---|---|---|---|
| Power | 6 | 1 | Red | X025-A1 | White | X010-K2 |
| LIN | 1 | 2 | White | X025-J3 | Green | X011-36 |
| Ground | 9 | 3 | Black | G500 | Black | G510 |
| Turn signal sync | 4 | none | Blue | X025-E5 | Blue | X010-H2 |

<figure class="schematic">
<svg viewBox="0 0 680 656" role="img" aria-label="Model S adapter design for the left and right headlights, three plugs each. The car plug X261 or X262 is a fourteen cavity female housing with LIN on 1, turn sync on 4, power on 6 and ground on 9. The adapter has a fourteen cavity male plug that mates with it, with pins fitted in 1, 6 and 9 only and no pin in 4, so the blue turn sync wire ends at the car plug. From the male plug, LIN goes to cavity 2, power to cavity 1 and ground to cavity 3 of the three cavity plug that goes to the Matrix light. Left side car wires are white LIN, red power, black ground. Right side car wires are green LIN, white power, black ground." style="width:100%;height:auto"><text x="16" y="18" font-family="Verdana,Geneva,sans-serif" font-size="13" text-anchor="start" fill="currentColor" font-weight="bold">Left headlight</text><rect x="16" y="30" width="134" height="220" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><rect x="158" y="30" width="134" height="220" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><rect x="130" y="35" width="20" height="13" rx="2" fill="#f5f5f5" stroke="currentColor" stroke-width="1"/><text x="140.0" y="45.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">1</text><rect x="158" y="35" width="20" height="13" rx="2" fill="#f5f5f5" stroke="currentColor" stroke-width="1"/><text x="168.0" y="45.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">1</text><text x="124" y="45.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">LIN · WH 0.35</text><path d="M150 41.5 L 158 41.5" stroke="currentColor" stroke-width="2"/><rect x="130" y="50" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="60.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="158" y="50" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="60.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="130" y="65" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="75.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="158" y="65" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="75.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="130" y="80" width="20" height="13" rx="2" fill="#3b82f6" stroke="currentColor" stroke-width="1"/><text x="140.0" y="90.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">4</text><rect x="158" y="80" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="90.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">4</text><text x="124" y="90.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Turn sync · BU 0.35</text><rect x="130" y="95" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="105.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">5</text><rect x="158" y="95" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="105.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">5</text><rect x="130" y="110" width="20" height="13" rx="2" fill="#e5484d" stroke="currentColor" stroke-width="1"/><text x="140.0" y="120.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">6</text><rect x="158" y="110" width="20" height="13" rx="2" fill="#e5484d" stroke="currentColor" stroke-width="1"/><text x="168.0" y="120.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">6</text><text x="124" y="120.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Power · RD 1.5</text><path d="M150 116.5 L 158 116.5" stroke="currentColor" stroke-width="2"/><rect x="130" y="125" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="135.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">7</text><rect x="158" y="125" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="135.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">7</text><rect x="130" y="140" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="150.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">8</text><rect x="158" y="140" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="150.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">8</text><rect x="130" y="155" width="20" height="13" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="140.0" y="165.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">9</text><rect x="158" y="155" width="20" height="13" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="168.0" y="165.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">9</text><text x="124" y="165.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Ground · BK 1.5</text><path d="M150 161.5 L 158 161.5" stroke="currentColor" stroke-width="2"/><rect x="130" y="170" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="180.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">10</text><rect x="158" y="170" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="180.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">10</text><rect x="130" y="185" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="195.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">11</text><rect x="158" y="185" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="195.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">11</text><rect x="130" y="200" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="210.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">12</text><rect x="158" y="200" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="210.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">12</text><rect x="130" y="215" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="225.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">13</text><rect x="158" y="215" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="225.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">13</text><rect x="130" y="230" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="240.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">14</text><rect x="158" y="230" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="240.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">14</text><text x="184" y="90.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" fill-opacity="0.75">no pin fitted</text><rect x="530" y="90.0" width="134" height="100" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><rect x="530" y="99.0" width="20" height="20" rx="2" fill="#e5484d" stroke="currentColor" stroke-width="1"/><text x="540.0" y="112.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">1</text><text x="556" y="112.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Power 1.0</text><rect x="530" y="129.0" width="20" height="20" rx="2" fill="#f5f5f5" stroke="currentColor" stroke-width="1"/><text x="540.0" y="142.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">2</text><text x="556" y="142.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">LIN 0.35</text><rect x="530" y="159.0" width="20" height="20" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="540.0" y="172.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">3</text><text x="556" y="172.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Ground 1.0</text><path d="M180 41.5 L 292 41.5 C 392 41.5, 430 139.0, 528 139.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M180 41.5 L 292 41.5 C 392 41.5, 430 139.0, 528 139.0" fill="none" stroke="#f5f5f5" stroke-width="4" stroke-linecap="round"/><path d="M180 116.5 L 292 116.5 C 392 116.5, 430 109.0, 528 109.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M180 116.5 L 292 116.5 C 392 116.5, 430 109.0, 528 109.0" fill="none" stroke="#e5484d" stroke-width="4" stroke-linecap="round"/><path d="M180 161.5 L 292 161.5 C 392 161.5, 430 169.0, 528 169.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M180 161.5 L 292 161.5 C 392 161.5, 430 169.0, 528 169.0" fill="none" stroke="#23262b" stroke-width="4" stroke-linecap="round"/><text x="16" y="265" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" font-weight="bold">Car plug X261</text><text x="16" y="278" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">female, 14 cavities</text><text x="16" y="291" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">AMP 1719105-1</text><text x="158" y="265" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" font-weight="bold">Adapter plug</text><text x="158" y="278" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">male, 14 cavities, 3 pins</text><text x="158" y="291" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">VW 1J0 973 837 type</text><text x="664" y="205.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor" font-weight="bold">Adapter plug to the light</text><text x="664" y="218.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">female, 3 cavities</text><text x="664" y="231.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Delphi 35126369</text><text x="16" y="340" font-family="Verdana,Geneva,sans-serif" font-size="13" text-anchor="start" fill="currentColor" font-weight="bold">Right headlight</text><rect x="16" y="352" width="134" height="220" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><rect x="158" y="352" width="134" height="220" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><rect x="130" y="357" width="20" height="13" rx="2" fill="#30a46c" stroke="currentColor" stroke-width="1"/><text x="140.0" y="367.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">1</text><rect x="158" y="357" width="20" height="13" rx="2" fill="#30a46c" stroke="currentColor" stroke-width="1"/><text x="168.0" y="367.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">1</text><text x="124" y="367.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">LIN · GN 0.35</text><path d="M150 363.5 L 158 363.5" stroke="currentColor" stroke-width="2"/><rect x="130" y="372" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="382.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="158" y="372" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="382.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="130" y="387" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="397.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="158" y="387" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="397.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="130" y="402" width="20" height="13" rx="2" fill="#3b82f6" stroke="currentColor" stroke-width="1"/><text x="140.0" y="412.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">4</text><rect x="158" y="402" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="412.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">4</text><text x="124" y="412.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Turn sync · BU 0.35</text><rect x="130" y="417" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="427.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">5</text><rect x="158" y="417" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="427.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">5</text><rect x="130" y="432" width="20" height="13" rx="2" fill="#f5f5f5" stroke="currentColor" stroke-width="1"/><text x="140.0" y="442.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">6</text><rect x="158" y="432" width="20" height="13" rx="2" fill="#f5f5f5" stroke="currentColor" stroke-width="1"/><text x="168.0" y="442.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">6</text><text x="124" y="442.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Power · WH 1.5</text><path d="M150 438.5 L 158 438.5" stroke="currentColor" stroke-width="2"/><rect x="130" y="447" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="457.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">7</text><rect x="158" y="447" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="457.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">7</text><rect x="130" y="462" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="472.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">8</text><rect x="158" y="462" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="472.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">8</text><rect x="130" y="477" width="20" height="13" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="140.0" y="487.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">9</text><rect x="158" y="477" width="20" height="13" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="168.0" y="487.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">9</text><text x="124" y="487.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Ground · BK 1.5</text><path d="M150 483.5 L 158 483.5" stroke="currentColor" stroke-width="2"/><rect x="130" y="492" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="502.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">10</text><rect x="158" y="492" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="502.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">10</text><rect x="130" y="507" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="517.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">11</text><rect x="158" y="507" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="517.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">11</text><rect x="130" y="522" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="532.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">12</text><rect x="158" y="522" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="532.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">12</text><rect x="130" y="537" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="547.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">13</text><rect x="158" y="537" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="547.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">13</text><rect x="130" y="552" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="562.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">14</text><rect x="158" y="552" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="562.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">14</text><text x="184" y="412.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" fill-opacity="0.75">no pin fitted</text><rect x="530" y="412.0" width="134" height="100" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><rect x="530" y="421.0" width="20" height="20" rx="2" fill="#f5f5f5" stroke="currentColor" stroke-width="1"/><text x="540.0" y="434.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">1</text><text x="556" y="434.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Power 1.0</text><rect x="530" y="451.0" width="20" height="20" rx="2" fill="#30a46c" stroke="currentColor" stroke-width="1"/><text x="540.0" y="464.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">2</text><text x="556" y="464.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">LIN 0.35</text><rect x="530" y="481.0" width="20" height="20" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="540.0" y="494.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">3</text><text x="556" y="494.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Ground 1.0</text><path d="M180 363.5 L 292 363.5 C 392 363.5, 430 461.0, 528 461.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M180 363.5 L 292 363.5 C 392 363.5, 430 461.0, 528 461.0" fill="none" stroke="#30a46c" stroke-width="4" stroke-linecap="round"/><path d="M180 438.5 L 292 438.5 C 392 438.5, 430 431.0, 528 431.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M180 438.5 L 292 438.5 C 392 438.5, 430 431.0, 528 431.0" fill="none" stroke="#f5f5f5" stroke-width="4" stroke-linecap="round"/><path d="M180 483.5 L 292 483.5 C 392 483.5, 430 491.0, 528 491.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M180 483.5 L 292 483.5 C 392 483.5, 430 491.0, 528 491.0" fill="none" stroke="#23262b" stroke-width="4" stroke-linecap="round"/><text x="16" y="587" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" font-weight="bold">Car plug X262</text><text x="16" y="600" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">female, 14 cavities</text><text x="16" y="613" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">AMP 1719105-1</text><text x="158" y="587" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" font-weight="bold">Adapter plug</text><text x="158" y="600" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">male, 14 cavities, 3 pins</text><text x="158" y="613" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">VW 1J0 973 837 type</text><text x="664" y="527.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor" font-weight="bold">Adapter plug to the light</text><text x="664" y="540.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">female, 3 cavities</text><text x="664" y="553.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Delphi 35126369</text><text x="340" y="644" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="middle" fill="currentColor" fill-opacity="0.7">Cavity numbers only, not the physical layout. Wire sizes in mm².</text></svg>
<figcaption><em>Model S adapter. The male plug mates with X261 or X262 and carries three pins. The blue turn signal on pin 4 ends at the car's plug.</em></figcaption>
</figure>

### Model X

The Model X is the easy one. Its headlight connectors are X260 on the
left and X261 on the right (one number off from the S, so check which
car's page you're reading). The earlier cars have a 6 pin Molex MX150
housing with only three cavities populated: pin 4 Power, pin 5 LIN,
pin 6 Ground. The Matrix light takes the same 3 pin plug as the Model
S, with the same pinout and the same terminals: pin 1 Power, pin 2 LIN,
pin 3 Ground. The wires stay in the same order, so it's a housing swap
and nothing else.

A note on Tesla's data, because the X is messier than the S here. The
3 pin plug shows up in the SOP14 build that starts in June 2025, as
X260A and X261A. The SOP13 build before it still lists a 6 pin housing
under a new part number, 33472-0679. Tesla also lists the 3 pin housing
under a different maker's number on each car, Delphi 35126369 on the S
and AMP 1-1670917-1 on the X, with identical terminals and seals.

| | Earlier car (SOP11, SOP12) | Matrix plug (as listed for SOP14) |
|---|---|---|
| Connector | X260 left, X261 right | X260A left, X261A right |
| Housing | Molex 33472-0601, black, 6 cavities | AMP 1-1670917-1, 3 cavities |
| Tesla part number | 1015286-00-A | 1080639-00-A |
| Populated cavities | 4, 5, 6 | 1, 2, 3 |
| Power and Ground terminal | Molex 33012-3001 (Tesla 2026017-00-A) | AMP 7-1452671-1 (Tesla 2026036-00-A) |
| Power and Ground seal | Mat seal, part of the housing | AMP 967067-1 |
| LIN terminal | Molex 33012-3004 | AMP 7-1452665-1 (Tesla 2026173-00-A) |
| LIN seal | Mat seal, part of the housing | AMP 967067-2 |
| Power and Ground wire | 1.5 mm² | 1.0 mm² |
| LIN wire | 0.5 mm² | 0.35 mm² |

| Circuit | Earlier pin | Matrix pin | Left wire | Left controller pin | Right wire | Right controller pin |
|---|---|---|---|---|---|---|
| Power | 4 | 1 | Red | X025-A1 | Gray | X010-K2 |
| LIN | 5 | 2 | Blue | X025-J3 | Gray | X011-36 |
| Ground | 6 | 3 | Black | G150 | Black | G160 |

<figure class="schematic">
<svg viewBox="0 0 680 596" role="img" aria-label="Model X adapter design for the left and right headlights, three plugs each. The car plug X260 or X261 is a six cavity female housing with power on 4, LIN on 5 and ground on 6. The adapter has a six cavity male plug that mates with it, pins fitted in 4, 5 and 6. From the male plug, power goes to cavity 1, LIN to cavity 2 and ground to cavity 3 of the three cavity plug that goes to the Matrix light, in the same order. Left side car wires are red power, blue LIN, black ground. Right side car wires are gray power, gray LIN, black ground." style="width:100%;height:auto"><text x="16" y="18" font-family="Verdana,Geneva,sans-serif" font-size="13" text-anchor="start" fill="currentColor" font-weight="bold">Left headlight</text><rect x="16" y="30" width="134" height="190" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><rect x="158" y="30" width="134" height="190" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><rect x="130" y="35" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="52.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">1</text><rect x="158" y="35" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="52.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">1</text><rect x="130" y="65" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="82.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="158" y="65" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="82.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="130" y="95" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="112.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="158" y="95" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="112.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="130" y="125" width="20" height="28" rx="2" fill="#e5484d" stroke="currentColor" stroke-width="1"/><text x="140.0" y="142.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">4</text><rect x="158" y="125" width="20" height="28" rx="2" fill="#e5484d" stroke="currentColor" stroke-width="1"/><text x="168.0" y="142.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">4</text><text x="124" y="142.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Power · RD 1.5</text><path d="M150 139.0 L 158 139.0" stroke="currentColor" stroke-width="2"/><rect x="130" y="155" width="20" height="28" rx="2" fill="#3b82f6" stroke="currentColor" stroke-width="1"/><text x="140.0" y="172.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">5</text><rect x="158" y="155" width="20" height="28" rx="2" fill="#3b82f6" stroke="currentColor" stroke-width="1"/><text x="168.0" y="172.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">5</text><text x="124" y="172.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">LIN · BU 0.5</text><path d="M150 169.0 L 158 169.0" stroke="currentColor" stroke-width="2"/><rect x="130" y="185" width="20" height="28" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="140.0" y="202.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">6</text><rect x="158" y="185" width="20" height="28" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="168.0" y="202.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">6</text><text x="124" y="202.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Ground · BK 1.5</text><path d="M150 199.0 L 158 199.0" stroke="currentColor" stroke-width="2"/><rect x="530" y="75.0" width="134" height="100" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><rect x="530" y="84.0" width="20" height="20" rx="2" fill="#e5484d" stroke="currentColor" stroke-width="1"/><text x="540.0" y="97.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">1</text><text x="556" y="97.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Power 1.0</text><rect x="530" y="114.0" width="20" height="20" rx="2" fill="#3b82f6" stroke="currentColor" stroke-width="1"/><text x="540.0" y="127.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">2</text><text x="556" y="127.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">LIN 0.35</text><rect x="530" y="144.0" width="20" height="20" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="540.0" y="157.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">3</text><text x="556" y="157.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Ground 1.0</text><path d="M180 139.0 L 292 139.0 C 392 139.0, 430 94.0, 528 94.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M180 139.0 L 292 139.0 C 392 139.0, 430 94.0, 528 94.0" fill="none" stroke="#e5484d" stroke-width="4" stroke-linecap="round"/><path d="M180 169.0 L 292 169.0 C 392 169.0, 430 124.0, 528 124.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M180 169.0 L 292 169.0 C 392 169.0, 430 124.0, 528 124.0" fill="none" stroke="#3b82f6" stroke-width="4" stroke-linecap="round"/><path d="M180 199.0 L 292 199.0 C 392 199.0, 430 154.0, 528 154.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M180 199.0 L 292 199.0 C 392 199.0, 430 154.0, 528 154.0" fill="none" stroke="#23262b" stroke-width="4" stroke-linecap="round"/><text x="16" y="235" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" font-weight="bold">Car plug X260</text><text x="16" y="248" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">female, 6 cavities</text><text x="16" y="261" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Molex 33472-0601</text><text x="158" y="235" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" font-weight="bold">Adapter plug</text><text x="158" y="248" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">male, 6 cavities</text><text x="158" y="261" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Molex 33482-3601</text><text x="664" y="190.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor" font-weight="bold">Adapter plug to the light</text><text x="664" y="203.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">female, 3 cavities</text><text x="664" y="216.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">AMP 1-1670917-1</text><text x="16" y="310" font-family="Verdana,Geneva,sans-serif" font-size="13" text-anchor="start" fill="currentColor" font-weight="bold">Right headlight</text><rect x="16" y="322" width="134" height="190" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><rect x="158" y="322" width="134" height="190" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><rect x="130" y="327" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="344.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">1</text><rect x="158" y="327" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="344.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">1</text><rect x="130" y="357" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="374.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="158" y="357" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="374.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="130" y="387" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="140.0" y="404.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="158" y="387" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="168.0" y="404.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="130" y="417" width="20" height="28" rx="2" fill="#9ba1a6" stroke="currentColor" stroke-width="1"/><text x="140.0" y="434.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">4</text><rect x="158" y="417" width="20" height="28" rx="2" fill="#9ba1a6" stroke="currentColor" stroke-width="1"/><text x="168.0" y="434.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">4</text><text x="124" y="434.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Power · GY 1.5</text><path d="M150 431.0 L 158 431.0" stroke="currentColor" stroke-width="2"/><rect x="130" y="447" width="20" height="28" rx="2" fill="#9ba1a6" stroke="currentColor" stroke-width="1"/><text x="140.0" y="464.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">5</text><rect x="158" y="447" width="20" height="28" rx="2" fill="#9ba1a6" stroke="currentColor" stroke-width="1"/><text x="168.0" y="464.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">5</text><text x="124" y="464.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">LIN · GY 0.5</text><path d="M150 461.0 L 158 461.0" stroke="currentColor" stroke-width="2"/><rect x="130" y="477" width="20" height="28" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="140.0" y="494.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">6</text><rect x="158" y="477" width="20" height="28" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="168.0" y="494.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">6</text><text x="124" y="494.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Ground · BK 1.5</text><path d="M150 491.0 L 158 491.0" stroke="currentColor" stroke-width="2"/><rect x="530" y="367.0" width="134" height="100" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><rect x="530" y="376.0" width="20" height="20" rx="2" fill="#9ba1a6" stroke="currentColor" stroke-width="1"/><text x="540.0" y="389.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">1</text><text x="556" y="389.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Power 1.0</text><rect x="530" y="406.0" width="20" height="20" rx="2" fill="#9ba1a6" stroke="currentColor" stroke-width="1"/><text x="540.0" y="419.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">2</text><text x="556" y="419.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">LIN 0.35</text><rect x="530" y="436.0" width="20" height="20" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="540.0" y="449.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">3</text><text x="556" y="449.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Ground 1.0</text><path d="M180 431.0 L 292 431.0 C 392 431.0, 430 386.0, 528 386.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M180 431.0 L 292 431.0 C 392 431.0, 430 386.0, 528 386.0" fill="none" stroke="#9ba1a6" stroke-width="4" stroke-linecap="round"/><path d="M180 461.0 L 292 461.0 C 392 461.0, 430 416.0, 528 416.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M180 461.0 L 292 461.0 C 392 461.0, 430 416.0, 528 416.0" fill="none" stroke="#9ba1a6" stroke-width="4" stroke-linecap="round"/><path d="M180 491.0 L 292 491.0 C 392 491.0, 430 446.0, 528 446.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M180 491.0 L 292 491.0 C 392 491.0, 430 446.0, 528 446.0" fill="none" stroke="#23262b" stroke-width="4" stroke-linecap="round"/><text x="16" y="527" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" font-weight="bold">Car plug X261</text><text x="16" y="540" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">female, 6 cavities</text><text x="16" y="553" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Molex 33472-0601</text><text x="158" y="527" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" font-weight="bold">Adapter plug</text><text x="158" y="540" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">male, 6 cavities</text><text x="158" y="553" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Molex 33482-3601</text><text x="664" y="482.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor" font-weight="bold">Adapter plug to the light</text><text x="664" y="495.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">female, 3 cavities</text><text x="664" y="508.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">AMP 1-1670917-1</text><text x="340" y="584" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="middle" fill="currentColor" fill-opacity="0.7">Cavity numbers only, not the physical layout. Wire sizes in mm².</text></svg>
<figcaption><em>Model X adapter. The male plug mates with X260 or X261, and the three circuits keep their order.</em></figcaption>
</figure>

### What goes into an adapter

An adapter is two plugs and three wires, so with the car's own plug
there are three connectors in each drawing above. The car plug is the
female one already on your harness. The adapter's car end is the male
plug that mates with it. The adapter's light end is the same 3 pin
female plug a Matrix car has.

Tesla's data covers the light end completely. The car end is harder,
because the Electrical Reference only lists harness plugs and the male
half of X261 lives on the old headlight.

On the Model S the 14 pin is the same headlight connector VW, Audi and
Ford used for years. The female on the car is the VW 1J0 973 737
pattern, and the male that mates with it is 1J0 973 837. The original
male went out of production in the early 2020s, so what's left is third
party copies, usually sold as a kit with the pins and seals or as a
pigtail. Search that VW number and you'll find them.

On the Model X the male is a standard MX150 part that Tesla uses
elsewhere on these cars, and it's much easier to find. I matched it to
the car plug by Molex's keying, so give it a test fit before you crimp.

| Part | Model S | Model X | Per adapter |
|---|---|---|---|
| Car end housing, male | VW 1J0 973 837 pattern, third party | Molex 33482-3601 (Tesla 1050561-00-B) | 1 |
| Car end Power and Ground pin | 2.8 mm tab, pins 6 and 9 | Molex 33000-0002, pins 4 and 6 | 2 |
| Car end LIN pin | 1.6 mm tab, pin 1 | Molex 33000-0004, pin 5 | 1 |
| Car end pin 4 | No pin fitted | Not applicable | |
| Light end housing, female | Delphi 35126369 | AMP 1-1670917-1 | 1 |
| Light end Power and Ground terminal | AMP 7-1452671-1, pins 1 and 3 | AMP 7-1452671-1, pins 1 and 3 | 2 |
| Light end LIN terminal | AMP 7-1452665-1, pin 2 | AMP 7-1452665-1, pin 2 | 1 |
| Light end wire seals | AMP 967067-1 (2), 967067-2 (1) | AMP 967067-1 (2), 967067-2 (1) | |
| Wire | 1.0 mm² Power and Ground, 0.35 mm² LIN | 1.0 mm² Power and Ground, 0.35 mm² LIN | |

You need two adapters per car, and they're identical left and right.

![A matched pair of Matrix headlight adapters, three-pin end and car-side end](/assets/img/matrix-adapters/adapters.jpg)
*Small end to the light, big end to the car.*

The lights are also physically different. The "Premium LED" units have
a vertical mounting hole in the inner corner. The Matrix lights have a
horizontal mount point in the same spot, and the plastic inner front
frame on the refresh cars takes both on the same bolt. Matrix housings
are a little smaller and carry a bumper retention clip on the bottom.
On the old lights that's a separate bolt-on piece you pull off with the
light.

## Why the 3 and Y don't need any of this

Matrix conversions on the Model 3 and Y are plug and play with a config
change, and Tesla supports it officially there because the old
headlights aren't made anymore. No adapter, no harness work.

Tesla's stated position on the S and X is that the retrofit isn't
possible, and the reason they give is the connector difference. That's
the whole gap. Same bus, same three circuits, different plug.

You can tap the factory harness instead of using an adapter. I don't
recommend it on a car under warranty.

## Voltage, and the flag that sets it

The "Premium" lights run 12v. The Matrix lights run 16v, stamped right
on the housing.

![Rear of a Model S Matrix headlight housing showing the LED driver module](/assets/img/matrix-adapters/matrix-housing-model-s.webp)
*Model S unit from the back. The finned silver block is the LED driver.*

![Rear of a Model X Matrix headlight housing with the 16V rating on the label](/assets/img/matrix-adapters/matrix-housing-model-x.webp)
*Model X housing. SAE HL 22, LED, 16V.*

Nothing in the adapter does that conversion. The controller voltage is
set by the MCU software. Change the config to Global lights and the car
raises the voltage on that circuit and changes the LIN command version
at the same time. Teslas run on feature flags for the hardware
installed, and this is one of them.

The Palladium cars can do it because of the same parts mess that
started this: they were designed to run both. The capability shipped
with the car and nobody ticked the box.

Gen1 Model S and X can't, and it's two problems, not one. They're 12v
cars, and the Gen1 software branch has no Global light option in it at
all. There's no flag to flip because the code to drive these lights was
never written into that branch. If you have a 2016 car, that's the
answer, and no adapter changes it.

## The process

1. Shut the car down.
2. Pull the plastic cladding and the frunk tub.
3. Unplug the old headlight connectors and plug the new lights in
   loose, sitting in the frunk.
4. Power the car back up.
5. Connect the diagnostic tool and launch Toolbox.
6. Infotainment Dashboard, set Headlight Config to **Global**.
7. Reinstall the software in service mode, or Canbus Redeploy from
   Toolbox.
8. Confirm the config took and the lights actually function. Then shut
   the car down again.
9. Swap the physical lights.
10. Calibrate with the Global procedure in the service manual.

![The finished adapter installed in the car, plugged in behind the fascia](/assets/img/matrix-adapters/adapter-installed.jpg)
*In the car. Nothing cut, nothing spliced, and it comes back out.*

Steps 3 through 8 are the part people skip. You're proving the config
and the lights while everything is still loose in the frunk. Do it the
other way around and you're pulling the fascia off again to figure out
whether it was the config or a connector that wasn't seated. Ask me how
I know. 🙂

The diagnostic access and the media converter side of this is a whole
subject on its own, and it's getting its own post.

## What you give up

Adaptive is not an always-on feature and a bunch of people think theirs
is broken. It needs Auto high beams on and the Adaptive box checked in
the lights menu, and it only engages on very dark roadways. On a lit
street you'll never see it do anything.

The cornering lights are gone. Those are in the silver top section of
the "Premium" headlight and that section isn't functional on a Matrix
light. An update was supposed to reproduce the behavior with the Matrix
segments. It's incredibly subtle. The best I can describe it is the hot
spot of the beam shifting when you turn, and it's nothing like the old
spotter lights coming on. Plan on losing them.

2025 and newer cars don't need any of this, they come with the lights.
They also end the broader recontenting story. Those 2021-2024
controllers carry leftover wiring for front radar, USS, the premium
headlights and more, and that's not an exhaustive list. If even one of
those wires got reused for another function the controllers aren't
compatible. Lots of unknowns still in there.

## After

Done right, there's nothing to see. No warning lights, no service
message, better headlights than the car was sold with. That's held for
nearly everyone who's done it, though I won't claim it's been
universal. When it does go sideways it's almost always the config not
taking or a connector not fully seated, which is why step 8 is in the
list.

The [factory tow hitch](/garage/the-factory-tow-hitch-tesla-says-doesnt-exist/)
post is the long version of a parts hunt, three years chasing a tow
package Tesla says doesn't exist. How I ended up making adapters at the
kitchen table is
[over here](/garage/the-accidental-parts-supplier/).

Next up from the garage: the programming side, and the tools that make
it possible.

Thanks for reading!
