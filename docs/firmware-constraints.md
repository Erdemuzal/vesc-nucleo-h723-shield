# Firmware constraints

> No firmware exists for this board. These rules come from datasheets, calculations and simulations. No rule is confirmed by a measurement.

The hardware depends on these rules. If the firmware does not obey them, the board can be damaged.

## 1. Pins

| Signal | Nucleo pin | Function |
|---|---|---|
| PWM_AH / PWM_AL | PE9 / PE8 | TIM1_CH1 / CH1N |
| PWM_BH / PWM_BL | PE11 / PE10 | TIM1_CH2 / CH2N |
| PWM_CH / PWM_CL | PE13 / PE12 | TIM1_CH3 / CH3N |
| DRV_NFAULT | PE15 | TIM1_BKIN (hardware PWM shutdown) |
| DRV_EN_GATE | PE7 | GPIO output |
| DRV_SPI SCK / MISO / MOSI / CS | PC10 / PC11 / PC12 / PD2 | SPI3, CS as GPIO |
| DRV_PWRGD / DRV_NOCTW | PG2 / PG3 | EXTI inputs, warning only |
| ISENSE_A / B / C | PA6 / PB1 / PF10 | ADC1_INP3 / ADC2_INP5 / ADC3_INP6 |
| VSENSE_A / B / C | PA3 / PA4 / PA5 | ADC1_INP15 / ADC2_INP18 / ADC1_INP19 |
| VSENSE_BUS | PF9 | ADC3_INP2 |
| TEMP_MOSFET / TEMP_MOTOR | PF3 / PF5 | ADC3_INP5 / ADC3_INP4 |
| HALL_1 / 2 / 3 | PD12 / PD13 / PD14 | TIM4_CH1 / CH2 / CH3 |
| Encoder SCK / MISO / MOSI / CS | PE2 / PE5 / PE6 / PE4 | SPI4 |
| CAN RX / TX | PD0 / PD1 | FDCAN1 |
| CTRL_IN | PA0 | Analog or pulse input |
| SHIELD_3V3_EN | PD3 | GPIO output, high = +3V3_SW on |
| VSENSE_FILTER_EN / ISENSE_FILTER_EN | PD4 / PD5 | GPIO outputs, high = filter on |
| PWR_HOLD | PF4 | Power hold and button detection |

## 2. Limits

| Item | Limit |
|---|---|
| PWM frequency | 20 kHz |
| Phase current amplitude, validation tests | 10 A |
| Phase current amplitude, bus ≤ 50.0 V | 50 A for a few seconds, 25 A continuous with a heatsink |
| Phase current amplitude, bus 50.0–52.0 V | decreases linearly from 50 A to 25 A |
| Phase current amplitude, bus > 52.0 V | 25 A |
| 10S battery or bench supply | decrease the braking current above 44 V, stop the PWM at 45 V |
| 12S battery | decrease the braking current above 54 V, stop the PWM at 56 V |

- Reason for the current decrease: the switch-node peak must stay below 65 V, the absolute maximum of the DRV8301. Apply the limit to motoring and braking current. Update it in each control cycle.
- **The overvoltage cutoff is mandatory.** Use the ADC3 analog watchdog on VSENSE_BUS to stop the PWM in hardware. Do not use a slow software loop: if the supply cannot take the energy, the bus voltage increases by about 6 V/ms at 25 A braking current and by about 12 V/ms at 50 A.
- Set the cutoff for the supply or battery in use.
- Decrease the motor speed with a limited ramp. With a bench supply, keep the braking current near zero.

## 3. Scale factors

| Signal | Scale |
|---|---|
| VSENSE_BUS | 0.04472 × bus voltage (47 kΩ / 2.2 kΩ), full scale 73.8 V |
| VSENSE_A / B / C | 0.0534 × phase voltage (39 kΩ / 2.2 kΩ), full scale 61.8 V |
| ISENSE_A / B / C | 1.65 V + 20 mV/A (1 mΩ shunt, gain 20), range +72 A / −80 A |

ADC3 codes for VSENSE_BUS (12 bit, 3.3 V reference):

| Bus voltage | ADC voltage | Code |
|---|---|---|
| 44 V | 1.968 V | 2442 |
| 45 V | 2.012 V | 2497 |
| 50 V | 2.236 V | 2774 |
| 52 V | 2.325 V | 2885 |
| 54 V | 2.415 V | 2996 |
| 56 V | 2.504 V | 3108 |

Multiply the measured current by 1 / 0.9967. This corrects the error of the 10 Ω input resistors.

## 4. Start-up sequence

1. Set SHIELD_3V3_EN high. Wait **≥ 10 ms**.
2. Configure SPI3 only now. Before this time, keep PC11 (MISO) in analog mode or as an input without a pull-up.
3. Calibrate the zero level of the current amplifiers with the PWM off (≈ 1.65 V). Read the temperatures.
4. Read DRV_PWRGD and DRV_NFAULT only after +3V3_SW is on.
5. Read VSENSE_A / B / C. Set EN_GATE high **only if all three are below 0.45 V at the ADC** (8.5 V at the phase). If they are higher, the DRV8301 gate drivers may not start. Wait until the motor is slower.
6. Wait 5–10 ms after EN_GATE goes high. Then configure the DRV8301 through SPI.

To switch +3V3_SW off:

1. Stop SPI3 and set PC10, PC11, PC12 and PD2 to analog mode.
2. Set SHIELD_3V3_EN low.
3. Wait **≥ 30 ms** before you set it high again.

## 5. DRV8301

- SPI Control Register 1: OC_ADJ_SET = 14 (0.317 V), OCP_MODE = 01 (latched shutdown). The calculated trip current is about 62 A (hot MOSFETs) to 102 A (25 °C, typical). This is only a short-circuit protection. Measure the trip level.
- **Never apply a low pulse of 10–20 µs to EN_GATE.** The DRV8301 can stop responding until the next power cycle.
  - Quick fault reset: low for ≤ 5 µs, with interrupts disabled.
  - Full reset: low for ≥ 50 µs.
- Only a full reset clears a GVDD overvoltage fault. Examine the board after this fault.
- Use the SPI only at start-up and after a fault. Do not use it periodically during FOC: the SPI traces are near the ISENSE_B signal.
- The supply voltage must not increase faster than 1 V/µs. Do not connect a battery without an antispark connector.

## 6. Current measurement

1. Trigger the injected conversions of ADC1, ADC2 and ADC3 at the same time from TIM1, at the centre of the interval in which all three low-side MOSFETs are on.
2. Sampling time: 16.5 cycles at 36 MHz. ISENSE must be the first channel of each injected group.
3. The signal needs about 2.7 µs to settle after a PWM edge. If the duty of a phase is more than 87 %, discard its sample and calculate it from Ia + Ib + Ic = 0. Limit the modulation: the second-largest duty must be ≤ 87 % (SimpleFOC: `driver.voltage_limit` ≈ 0.87 × `voltage_power_supply`).
4. Keep ISENSE_FILTER_EN low during FOC. The filter adds a delay of about 16 µs. Use it only for the zero calibration or for the average current at low speed.
5. Use the ADC analog watchdogs on the injected conversions as a second overcurrent protection: zero code ± 60 A (ADC1 / ADC2, 16 bit: ± 23831 codes; ADC3, 12 bit: ± 1489 codes).
6. Calibrate the zero level again each time the PWM is off and the current is zero. Measure VREF+ with VREFINT and correct the scale.

## 7. Other inputs

- TEMP_MOTOR (PF5): sampling time ≥ 1 µs.
- SPI encoder (P3): read it only after step 1 of the start-up sequence. AS5047P: SPI mode 1. MT6701: read-only SSI interface.
- Do not use PF11 as an ADC input on this Nucleo board (UM2407 Rev 6, note for SB65).
