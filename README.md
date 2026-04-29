# Raspberry Pi Pico W - 4x4 Keypad to 12 LEDs Controller

## Overview
This project drives 12 LEDs from a 4x4 membrane keypad using a Raspberry Pi Pico W (RP2040). The provided firmware is preserved as-is (Arduino-style C++ logic) and organized in a clean repository layout with dedicated hardware and architecture documentation.

- Keys `1..8` turn on LED channels 1..8 individually.
- Key `9` turns on LEDs 1..8 together.
- Key `0` turns off LEDs 1..8 together.
- Keys `A..D` turn on LED channels A..D individually.
- Key `*` turns on LEDs A..D together.
- Key `#` turns off LEDs A..D together.

## Repository Structure

```text
.
├── CMakeLists.txt
├── README.md
├── include/
├── src/
│   └── main.cpp
└── docs/
    ├── architecture.md
    ├── wiring.md
    └── wokwi-diagram.json
```

## Components List (from Wokwi diagram)
- 1x Raspberry Pi Pico / Pico W class board (`wokwi-pi-pico`)
- 1x 4x4 membrane keypad (`wokwi-membrane-keypad`)
- 12x LEDs (`wokwi-led`)
  - 8 blue LEDs (labels 1..8)
  - 4 red LEDs (labels A..D)
- 12x LED series resistors: 220Ω (`r1..r12`)
- 4x keypad pull-up resistors: 1kΩ (`rp1..rp4`) to 3.3V on row lines

## GPIO Pin Mapping

| Function | Pico GPIO |
|---|---:|
| LED 1 | GP11 |
| LED 2 | GP10 |
| LED 3 | GP9 |
| LED 4 | GP8 |
| LED 5 | GP7 |
| LED 6 | GP6 |
| LED 7 | GP5 |
| LED 8 | GP4 |
| LED A | GP3 |
| LED B | GP2 |
| LED C | GP28 |
| LED D | GP27 |
| Keypad Row R1 | GP26 |
| Keypad Row R2 | GP22 |
| Keypad Row R3 | GP21 |
| Keypad Row R4 | GP20 |
| Keypad Column C1 | GP19 |
| Keypad Column C2 | GP18 |
| Keypad Column C3 | GP17 |
| Keypad Column C4 | GP16 |

> All LED cathodes are tied to GND. Each LED anode is driven from its GPIO via a 220Ω resistor.

## Build / Flash Options

### Option A: Wokwi Simulation (recommended for current code)
1. Create a new Raspberry Pi Pico project in Wokwi.
2. Replace `diagram.json` with `docs/wokwi-diagram.json` from this repo.
3. Paste `src/main.cpp` into Wokwi firmware editor (Arduino mode).
4. Ensure `Keypad` library is available in Wokwi libraries.
5. Start simulation and press keypad buttons to validate LED behavior.

### Option B: Real Hardware (Pico W) with Arduino Core
Because `main.cpp` uses Arduino APIs (`pinMode`, `digitalWrite`, `delay`) and `Keypad.h`, use an Arduino-compatible Pico core:

1. Install Arduino IDE 2.x.
2. Add Raspberry Pi Pico boards package (Earle Philhower core).
3. Select board: **Raspberry Pi Pico W**.
4. Install library: **Keypad** by Mark Stanley / Alexander Brevig.
5. Copy `src/main.cpp` into an Arduino sketch (`.ino`) without changing logic.
6. Wire hardware per `docs/wiring.md`.
7. Upload and test key mappings.

### Option C: Pico SDK Path
A basic `CMakeLists.txt` scaffold is provided for repository consistency. Porting to pure Pico SDK requires replacing Arduino API calls and the Keypad library with SDK equivalents.

## Wi-Fi Notes
This firmware does not use Wi-Fi. No credentials are required or stored.

## Safety / Electrical Notes
- Use the 220Ω LED resistors to limit current.
- Keep total GPIO current within RP2040 limits.
- Power keypad pull-ups from 3.3V only (not 5V).

See:
- `docs/wiring.md` for physical connectivity
- `docs/architecture.md` for software architecture
