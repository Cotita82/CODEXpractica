# Firmware Architecture

## Goal
Read keys from a 4x4 keypad and drive 12 LED outputs with deterministic per-key actions.

## Source Layout
- `src/main.cpp`: Original firmware logic, preserved.
- `docs/wiring.md`: Hardware mapping and electrical notes.
- `docs/wokwi-diagram.json`: Simulation wiring source.

## Runtime Flow
1. **Startup (`setup`)**
   - Iterates over all 12 LED GPIO pins.
   - Configures each as output and initializes LOW.
2. **Main Loop (`loop`)**
   - Polls keypad state via `keypad.getKey()`.
   - If a key is detected, executes a `switch` case.
   - Applies direct GPIO updates (single LED or LED groups).
   - Waits 10ms before next cycle.

## Data Structures
- `keys[4][4]`: matrix of keypad character bindings.
- `ledPins[12]`: logical LED index to GPIO mapping.
- `rowPins[4]`, `colPins[4]`: keypad matrix wiring map.

## Design Notes
- No debouncing logic beyond library behavior and a 10ms loop delay.
- LED state is latched by explicit writes (no automatic timeout/reset).
- Wi-Fi peripheral on Pico W is unused.

## Portability
The code is Arduino-style C++ (uses `Keypad.h`, `pinMode`, `digitalWrite`, `delay`).
- For Arduino core on Pico W: portable as-is.
- For Pico SDK C/C++: requires API adaptation while keeping functional behavior unchanged.
