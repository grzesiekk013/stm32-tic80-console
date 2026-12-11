# stm32-tic80-console

> **Status: Under Construction** 
> This project is actively being developed. Hardware designs and firmware features are subject to change.

A custom DIY mini handheld console powered by an STM32 microcontroller, built to natively run TIC-80 games written in Lua.

---

## Project Goals

- Run TIC-80 games developed by **HMI (UMG)** directly on the STM32 without manual code conversion.
- Implement a custom **Lua-to-C API wrapper** to bridge TIC-80 functions with the embedded hardware:
  - Graphics rendering on the TFT screen
  - Audio synthesis and playback
  - Hardware input polling (buttons and analog stick)
  - Main game loop execution (`TIC()`, `BOOT()`, etc.)

---

## Hardware

- **MCU:** STM32F411 ("Black Pill" development board)
- **Display:** ST7789 IPS TFT (min. 240x240 px resolution)
- **Controls:**
  - PSP 300x analog joystick
  - Tactile push buttons
- **Audio:** mini speaker output
- **Power:**
  - LiPo battery
  - LiPo charging module *(Note: standalone charger without over-discharge protection due to parts availability)*
- **Enclosure:** Custom 3D-printed case

---

## Software & Tech Stack

- **Language:** Embedded C
- **Scripting Engine:** Official Lua C library (`lua.c`) integrated into the firmware
- **IDE & Configuration:** STM32CubeIDE + STM32CubeMX (HAL/LL drivers)

---

## Roadmap

- [x] Basic hardware selection and architecture planning
- [ ] Display driver setup (ST7789 via SPI + DMA)
- [ ] Lua VM integration on STM32F411
- [ ] Implementation of core TIC-80 API functions (`spr`, `map`, `cls`, `btn`, etc.)
- [ ] Sound engine implementation
- [ ] PCB / breadboard prototyping and custom case design

## Gallery

### Enclosure IDEA
<img src="images/enclosure_idea.png">

### Hardware used
<img src="images/hardware_used.jpg">

### AI Generated IDEA
<img src="images/ai_design_idea.jpg">

### Schematics
<img src="images/schematics.png">