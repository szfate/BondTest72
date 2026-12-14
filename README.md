# BondTest72

Wirebond integrity tester: a bench instrument for testing bare IC die (up to 72 pads) from [wafer.space](https://wafer.space) runs, controlled by a Raspberry Pi Pico 2 (RP2350).
Test signals are routed through three CH446X analog crosspoint switches to two 41-pin connectors, on which a replaceable adapter board sits. The adapter board carries the DUT connector and any auxiliary components, keeping the main tester board from wearing out.

Firmware, host GUI and tools: [BondTest72-Firmware](https://github.com/szfate/BondTest72-Firmware).

**Datasheets:** [BondTest72-r2-datasheet.pdf](docs/BondTest72-r2-datasheet.pdf) (tester) · [Mezzanine70-r2-datasheet.pdf](https://github.com/szfate/BondTest72-Mezzanine70/blob/main/docs/Mezzanine70-r2-datasheet.pdf) (adapter)

![Board render](docs/board-render.png)

## Specifications

| Parameter | Value |
|-----------|-------|
| Revision | r2 |
| Date | 2026-09-20 |
| Board size | 80 × 90 mm |
| Layers | 4 (F.Cu / In1.Cu / In2.Cu / B.Cu) |
| Thickness | 1.6 mm FR4 |


## Power

The board is powered over the Pico 2's micro-USB connector, which is also the link to the host PC. Two rails are used:

- **VSYS** (≈4.5 V, measured 4.54 V): supplies the CH446X VDD, the SK6812 LEDs, the ICL7660 and the adapter (J4 pin 3). Solder jumper JP1 selects the source: the Pico's VSYS pin (default, pads 1–2 bridged) or VBUS directly.
- **+3.3V**: the Pico 2's onboard regulator (300 mA max). It feeds the pullup current sources, the START pullup and the adapter (J4 pin 2), and is also the ADC reference: the Pico's ADC_VREF pin is not connected.

An ICL7660 charge-pump voltage inverter (or equivalent) generates the negative rail (-VSYS, measured −4.53 V) used as VEE for the CH446X analog crosspoint switches. This lets signals swing below GND without CH446X latch-up.

## Operator Interface

| Ref | Part | Function |
|-----|------|----------|
| SW2 | Push button (EVPBF footprint, LCSC C4365008) | START, active low on GP0, 10 kΩ external pullup (R14) |
| SW1 | Push button (EVQQ2 footprint, LCSC C713484) | RESET, pulls the Pico RUN pin low |
| D1 | SK6812 RGB LED | Status, first in the chain on GP1 |
| D2 | SK6812 RGB LED | Result (PASS/FAIL) |

The LEDs and the START button sit on the right edge of the board so the production panel cannot cover them.

## Signal Routing

Three CH446X analog crosspoint switches (U2–U4, 24 X channels each, 72 channels in total) connect any test channel CH0–CH71 to any of five shared buses (Y0–Y4 on every switch). Each switch has its own DAT/CLK/STB lines from the Pico; RST is shared.

| Bus | CH446X | Function | Pico 2 |
|-----|--------|----------|--------|
| COMA | Y0 | Kelvin sense, 120 pF to GND (C50) | GP27 / ADC1, the measurement input |
| COMB | Y1 | Return to GND through solder jumper JP4 (bridged by default) | — |
| COMC | Y2 | 280 kΩ pullup to +3.3V (R13), ~10 µA source | GP28 / ADC2, debug only |
| COMD | Y3 | 27.4 kΩ pullup to +3.3V (R11), ~100 µA source | GP26 / ADC0, debug only |
| COME | Y4 | 2.49 kΩ pullup to +3.3V (R12), ~1 mA source | — (J1 pin 7) |

The 72 channels go to the 41-pin connectors J3 / J4 (Hirose DF9-41P-1V or compatible; the r2 BOM fits LCSC C21261706). These connect to a removable **adapter board** rather than directly to the DUT. The adapter board carries the DUT-side connector (the high-wear part) and any auxiliary components needed for a given test configuration, such as the self-test resistor and the AT21CS01 EEPROM that identifies the adapter and counts its insertions. Replacing the adapter board instead of the whole tester avoids discarding the tester when the DUT connector wears out. The DUT connector's manufacturer rating is 30 mating cycles; in use, adapters have exceeded 100 (approaching 250), and the firmware retires an adapter after its provisioned lifespan (default 250 insertions). The reference adapter is [BondTest72-Mezzanine70](https://github.com/szfate/BondTest72-Mezzanine70). Solder jumpers and net ties on the main board give room to work around design flaws found after fabrication.

## Connectors

**J4, pins 1–10: adapter control and supply**

| Pin | Signal | Notes |
|-----|--------|-------|
| 1 | GND | |
| 2 | +3.3V | |
| 3 | VSYS | ≈4.5 V |
| 4 | CON6 | GP17, adapter EEPROM SIO (AT21CS01 single-wire), 100 kΩ pulldown (R15) |
| 5 | CON5 | GP18 |
| 6 | CON4 | GP19 |
| 7 | CON3 | GP20 |
| 8 | CON2 | GP21 |
| 9 | CON1 | GP22 |
| 10 | CON0 | GP15 |

The remaining J3 / J4 pins carry test channels CH0–CH71. The connector mounting pins are tied to GND.

**J1: breakout header** (1×7, 2.54 mm, not fitted by default)

| Pin | Signal |
|-----|--------|
| 1 | VSYS |
| 2 | +3.3V |
| 3 | GND |
| 4 | GP16 |
| 5 | GP2 |
| 6 | GP3 |
| 7 | COME (1 mA source bus) |

## Revision History

### r2 (2026-09-21)

Schematic:
- Neighbour testing removed, replaced with 10 µA / 100 µA / 1 mA current sources; pullup resistors (280 kΩ / 27.4 kΩ / 2.49 kΩ) sized from the expected diode voltage drop at each current
- ICL7660 (or alternative) added for the negative VEE supply
- 100 kΩ pulldown on Pico pad 22 (CON6, EEPROM SIO)
- 10 kΩ pullup on Pico pad 1 (START) per the RP2350 A2 errata
- 120 pF capacitor added to the ADC sensing net
- Status LEDs reduced from three to two SK6812
- START button changed (SW2, EVPBF footprint, LCSC C4365008); r1's alternate START switch footprint removed
- Optional TPS7A0533 ADC reference LDO (r1, JP3) removed; ADC_VREF is left unconnected

PCB:
- Board size reduced from 80 × 100 mm to 80 × 90 mm
- LEDs and button moved to the right side of the board so the panel no longer covers the LEDs; Space left for button caps
- Feet marks on the bottom silk enlarged from 8 mm to 10 mm

### r1 (2026-05-12)

Initial release. 80 × 100 mm.

## Files

| File | Description |
|------|-------------|
| `BondTest72.kicad_pro` | KiCad project |
| `BondTest72.kicad_sch` | Schematic |
| `BondTest72.kicad_pcb` | PCB layout |
| `docs/BondTest72-r2-schematic.pdf` | r2 schematic PDF export |
| `docs/BondTest72-r1-schematic.pdf` | r1 schematic PDF export |
| `docs/BondTest72-r2-datasheet.pdf` | Datasheet (tester r2 and Mezzanine70 r2 kit) |
| `production/BondTest72-r2.zip` | r2 gerber/fabrication outputs |
| `production/BondTest72-r2-bom.csv` | r2 bill of materials |
| `production/BondTest72-r2-pos.xlsx` | r2 pick-and-place positions |
| `lib.kicad_sym` | Project symbol library |
| `lib.pretty/` | Project footprint library |
| `df9.pretty/` | Additional footprint library |
| `docs/` | Board renders and documentation images |
| `LICENSE` | CERN-OHL-P v2 licence text |

## License

Copyright 2026 Shenzhen Firefly Agile Technology Co., Ltd.

This source describes Open Hardware and is licensed under the CERN-OHL-P v2.

You may redistribute and modify this source and make products using it under the terms of the [CERN-OHL-P v2](https://cern.ch/cern-ohl). This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-P v2 for applicable conditions.

Source location: https://github.com/szfate/BondTest72

The full licence text is in [LICENSE](LICENSE). The firmware is licensed separately under Apache-2.0.
