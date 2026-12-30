# VESC 6 MK5-derived motor driver shield for NUCLEO-H723ZG

> **Status: Untested prototype: not yet manufactured; no firmware yet.**

This board is a three-phase BLDC / PMSM motor driver. It plugs into an ST NUCLEO-H723ZG (Nucleo-144) through the ST morpho connectors. The Nucleo supplies the microcontroller, the ST-LINK and the USB port. The shield has the power stage, the gate driver, the current and voltage measurement, a 5 V regulator, CAN, and connectors for Hall sensors and an SPI encoder.

The design is made with KiCad 10. The planned firmware is SimpleFOC or custom FOC code. VESC firmware does not run on this board.

![3D view of the top side](images/board-3d-top.png)

*3D view from KiCad, not a photo. Some parts have no 3D model: the MOSFETs Q1–Q6, U4, the test points and the solder pads for the wires.*

## Attribution

**Based on VESC 6 MK5 hardware by Benjamin Vedder (CC BY-SA 4.0).**

- Original schematic: <https://vesc-project.com/node/311>
- The current-measurement circuit with the INA240 uses the VESC 75/300 schematic by Benjamin Vedder (CC BY-SA 4.0) as a reference.
- VESC® is a registered trademark of Benjamin Vedder. This is not an official VESC product.

Main changes from the original:

- The STM32F405, USB, IMU and Bluetooth parts are removed. The Nucleo board replaces the microcontroller.
- MOSFETs: ISC030N10NM6 (100 V). Bus capacitors: 6 × 680 µF, 80 V. Three ceramic capacitors for each half bridge.
- Current measurement: 1 mΩ shunts and INA240A1 amplifiers (original: 0.5 mΩ and AD8418).
- Gate network: 47 Ω turn-on, Schottky diode and 10 Ω turn-off, one RC snubber for each half bridge.
- Bus-voltage divider 47 kΩ / 2.2 kΩ. Buck feedback divider 27 kΩ / 5.1 kΩ (5.04 V nominal).
- A second 3.3 V rail (+3V3_SW) that the firmware switches on.
- Clamp diodes and series resistors on the analog and Hall inputs. Pull-ups on the open-drain outputs of the DRV8301.
- New SPI encoder connector, new jumpers and test points, and a new PCB layout.

## Ratings and validation scope

The table gives **design values**. No value is measured.

| Item | Design value |
|---|---|
| Maximum supply voltage | 50.4 V (12S battery, fully charged) |
| Phase current, continuous | 25 A amplitude, **only with a heatsink** |
| Phase current, peak | 50 A amplitude for a few seconds, bus voltage ≤ 50.0 V |
| PWM frequency | 20 kHz |
| Current measurement range | +72 A / −80 A |
| Board | 126.0 × 133.3 mm, 4 layers |

Phase currents are FOC amplitudes, not rms (rms = amplitude / √2).

**Planned validation scope:** 12–24 V supply, 5 A supply current limit, 10 A phase current amplitude, no heatsink. The project does not plan tests at 50.4 V, 25 A or 50 A. Use the board above the validation scope only at your own risk.

## Files

| Path | Content |
|---|---|
| `ilk-tasarim.kicad_pro` | KiCad 10 project. Open this file |
| `lib/` | Project symbols, footprints and 3D models |
| `fabrication/gerber-drill.zip` | Gerber and drill files |
| `fabrication/jlcpcb-bom.csv` | Parts list for JLCPCB assembly |
| `fabrication/jlcpcb-cpl.csv` | Part positions for JLCPCB assembly |
| `fabrication/schematic.pdf` | Schematic, 5 pages |
| `docs/bring-up.md` | Test procedure for the first board |
| `docs/firmware-constraints.md` | Rules that the firmware must obey |

The notes in the schematic are in Turkish. Some notes name design documents that are not in this repository.

## How to order at JLCPCB

1. Upload `fabrication/gerber-drill.zip`.
2. Set these options:

| Option | Value |
|---|---|
| Layers | 4 |
| Thickness | 1.6 mm |
| Outer copper / inner copper | 1 oz / 1 oz |
| Stack-up | JLC041611-3313A |
| Via covering | Epoxy filled & capped |
| Order remark | `fill all 0.3 mm vias` |
| Solder mask / silkscreen | White / black in the design file; the colour has no electrical function |

   The filled vias are necessary: vias in the MOSFET and capacitor pads can take the solder away from the joints.

3. Select assembly for the **top side**.
4. Upload `fabrication/jlcpcb-bom.csv` and `fabrication/jlcpcb-cpl.csv`.
5. Make sure that all parts are in stock. In November 2026 the stock of BAT46W (C83152) was low. BAT46WQ-7-F (C134400) is a possible replacement.
6. **Examine the placement preview.** Check the position and the polarity of each diode, IC, MOSFET, capacitor and connector. The CPL file has rotation corrections for the JLCPCB part library, but no order has confirmed them.

These parts stay empty on purpose (DNP): C81–C86, C92, D25–D30, R58. Their pads have no solder paste.

## Parts to solder by hand

| Part | Description |
|---|---|
| J1, J2 | 2×35 female sockets, 2.54 mm: CONNFLY DS1023-2x40SF11 (LCSC C47355678), cut from 2×40 to 2×35. Order them separately; they are not in the BOM |
| P8, P9, P10 | Motor phase wires A, B, C |
| P11, P12 | Supply wires: P11 = positive (VMOT), P12 = GND |

**J1 and J2 are on the bottom side.** To solder them:

1. Make sure that the Nucleo has the morpho pin headers on CN11 and CN12 (Samtec TSW-135-07 type, on the top side).
2. Push the sockets onto the Nucleo headers.
3. Put the shield on the sockets. Pin 1 of J1 must be above CN11 pin 1. Pin 1 of J2 must be above CN12 pin 1.
4. Solder the pins from the top side of the shield.

The wire pads P8–P12 have solid copper connections. Use a strong soldering iron or preheat the board.

Use nylon spacers at the holes J4–J7. The board gap is 11.04 mm. At J4 and J5 the space to the Nucleo connectors is small: measure it before you fit a spacer. J8 is the support hole in the power section, and its pad connects to GND.

## Connectors

All JST PH connectors have pin 1 = GND.

| Connector | Pins 1, 2, 3 … |
|---|---|
| P2 CAN | GND, CANL, CANH, +5V |
| P3 SPI encoder | GND, +3V3_SW, SCK, MISO, MOSI, CS |
| P4 Hall sensors, motor NTC | GND, HALL_3, HALL_2, HALL_1, motor NTC, sensor supply (+5V by default) |
| P5 power switch | GND, switch. Contacts closed = board off |
| P6 control input | GND, +5V, signal |

| Jumper | Function |
|---|---|
| JP1 | Fitted: the shield supplies the Nucleo (set the Nucleo jumper JP2 to 5-6 "EXT"). Remove it when USB supplies the Nucleo |
| JP2 | Fitted: the power switch on P5 operates. Removed: the board is always on |
| U11 | Solder jumper for the sensor supply on P4: +5V (default) or +3V3_SW |

## Bring-up

Do the full procedure in [docs/bring-up.md](docs/bring-up.md). Summary:

1. **No power:** check polarity, solder joints and short circuits.
2. **Shield only, 12 V, JP1 removed:** measure +5V (4.75–5.25 V) and +3V3 (3.22–3.38 V).
3. **Nucleo on USB, JP1 removed:** check +3V3_SW, the analog inputs, SPI and CAN.
4. **JP1 fitted:** the shield supplies the Nucleo.
5. **Switching, 12–24 V:** check the gate signals, the power-loop inductance and the voltage peaks.
6. **Load, 10 A amplitude:** measure the temperatures.

Before you write firmware, read [docs/firmware-constraints.md](docs/firmware-constraints.md). The overvoltage cutoff and the current limits are in the firmware, not in the hardware.

## Known limits

- No board exists. Design checks and simulations are the only basis for the values in this document.
- No firmware exists.
- 25 A continuous needs a heatsink of about 7.6 K/W on the bottom of the power section. The bottom copper has phase and switch-node areas: an **electrically insulating** thermal pad is necessary.
- The 50 A limit decreases above 50.0 V, because the DRV8301 absolute maximum is 65 V. The calculation uses a power-loop inductance of 3 nH; measure it on the first board.
- No brake chopper: braking energy goes into the battery or increases the bus voltage. A bench supply usually cannot take this energy.
- No antispark circuit: use an antispark connector (for example XT90-S) on the battery cable.
- Use 5 V push-pull Hall sensors or encoders only while the Nucleo has power, and only if their output is not more than 3.3 V.
- An analog control signal on P6 clips at approximately 3.3 V.
- The CN5 debug connector of the Nucleo is not accessible while the boards are stacked. Program the Nucleo through its ST-LINK USB port.
- KiCad checks: ERC 0 errors, 4 warnings. DRC 0 errors, 30 warnings (16 silkscreen, 14 for the DNP parts without solder paste), 0 unconnected items. All warnings are known and accepted.

## Safety

High current and stored energy can cause burns, fire and injury. The bus capacitors hold energy after you remove the supply. Use a fuse, secure the motor, and do not leave the board without supervision. The design comes without warranty; see the license.

## License

[CC BY-SA 4.0](LICENSE). Copyright © 2026 Erdem Uzal, for the changes and the new parts of the design. Based on VESC 6 MK5 hardware by Benjamin Vedder (CC BY-SA 4.0).
