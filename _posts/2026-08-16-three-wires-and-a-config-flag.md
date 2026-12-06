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
in the 2023.5. Both got a different front harness. On the S the
connector went to 3 pin where the earlier cars have a 14 pin. On the X
it stayed a 6 pin and only the housing changed. In most cases that's
the only change in the entire harness.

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
<svg viewBox="0 0 680 562" role="img" aria-label="Model S adapter wiring for the left and right headlights. On each side the 2021 fourteen-way plug cavity 1 LIN goes to cavity 2 of the three-way Matrix plug, cavity 6 power goes to cavity 1, cavity 9 ground goes to cavity 3, and the blue turn sync wire on cavity 4 stops. Left side wires are white LIN, red power, black ground. Right side wires are green LIN, white power, black ground." style="width:100%;height:auto"><text x="40" y="20" font-family="Verdana,Geneva,sans-serif" font-size="13" text-anchor="start" fill="currentColor" font-weight="bold">Left headlight, X261</text><rect x="40" y="34" width="130" height="220" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><text x="48" y="52" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" font-weight="bold">2021 car plug</text><text x="48" y="66" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">AMP</text><text x="48" y="80" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">1719105-1</text><text x="48" y="94" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">14-way</text><rect x="150" y="39" width="20" height="13" rx="2" fill="#f5f5f5" stroke="currentColor" stroke-width="1"/><text x="160.0" y="49.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">1</text><rect x="150" y="54" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="64.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="150" y="69" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="79.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="150" y="84" width="20" height="13" rx="2" fill="#3b82f6" stroke="currentColor" stroke-width="1"/><text x="160.0" y="94.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">4</text><rect x="150" y="99" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="109.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">5</text><rect x="150" y="114" width="20" height="13" rx="2" fill="#e5484d" stroke="currentColor" stroke-width="1"/><text x="160.0" y="124.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">6</text><rect x="150" y="129" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="139.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">7</text><rect x="150" y="144" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="154.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">8</text><rect x="150" y="159" width="20" height="13" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="160.0" y="169.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">9</text><rect x="150" y="174" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="184.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">10</text><rect x="150" y="189" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="199.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">11</text><rect x="150" y="204" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="214.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">12</text><rect x="150" y="219" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="229.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">13</text><rect x="150" y="234" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="244.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">14</text><rect x="510" y="94.0" width="130" height="100" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><text x="632" y="112.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor" font-weight="bold">Matrix light plug</text><text x="632" y="126.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Delphi</text><text x="632" y="140.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">35126369</text><text x="632" y="154.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">3-way</text><rect x="510" y="103.0" width="20" height="20" rx="2" fill="#e5484d" stroke="currentColor" stroke-width="1"/><text x="520.0" y="116.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">1</text><rect x="510" y="133.0" width="20" height="20" rx="2" fill="#f5f5f5" stroke="currentColor" stroke-width="1"/><text x="520.0" y="146.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">2</text><rect x="510" y="163.0" width="20" height="20" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="520.0" y="176.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">3</text><path d="M172 45.5 C 300 45.5, 380 143.0, 508 143.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M172 45.5 C 300 45.5, 380 143.0, 508 143.0" fill="none" stroke="#f5f5f5" stroke-width="4" stroke-linecap="round"/><text x="178" y="39.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">LIN · WH 0.35</text><text x="502" y="136.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">LIN 0.35</text><path d="M172 120.5 C 300 120.5, 380 113.0, 508 113.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M172 120.5 C 300 120.5, 380 113.0, 508 113.0" fill="none" stroke="#e5484d" stroke-width="4" stroke-linecap="round"/><text x="178" y="114.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Power · RD 1.5</text><text x="502" y="106.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Power 1.0</text><path d="M172 165.5 C 300 165.5, 380 173.0, 508 173.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M172 165.5 C 300 165.5, 380 173.0, 508 173.0" fill="none" stroke="#23262b" stroke-width="4" stroke-linecap="round"/><text x="178" y="159.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Ground · BK 1.5</text><text x="502" y="166.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Ground 1.0</text><path d="M172 90.5 L 304 90.5" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round" stroke-dasharray="7 5"/><path d="M172 90.5 L 304 90.5" fill="none" stroke="#3b82f6" stroke-width="4" stroke-linecap="round" stroke-dasharray="7 5"/><g stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M312 83.5 L 326 97.5"/><path d="M326 83.5 L 312 97.5"/></g><text x="178" y="84.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Turn sync · BU 0.35</text><text x="334" y="94.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">stops here</text><text x="40" y="294" font-family="Verdana,Geneva,sans-serif" font-size="13" text-anchor="start" fill="currentColor" font-weight="bold">Right headlight, X262</text><rect x="40" y="308" width="130" height="220" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><text x="48" y="326" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" font-weight="bold">2021 car plug</text><text x="48" y="340" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">AMP</text><text x="48" y="354" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">1719105-1</text><text x="48" y="368" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">14-way</text><rect x="150" y="313" width="20" height="13" rx="2" fill="#30a46c" stroke="currentColor" stroke-width="1"/><text x="160.0" y="323.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">1</text><rect x="150" y="328" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="338.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="150" y="343" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="353.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="150" y="358" width="20" height="13" rx="2" fill="#3b82f6" stroke="currentColor" stroke-width="1"/><text x="160.0" y="368.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">4</text><rect x="150" y="373" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="383.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">5</text><rect x="150" y="388" width="20" height="13" rx="2" fill="#f5f5f5" stroke="currentColor" stroke-width="1"/><text x="160.0" y="398.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">6</text><rect x="150" y="403" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="413.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">7</text><rect x="150" y="418" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="428.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">8</text><rect x="150" y="433" width="20" height="13" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="160.0" y="443.0" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">9</text><rect x="150" y="448" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="458.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">10</text><rect x="150" y="463" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="473.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">11</text><rect x="150" y="478" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="488.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">12</text><rect x="150" y="493" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="503.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">13</text><rect x="150" y="508" width="20" height="13" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="518.0" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">14</text><rect x="510" y="368.0" width="130" height="100" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><text x="632" y="386.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor" font-weight="bold">Matrix light plug</text><text x="632" y="400.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Delphi</text><text x="632" y="414.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">35126369</text><text x="632" y="428.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">3-way</text><rect x="510" y="377.0" width="20" height="20" rx="2" fill="#f5f5f5" stroke="currentColor" stroke-width="1"/><text x="520.0" y="390.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">1</text><rect x="510" y="407.0" width="20" height="20" rx="2" fill="#30a46c" stroke="currentColor" stroke-width="1"/><text x="520.0" y="420.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">2</text><rect x="510" y="437.0" width="20" height="20" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="520.0" y="450.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">3</text><path d="M172 319.5 C 300 319.5, 380 417.0, 508 417.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M172 319.5 C 300 319.5, 380 417.0, 508 417.0" fill="none" stroke="#30a46c" stroke-width="4" stroke-linecap="round"/><text x="178" y="313.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">LIN · GN 0.35</text><text x="502" y="410.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">LIN 0.35</text><path d="M172 394.5 C 300 394.5, 380 387.0, 508 387.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M172 394.5 C 300 394.5, 380 387.0, 508 387.0" fill="none" stroke="#f5f5f5" stroke-width="4" stroke-linecap="round"/><text x="178" y="388.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Power · WH 1.5</text><text x="502" y="380.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Power 1.0</text><path d="M172 439.5 C 300 439.5, 380 447.0, 508 447.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M172 439.5 C 300 439.5, 380 447.0, 508 447.0" fill="none" stroke="#23262b" stroke-width="4" stroke-linecap="round"/><text x="178" y="433.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Ground · BK 1.5</text><text x="502" y="440.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Ground 1.0</text><path d="M172 364.5 L 304 364.5" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round" stroke-dasharray="7 5"/><path d="M172 364.5 L 304 364.5" fill="none" stroke="#3b82f6" stroke-width="4" stroke-linecap="round" stroke-dasharray="7 5"/><g stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M312 357.5 L 326 371.5"/><path d="M326 357.5 L 312 371.5"/></g><text x="178" y="358.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Turn sync · BU 0.35</text><text x="334" y="368.5" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">stops here</text><text x="340" y="550" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="middle" fill="currentColor" fill-opacity="0.7">Cavity numbers only, not the physical layout. Wire sizes in mm².</text></svg>
<figcaption><em>Model S. Three circuits move position, and the blue turn signal on pin 4 stops at the adapter.</em></figcaption>
</figure>

### Model X

The Model X is the easy one. Its headlight connectors are X260 on the
left and X261 on the right (one number off from the S, so check which
car's page you're reading). It's a 6 pin Molex MX150 housing before and
after, with the same three cavities populated: pin 4 Power, pin 5 LIN,
pin 6 Ground. Pins 1 through 3 are empty on every build. What changes
is the housing itself. Tesla's data has 33472-0601 on the earlier cars
and 33472-0679 from the SOP13 build that starts in January 2023. The
wires run straight through without changing position, so it's a
housing swap and nothing else.

| | Earlier car (SOP11, SOP12) | Matrix car (SOP13 and later) |
|---|---|---|
| Connector | X260 left, X261 right | X260 left, X261 right |
| Housing | Molex 33472-0601, black, 6 cavities | Molex 33472-0679, black, 6 cavities |
| Tesla part number | 1015286-00-A | 1780313-00-A |
| Populated cavities | 4, 5, 6 | 4, 5, 6 |
| Power and Ground terminal | Molex 33012-3001 (Tesla 2026017-00-A) | Molex 33012-3001 (Tesla 2026017-00-A) |
| LIN terminal | Molex 33012-3004 | Molex 33012-3004 |
| Power and Ground wire | 1.5 mm² | 1.5 mm² |
| LIN wire | 0.5 mm² | 0.5 mm² |

| Circuit | Pin, both ends | Left wire | Left controller pin | Right wire | Right controller pin |
|---|---|---|---|---|---|
| Power | 4 | Red | X025-A1 | Gray | X010-K2 |
| LIN | 5 | Blue | X025-J3 | Gray | X011-36 |
| Ground | 6 | Black | G150 | Black | G160 |

<figure class="schematic">
<svg viewBox="0 0 680 502" role="img" aria-label="Model X adapter wiring for the left and right headlights. Both plugs are six-way with cavities 1 to 3 empty. Cavity 4 power, cavity 5 LIN and cavity 6 ground pass straight through with no change of position. Left side wires are red power, blue LIN, black ground. Right side wires are gray power, gray LIN, black ground." style="width:100%;height:auto"><text x="40" y="20" font-family="Verdana,Geneva,sans-serif" font-size="13" text-anchor="start" fill="currentColor" font-weight="bold">Left headlight, X260</text><rect x="40" y="34" width="130" height="190" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><text x="48" y="52" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" font-weight="bold">Earlier car plug</text><text x="48" y="66" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Molex</text><text x="48" y="80" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">33472-0601</text><text x="48" y="94" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">6-way</text><rect x="150" y="39" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="56.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">1</text><rect x="150" y="69" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="86.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="150" y="99" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="116.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="150" y="129" width="20" height="28" rx="2" fill="#e5484d" stroke="currentColor" stroke-width="1"/><text x="160.0" y="146.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">4</text><rect x="150" y="159" width="20" height="28" rx="2" fill="#3b82f6" stroke="currentColor" stroke-width="1"/><text x="160.0" y="176.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">5</text><rect x="150" y="189" width="20" height="28" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="160.0" y="206.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">6</text><rect x="510" y="34.0" width="130" height="190" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><text x="632" y="52.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor" font-weight="bold">Matrix car plug</text><text x="632" y="66.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Molex</text><text x="632" y="80.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">33472-0679</text><text x="632" y="94.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">6-way</text><rect x="510" y="43.0" width="20" height="20" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="520.0" y="56.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">1</text><rect x="510" y="73.0" width="20" height="20" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="520.0" y="86.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="510" y="103.0" width="20" height="20" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="520.0" y="116.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="510" y="133.0" width="20" height="20" rx="2" fill="#e5484d" stroke="currentColor" stroke-width="1"/><text x="520.0" y="146.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">4</text><rect x="510" y="163.0" width="20" height="20" rx="2" fill="#3b82f6" stroke="currentColor" stroke-width="1"/><text x="520.0" y="176.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">5</text><rect x="510" y="193.0" width="20" height="20" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="520.0" y="206.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">6</text><path d="M172 143.0 C 300 143.0, 380 143.0, 508 143.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M172 143.0 C 300 143.0, 380 143.0, 508 143.0" fill="none" stroke="#e5484d" stroke-width="4" stroke-linecap="round"/><text x="178" y="137.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Power · RD 1.5</text><text x="502" y="136.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Power</text><path d="M172 173.0 C 300 173.0, 380 173.0, 508 173.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M172 173.0 C 300 173.0, 380 173.0, 508 173.0" fill="none" stroke="#3b82f6" stroke-width="4" stroke-linecap="round"/><text x="178" y="167.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">LIN · BU 0.5</text><text x="502" y="166.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">LIN</text><path d="M172 203.0 C 300 203.0, 380 203.0, 508 203.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M172 203.0 C 300 203.0, 380 203.0, 508 203.0" fill="none" stroke="#23262b" stroke-width="4" stroke-linecap="round"/><text x="178" y="197.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Ground · BK 1.5</text><text x="502" y="196.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Ground</text><text x="40" y="264" font-family="Verdana,Geneva,sans-serif" font-size="13" text-anchor="start" fill="currentColor" font-weight="bold">Right headlight, X261</text><rect x="40" y="278" width="130" height="190" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><text x="48" y="296" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor" font-weight="bold">Earlier car plug</text><text x="48" y="310" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Molex</text><text x="48" y="324" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">33472-0601</text><text x="48" y="338" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">6-way</text><rect x="150" y="283" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="300.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">1</text><rect x="150" y="313" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="330.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="150" y="343" width="20" height="28" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="160.0" y="360.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="150" y="373" width="20" height="28" rx="2" fill="#9ba1a6" stroke="currentColor" stroke-width="1"/><text x="160.0" y="390.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">4</text><rect x="150" y="403" width="20" height="28" rx="2" fill="#9ba1a6" stroke="currentColor" stroke-width="1"/><text x="160.0" y="420.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">5</text><rect x="150" y="433" width="20" height="28" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="160.0" y="450.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">6</text><rect x="510" y="278.0" width="130" height="190" rx="6" fill="none" stroke="currentColor" stroke-width="2"/><text x="632" y="296.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor" font-weight="bold">Matrix car plug</text><text x="632" y="310.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Molex</text><text x="632" y="324.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">33472-0679</text><text x="632" y="338.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">6-way</text><rect x="510" y="287.0" width="20" height="20" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="520.0" y="300.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">1</text><rect x="510" y="317.0" width="20" height="20" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="520.0" y="330.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">2</text><rect x="510" y="347.0" width="20" height="20" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/><text x="520.0" y="360.5" font-family="Verdana,Geneva,sans-serif" font-size="9" text-anchor="middle" fill="currentColor" fill-opacity="0.55">3</text><rect x="510" y="377.0" width="20" height="20" rx="2" fill="#9ba1a6" stroke="currentColor" stroke-width="1"/><text x="520.0" y="390.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">4</text><rect x="510" y="407.0" width="20" height="20" rx="2" fill="#9ba1a6" stroke="currentColor" stroke-width="1"/><text x="520.0" y="420.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#111">5</text><rect x="510" y="437.0" width="20" height="20" rx="2" fill="#23262b" stroke="currentColor" stroke-width="1"/><text x="520.0" y="450.5" font-family="Verdana,Geneva,sans-serif" font-size="9" font-weight="bold" text-anchor="middle" fill="#fff">6</text><path d="M172 387.0 C 300 387.0, 380 387.0, 508 387.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M172 387.0 C 300 387.0, 380 387.0, 508 387.0" fill="none" stroke="#9ba1a6" stroke-width="4" stroke-linecap="round"/><text x="178" y="381.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Power · GY 1.5</text><text x="502" y="380.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Power</text><path d="M172 417.0 C 300 417.0, 380 417.0, 508 417.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M172 417.0 C 300 417.0, 380 417.0, 508 417.0" fill="none" stroke="#9ba1a6" stroke-width="4" stroke-linecap="round"/><text x="178" y="411.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">LIN · GY 0.5</text><text x="502" y="410.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">LIN</text><path d="M172 447.0 C 300 447.0, 380 447.0, 508 447.0" fill="none" stroke="currentColor" stroke-width="6" stroke-linecap="round"/><path d="M172 447.0 C 300 447.0, 380 447.0, 508 447.0" fill="none" stroke="#23262b" stroke-width="4" stroke-linecap="round"/><text x="178" y="441.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="start" fill="currentColor">Ground · BK 1.5</text><text x="502" y="440.0" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="end" fill="currentColor">Ground</text><text x="340" y="490" font-family="Verdana,Geneva,sans-serif" font-size="10" text-anchor="middle" fill="currentColor" fill-opacity="0.7">Cavity numbers only, not the physical layout. Wire sizes in mm².</text></svg>
<figcaption><em>Model X. Different housings on each end, straight through in between.</em></figcaption>
</figure>

### What goes into an adapter

The light end of an adapter is the same plug a Matrix car has, so
Tesla's data covers it completely. The car end is the mate for the plug
that's already on your harness, and that half lives on the old
headlight. The Electrical Reference only lists harness plugs, so I
can't give you a Tesla-sourced part number for it.

| Part | Model S | Model X | Per adapter |
|---|---|---|---|
| Light end housing | Delphi 35126369 | Molex 33472-0679 | 1 |
| Power and Ground terminal | AMP 7-1452671-1 | Molex 33012-3001 | 2 |
| LIN terminal | AMP 7-1452665-1 | Molex 33012-3004 | 1 |
| Wire seals | AMP 967067-1 (2), 967067-2 (1) | Mat seal, part of the housing | |
| Car end housing | Mate for AMP 1719105-1 | Mate for Molex 33472-0601 | 1 |
| Wire | 1.0 mm² Power and Ground, 0.35 mm² LIN | 1.5 mm² Power and Ground, 0.5 mm² LIN | |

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
