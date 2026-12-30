# Bring-up checklist for the first board

> Untested procedure: no board exists yet.

Do the stages in this order. Write each measured value in the column "Result". If a check fails, stop.

Test limits: 12–24 V, supply current limit 5 A, phase current amplitude limit 10 A.

## Test setup

```
Supply (+) ── fuse 5 A ── [10 Ω 10 W, first power-up only] ── Schottky diode ──► P11 (VMOT)
Supply (−) ─────────────────────────────────────────────────────────────────── P12 (GND)
```

- Fuse: rated for the DC voltage of the supply. A 32 V automotive blade fuse is not sufficient for a 10S or 12S battery.
- Diode: 100 V, 20 A class (for example MBR20100CT, both anodes connected) with a heatsink of ≤ 10 °C/W. It prevents current back into the supply. The braking energy then stays on the board, so the overvoltage cutoff in the firmware is mandatory.
- 10 Ω resistor: it limits the first charge current. If VMOT stays much lower than the supply voltage or if the resistor becomes hot, switch the supply off immediately. Remove the resistor before you operate a motor.
- Cables: ≥ 1.5 mm², short, positive and negative twisted together.

## First power-up: bus charge

Bus capacitance C = 6 × 680 µF (C46, C47, C71–C74) + 11 × 4.7 µF (C26, C27, C37, C39–C41, C43, C44, C75–C77) = **4131.7 µF ≈ 4.13 mF** (nominal values).

| Supply | Stored energy ½ C V² | With 10 Ω: peak current | With 10 Ω: charge time (5 τ, 99 %) | Without 10 Ω: charge time at the 5 A supply limit |
|---|---|---|---|---|
| 12 V | 0.30 J | 1.2 A | ≈ 0.21 s | ≈ 10 ms |
| 24 V | 1.19 J | 2.4 A | ≈ 0.21 s | ≈ 20 ms |

- **With the 10 Ω resistor** (first power-up): τ = R C ≈ 41 ms. The peak current is below 5 A, so the supply limit does not operate. The resistor takes the same energy as the capacitors (0.30 J / 1.19 J); this is not a problem for a 10 W part.
- **Without the resistor**: the supply charges the bus with a constant 5 A (t = C V / 5 A). The bus voltage increases by ≈ 1.2 V/ms. This is much slower than the DRV8301 limit of 1 V/µs.
- ASSUMPTIONS: the diode voltage drop and the board current are ignored; the ceramic capacitors have their nominal value (their real value is lower at DC voltage, effect ≤ 1.3 %); the electrolytic capacitor tolerance is not included; the supply limits the current immediately. The output capacitors of a real supply can give a short current peak above 5 A when there is no resistor.

## Power sequence

| Configuration | On | Off |
|---|---|---|
| JP1 removed (USB supplies the Nucleo, Nucleo JP2 = 1-2) | 1. USB, 2. VMOT | 1. VMOT, 2. USB |
| JP1 fitted (shield supplies the Nucleo, Nucleo JP2 = 5-6 EXT) | 1. VMOT, 2. USB | 1. USB, 2. VMOT |

## Stage 0: no power

| # | Check | Where | Limit | Result |
|---|---|---|---|---|
| 0.1 | J1 / J2 pin 1 above CN11 / CN12 pin 1, sockets on the bottom side | J1, J2 | not mirrored | |
| 0.2 | Polarity | C21, C32, C46, C47, C71–C74, diodes, D1, P2–P6 | as on the silkscreen; JST pin 1 = GND | |
| 0.3 | Shunt solder joints | R24, R29, R32 | no solder on the sense pads below the shunt body | |
| 0.4 | Resistance to GND | TP13 (VMOT), TP14 (+5V), TP15 (+3V3), TP7–TP9 (phases) | no short circuit; record the values | |
| 0.5 | Nucleo solder bridges | SB47, SB58 | both open (default) | |
| 0.6 | Spacers | J4, J5 | no contact with the Nucleo connectors | |

## Stage 1: shield only, 12 V, JP1 removed, no Nucleo

| # | Check | Where | Limit | Result |
|---|---|---|---|---|
| 1.1 | BUCK_EN, cold and warm | U3 pin 55 / D10 cathode | > 1.36 V and ≤ 3.78 V | |
| 1.2 | **+5V, before you fit JP1** | TP14 | 4.75–5.25 V | |
| 1.3 | +3V3 | TP15 | 3.22–3.38 V | |
| 1.4 | +3V3 stability (oscilloscope) | TP15 | no oscillation | |
| 1.5 | +3V3_SW | C35 | 0 V | |
| 1.6 | Back-power: Nucleo on the shield, no USB | Nucleo CN11-16 (3V3), CN11-18 (5V) | < 0.3 V | |
| 1.7 | Rails at power-up (oscilloscope) | TP15, C35 | +3V3 ramps in ≈ 4 ms; +3V3_SW stays at 0 V | |
| 1.8 | Supply current | supply | record | |

## Stage 2: Nucleo on USB, JP1 removed, test firmware

| # | Check | Where | Limit | Result |
|---|---|---|---|---|
| 2.1 | Filter lines during Nucleo reset | PD4, PD5 | < 0.3 V | |
| 2.2 | +3V3_SW start-up (trigger on PD3) | TP15, C35 | +3V3_SW settles in ≈ 0.6 ms; +3V3 stays ≥ 3.2 V | |
| 2.3 | SHIELD_3V3_EN low, then high | PD3 | firmware waits ≥ 30 ms | |
| 2.4 | Current-amplifier zero level, PWM off | TP10–TP12 | ≈ 1.65 V | |
| 2.5 | VSENSE_BUS at 12 V and 24 V | PF9 | 0.537 V and 1.073 V | |
| 2.6 | VSENSE_A/B/C, motor stopped | PA3, PA4, PA5 | ≈ 0 V; must be < 0.45 V before EN_GATE goes high | |
| 2.7 | Temperature inputs at 25 °C | PF3, PF5 | PF3 ≈ 1.65 V; PF5 ≈ 3.3 V without a motor NTC | |
| 2.8 | DRV8301 SPI, 5–10 ms after EN_GATE goes high | SPI3 | valid status registers | |
| 2.9 | DRV8301 status lines | PG2, PE15, PG3 | all high | |
| 2.10 | CAN with a second node | P2 | valid frames. The board has a fixed 220 Ω termination | |

## Stage 3: JP1 fitted

| # | Check | Where | Limit | Result |
|---|---|---|---|---|
| 3.1 | Set the Nucleo JP2 to 5-6 "EXT", then fit JP1 | Nucleo LD5 (green) | on | |
| 3.2 | 5V_EXT with the Nucleo load | CN11-6 | 4.75–5.25 V, ≤ 500 mA | |

## Stage 4: switching, 12–24 V

| # | Check | Where | Limit | Result |
|---|---|---|---|---|
| 4.1 | Gate-drive supplies at 20 kHz | C14 / C15 (GVDD), C20 (AVDD), C17 (DVDD) | 9.5–11.5 V, 6.0–7.0 V, 3.0–3.6 V | |
| 4.2 | Gate signals and dead time | gate resistor pads, TP1 (GH_A), TP6 (GL_C) | no shoot-through. Use the result to decide if C81–C86 are necessary | |
| 4.3 | Power-loop inductance of each phase | TP7–TP9 | target ≤ 3 nH; procedure below | |
| 4.4 | Switch-node peak at the highest test voltage | TP7–TP9 | below 65 V with margin | |
| 4.5 | Switch-node undershoot | TP7–TP9 | not below −6 V; if it is, fit D25–D30 (BAV99) | |
| 4.6 | ISENSE_B during a DRV8301 SPI transfer | TP11 | no visible noise | |
| 4.7 | BUCK_EN during PWM | U3 pin 55 / D10 | no buck restart | |
| 4.8 | Load step on +5V | TP14 | no oscillation; record the peak values | |
| 4.9 | Optional: +5V overload through a current-limited load | TP14 | the buck current limit operates | |

## Stage 5: load

| # | Check | Where | Limit | Result |
|---|---|---|---|---|
| 5.1 | Temperatures at 10 A amplitude | Q1–Q6, R24 / R29 / R32, bus capacitors | record | |
| 5.2 | Bus-capacitor temperature in a 25 A test (heatsink necessary) | C46, C47, C71–C74 | calculated ripple ≈ 84 % of the rating at 25 A | |
| 5.3 | ISENSE settling after a PWM edge | TP10–TP12 | ≈ 2.7 µs | |

## Power-loop inductance measurement

Conditions: 12–24 V, ≤ 5 A phase current, 20 kHz PWM, oscilloscope and probe ≥ 200 MHz. Measure at the low-side MOSFET with a short spring ground.

1. Remove the snubber resistor of the phase (R62, R65 or R68).
2. Measure the ringing frequency f1 of the phase voltage after the high-side turn-on edge.
3. Solder a known C0G capacitor Cadd (for example 1 nF, 100 V) from drain to source of the low-side MOSFET. You can use the snubber pads with 0 Ω in the resistor position.
4. Measure f2 at the same voltage and current.
5. Calculate L = (1 / f2² − 1 / f1²) / (4 π² Cadd).
6. Put the snubber parts back. Do the same for the other phases.

If L is more than 3 nH, decrease the current limits in `firmware-constraints.md` before you use a bus voltage near 50 V.
