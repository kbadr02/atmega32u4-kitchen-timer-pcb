# ATmega32U4 kitchen timer PCB

A two-layer timer board built around an ATmega32U4. A 74HC595 shifts segment data to a four-digit display, two pushbuttons provide input, and a buzzer provides an audible output. The design includes a USB Mini-B connector, a 3.3 V regulator, and an AVR in-system programming header.

![Top-side KiCad rendering of the kitchen timer](docs/board.png)

## Explore the design

Start with the [schematic PDF](docs/schematic.pdf) to trace the display, controls, power, and programming circuits. Open the [KiCad project](hardware/kitchen-timer.kicad_pro) to inspect the native schematic and layout. The manufacturing job specifies a 99.16 × 96.62 mm board with two copper layers and a thickness of 1.6 mm.

The [interactive bill of materials](hardware/BOM/ibom.html) pairs components with their board positions. Download the HTML file and open it in a browser. The [board STEP model](hardware/step/ATMEGA_Kitchen_Timer.STEP), [layer plots](hardware/plots), and [Gerber and drill exports](hardware/gerber) document the mechanical and fabrication work.

## Design status

The layout is a design in progress. KiCad 9.0.1 reported 40 design-rule violations, 19 unconnected items, and zero schematic parity issues. The schematic electrical-rule check reported 71 findings. These exports capture that revision. Assembly, timer firmware, and bench operation are unverified.
