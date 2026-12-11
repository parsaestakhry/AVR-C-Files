<div align="center">

# ⚙️ AVR Embedded C: Bare-Metal Microcontroller Programs

**Register-level C programs for ATmega16 and ATmega32 microcontrollers, covering GPIO, timers, interrupts, the ADC, LCDs and seven-segment displays.**

![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)
![AVR](https://img.shields.io/badge/AVR-ATmega16%20%2F%2032-E2231A)
![CodeVisionAVR](https://img.shields.io/badge/CodeVisionAVR-compiler-1F6FB2)
![Bare metal](https://img.shields.io/badge/bare--metal-no%20OS-555555)

</div>

---

## Overview

This repository collects the programs I wrote in my **microcontrollers course** in the Computer Engineering bachelor's programme. There's no operating system and no high-level framework: every program controls the hardware directly through the chip's registers (`DDRx`, `PORTx`, `PINx`, `TCCR0`, `TCNT0`, `TIFR`, `ADMUX`, `ADCSRA`, …).

## Topics covered

| Topic | What the programs do | Examples |
| --- | --- | --- |
| **GPIO output** | Blink LEDs, LED chasers and patterns, traffic light sequence | `blinking_led.c`, `led_chaser.c`, `traffic_light.c` |
| **GPIO input** | Read push buttons and react to them | `button_led.c`, `push_led.c`, `button_countdown.c` |
| **Timers / counters** | Exact delays from Timer0 overflow instead of busy loops | `timer_counter.c` |
| **Interrupts** | React to external events with interrupt service routines | `interrupt.c` |
| **ADC & sensors** | Read an LM35 temperature sensor through the 10-bit ADC | `LM35.c` |
| **Displays** | Character LCDs, one and two seven-segment displays, countdowns | `lcd_1.c`, `seven_segment_countdown.c`, `two_seven_segment.c` |

## Repository structure

```
AVR-C-Files/
├── mid-term/         # GPIO fundamentals: LEDs, buttons, chasers, practice projects 1–7
├── practice_final/   # Timers, interrupts, ADC (LM35), LCD, seven-segment, traffic light
└── finals/           # Final exam programs: LCD, interrupts, Timer0 delays, exercises
```

## Toolchain

- **Compiler**: most programs use [CodeVisionAVR](https://www.hpinfotech.ro/cvavr.html) headers (`<mega32.h>`, `<delay.h>`, `<lcd.h>`). `mid-term/blinking_led.c` is written for **avr-gcc** (`<avr/io.h>`, `<util/delay.h>`, 16 MHz clock).
- **Targets**: ATmega16 and ATmega32.

### Building the avr-gcc example

```bash
avr-gcc -mmcu=atmega32 -DF_CPU=16000000UL -Os -o blinking_led.elf mid-term/blinking_led.c
avr-objcopy -O ihex blinking_led.elf blinking_led.hex
avrdude -c usbasp -p m32 -U flash:w:blinking_led.hex
```

## What this taught me

Working at register level means reading datasheets, setting individual bits for prescalers and modes, and thinking about timing in clock cycles. That foundation carries into my current work on **running AI models on embedded hardware**.

## Author

**Parsa Estakhri**: M.Sc. Embedded Systems Engineering, University of Freiburg
[GitHub](https://github.com/parsaestakhry) · [LinkedIn](https://www.linkedin.com/in/parsa-estakhri)
