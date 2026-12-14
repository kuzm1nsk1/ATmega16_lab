# ATmega16 Lab

A teaching tool for learning register programming on the ATmega16 microcontroller. Choose what you need, see which register bits are set, and get the matching `main.c`.

**[Open the app](https://kuzm1nsk1.github.io/ATmega16_lab/)**

## Features

- Interactive pinout for the PDIP-40, TQFP-44 and MLF-44 packages
- Clock and fuses, JTAG, watchdog, sleep, EEPROM, GPIO, external interrupts, Timer0/1/2, USART, SPI, TWI (I²C), ADC and analog comparator
- Every register of a peripheral shown bit by bit, with a description on hover
- Click a bit to flip it and the settings update to match
- Generated C code for `avr-gcc`
- English and Croatian, light and dark mode
- Save a project to a file and open it again

## How to use

1. Turn a peripheral on in the list on the left, or click a pin and pick a function.
2. Set what you want it to do in its tab.
3. Switch to **Code** and copy `main.c`.

The app starts with a blank chip every time. Use **Save project** to keep your work.

## Run it offline

Download `ATmega16_lab.html` and open it in a browser. It is a single file with nothing to install. Only the datasheet link needs internet.

## Note

This is a learning aid. Check the generated code and fuse values against the [ATmega16 datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/doc2466.pdf) before using them on real hardware. Wrong fuse bits can stop a chip from being programmed.
