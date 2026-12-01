# PIC16F877A-Automotive-ECU
Companion files for the book "From PIC16F877A Registers to Automotive ECUs" by Taj-Eddin Elhamadi: tested MPLAB X projects (XC8 v2.46 / MPASM), Proteus 8.16 circuits and reusable drivers for every example, from the first LED to a 3-PIC automotive ECU on I2C
# PIC16F877A-Automotive-ECU

Companion files for the book **From PIC16F877A Registers to Automotive ECUs**
by **Taj-Eddin Elhamadi**.

From the first blinking LED in assembly to a mini automotive ECU built from three PICs on an I2C bus:
61 tested programs for the PIC16F877A (and PIC16F876A), with their MPLAB X projects and Proteus circuits.

## Download

Go to **[Releases](https://github.com/Taj-eddin/PIC16F877A-Automotive-ECU/releases)** and download the latest ZIP archive.
The archive is protected by a password, which is given in the book (Preface, *Companion files*).

## What is in the archive

- `projects/` — one MPLAB X project per program of the book (61 projects, Chapters 4 to 23), each with the Proteus circuit on which it was tested
- `lib/` — the driver library: LCD (parallel and I2C), ADC, PWM, UART, I2C master and slave, EEPROM,
  fault memory (DTC), LM75, HC-SR04, tick, buzzer and number formatting
- `README.md` — how to build and simulate each program, and the list of programs by chapter

## Tools

MPLAB X IDE v5.30 (with MPASM), XC8 v2.46 (free mode), Proteus 8.16.

## Contents of the book

| Part | Chapters |
|---|---|
| I. Foundations | 1 Microcontrollers and the PIC family · 2 Architecture, memory, clock and reset · 3 Instruction set |
| II. Assembly to understand the hardware | 4 MPLAB X and MPASM · 5 Timers · 6 Interrupts |
| III. Embedded C with XC8 | 7 From assembly to C with XC8 · 8 LCD library and number formatting |
| IV. Peripherals in C | 9 ADC · 10 PWM · 11 Capture · 12 USART · 13 I2C · 14 EEPROM, watchdog and sleep · 15 Software peripherals |
| V. Automotive embedded systems | 16 Automotive embedded concepts · 17 TPMS · 18 Headlights and DRL · 19 Cooling fan · 20 Parking assistance · 21 EV battery management · 22 EV pedal, motor drive and immobilizer |
| VI. Final project: a mini automotive ECU | 23 Mini automotive ECU: three PICs on I2C, fault memory, watchdog |

## Online course

The author also teaches this subject on Udemy:
[PIC Microcontrollers: Assembly to Embedded Systems](https://www.udemy.com/course/pic-microcontrollers-assembly-to-embedded-systems)

## Errata

If you find an error, please open an *Issue* on this repository.
