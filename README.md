# Arduino temperature monitoring and secure access

An Arduino Uno system built for an Embedded Systems course. On start it asks for a 6-digit password on a 4x4 keypad, and only after the correct code does it go on to its monitoring loop.

While it runs, the system:

- reads messages arriving over a software serial link (a Bluetooth module) and shows them on a 16x2 I2C LCD
- reads a temperature sensor on A0 once a second and converts the value to degrees Celsius
- switches an output on A3 on when the temperature goes above 29 degrees, and off again below it
- scrolls a welcome message across a MAX7219 LED matrix

The libraries used are `SoftwareSerial`, `Wire`, `LiquidCrystal_I2C`, `MD_MAX72xx` and `Keypad`.

## Files

- `Arduino-Temperature-Access-Report.pdf` - the report: overview, objectives, hardware components, pin connections, how the system works, a section-by-section explanation of the code, notes on the limitations, and the full sketch in the appendix.

The sketch is included inside the report; there is no separate `.ino` file in this repository.
