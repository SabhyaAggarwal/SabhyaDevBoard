# SabhyaDevBoard

A tiny RP2040 development board (18 x 35 mm) with a built-in USB-C plug, 16 MB of flash, a 40-pin flat cable connector and a stainless steel case.

![Front of the board](renders/front.png)

## Order it

Everything to order is in `production/`. `bom.csv` lists every item and price: five finished units cost about $246 before customs duty and GST (1 January 2027).

### Boards: JLCPCB

Unzip `production/pcb-production.zip`, then:

1. Upload `SabhyaDevBoard.zip` and set: 4 layers, 0.8 mm thick, black, ENIG, plugged vias.
2. Turn on PCB Assembly: Standard, both sides. Under Advanced Options, set "Depanel boards & edge rail before delivery" to Yes.
3. Upload the `bom.csv` and `positions.csv` **from inside the zip**. The `bom.csv` outside the zip is the shopping list.
4. Tick **U1 (the USB-C plug)**. JLCPCB leaves it unticked because it only fits certain board thicknesses; it is made for 0.8 mm boards like this one.
5. In the placement preview, check that the RP2040's dot is next to the small white arrow and that the BOOTSEL button's legs sit on its pads.

### Case: JLC3DP

Upload `production/case-top.step` and `production/case-bottom.step`, and choose SLM, 316L stainless steel. Each case also needs two 1.5 x 4 mm steel pins and a little two-part metal epoxy.

## First use

1. Hold BOOTSEL while plugging the board into a computer. A drive named `RPI-RP2` appears.
2. Copy a `.uf2` file onto it. The board restarts and runs it.

The board has no LED, so a blink example shows nothing on its own. Use a program that prints over USB for the first test. Test each board before gluing its case shut.

## Flat cable connector

40 pins, 0.5 mm pitch, contacts on the bottom. Pins 1 and 40 are marked on the board. GPIO pins are 3.3 V only.

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | VBUS (5 V) | 21 | GPIO0 |
| 2 | GND | 22 | GPIO12 |
| 3 | 3.3 V | 23 | GPIO13 |
| 4 | GPIO29 / ADC3 | 24 | GPIO14 |
| 5 | GPIO28 / ADC2 | 25 | GPIO15 |
| 6 | GPIO27 / ADC1 | 26 | GPIO10 |
| 7 | GPIO26 / ADC0 | 27 | GND |
| 8 | GPIO24 | 28 | GPIO9 |
| 9 | GPIO23 | 29 | GPIO8 |
| 10 | GPIO22 | 30 | GPIO3 |
| 11 | GPIO21 | 31 | GPIO4 |
| 12 | GPIO20 | 32 | GPIO7 |
| 13 | GPIO19 | 33 | GPIO5 |
| 14 | GND | 34 | GPIO6 |
| 15 | GPIO18 | 35 | GPIO2 |
| 16 | GPIO17 | 36 | GPIO1 |
| 17 | GPIO16 | 37 | GPIO11 |
| 18 | RUN (reset) | 38 | 3.3 V |
| 19 | SWDIO | 39 | GND |
| 20 | SWCLK | 40 | VBUS (5 V) |

GPIO25 is not connected.

## Folders

- `production/`: the files to order from
- `CAD/`: the case, including a version with the board inside
- `PCB/`: the KiCad design
- `renders/`: pictures and videos
