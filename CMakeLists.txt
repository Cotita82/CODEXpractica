cmake_minimum_required(VERSION 3.13)
project(pico_w_keypad_led C CXX ASM)

# This repository keeps the original Arduino-style firmware logic unchanged in src/main.cpp.
# If you want to compile with Pico SDK directly, an adaptation layer for Arduino APIs
# (pinMode/digitalWrite/delay/Keypad library) is required.

add_custom_target(firmware_sources ALL
  SOURCES src/main.cpp
)
