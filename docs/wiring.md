# Wiring Guide (Raspberry Pi Pico W)

## Summary
This design connects a 4x4 keypad plus 12 independent LED channels to the Pico W. The firmware expects the exact GPIO mapping listed below.

## Keypad Connections

| Keypad Pin | Pico GPIO | Notes |
|---|---:|---|
| C1 | GP19 | Column input/output via Keypad library |
| C2 | GP18 | Column input/output via Keypad library |
| C3 | GP17 | Column input/output via Keypad library |
| C4 | GP16 | Column input/output via Keypad library |
| R1 | GP26 | Row line with 1kΩ pull-up to 3V3 |
| R2 | GP22 | Row line with 1kΩ pull-up to 3V3 |
| R3 | GP21 | Row line with 1kΩ pull-up to 3V3 |
| R4 | GP20 | Row line with 1kΩ pull-up to 3V3 |

### Pull-up Network
From the diagram:
- `rp1..rp4` are 1kΩ pull-ups from R1..R4 to 3V3.
- These resistors are chained on one side and tied to Pico `3V3`.

## LED Connections

| LED Label | Pico GPIO | Series Resistor | LED Cathode |
|---|---:|---:|---|
| 1 | GP11 | 220Ω | GND |
| 2 | GP10 | 220Ω | GND |
| 3 | GP9 | 220Ω | GND |
| 4 | GP8 | 220Ω | GND |
| 5 | GP7 | 220Ω | GND |
| 6 | GP6 | 220Ω | GND |
| 7 | GP5 | 220Ω | GND |
| 8 | GP4 | 220Ω | GND |
| A | GP3 | 220Ω | GND |
| B | GP2 | 220Ω | GND |
| C | GP28 | 220Ω | GND |
| D | GP27 | 220Ω | GND |

## Behavior Mapping by Key Press
- `1..8`: set corresponding LED 1..8 HIGH.
- `9`: set LEDs 1..8 HIGH.
- `0`: set LEDs 1..8 LOW.
- `A..D`: set corresponding LED A..D HIGH.
- `*`: set LEDs A..D HIGH.
- `#`: set LEDs A..D LOW.

## Assumptions
- The Wokwi part is `wokwi-pi-pico`; this project targets **Pico W** pin-compatible hardware.
- Logic level is 3.3V.
- No external transistor stages are used; LEDs are directly GPIO-driven through resistors.
