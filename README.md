# ATmega32U4 kitchen timer PCB

I developed the two-layer PCB layout in KiCad from a supplied timer schematic. My work here covers component placement, copper routing, and preparing board files for review. The board measures 99.16 × 96.62 mm and the manufacturing job specifies a thickness of 1.6 mm.

![Top-side KiCad rendering of the kitchen timer](docs/board.png)

## Follow a signal

The two pushbuttons connect to the ATmega32U4 microcontroller. Its 16 MHz crystal supplies a timing reference. The controller can send a pattern of bits to the 74HC595 shift register, which drives segments on the four-digit display. Separate digit-select signals choose which digit shows the pattern. The schematic also includes a buzzer for an audible alert. Countdown firmware, assembly, and a running timer remain unverified.

## Inspect the layout

- Open the [schematic PDF](docs/schematic.pdf) to see the intended electrical connections and the [KiCad project](hardware/kitchen-timer.kicad_pro) to follow the copper.
- Download the [interactive parts list](hardware/BOM/ibom.html) and open it in a browser to locate a component on the board.
- The [STEP model](hardware/step/ATMEGA_Kitchen_Timer.STEP), [layer plots](hardware/plots), and [Gerber and drill files](hardware/gerber) are exports from the original design work. The board still has open connections and needs further review before fabrication.

## Routing review

On the original layout, KiCad flags an open connection between pin 3 of programming header J1 and pin 9 of microcontroller U3. This signal, SCK, carries clock pulses from the programmer so the controller knows when to sample the programming data.

This branch contains the follow-up routing revision. Follow SCK from J1 pin 3 along the back copper layer to a via at (54.90 mm, 58.70 mm), then along the front layer to U3 pin 9. The trace is 0.25 mm wide. The ground copper was refilled after routing.

| KiCad 9.0.1 layout check | [Original layout](https://github.com/kbadr02/atmega32u4-kitchen-timer-pcb/blob/8123a49dd8abfe7ce0b08243430385dfb2c37af2/hardware/kitchen-timer.kicad_pcb) | This revision |
| --- | ---: | ---: |
| Unconnected items | 19 | 18 |
| Design-rule violations | 40 | 40 |
| Schematic parity issues | 0 | 0 |

The SCK open is resolved in the layout. The manufacturing exports and rendering on this branch show the original design work. The other open connections still require review before fabrication.

To repeat the checks, install KiCad 9 with its standard libraries. From the repository root run the following commands. The reported results above use KiCad 9.0.1.

```sh
kicad-cli pcb drc --schematic-parity -o timer-layout.rpt hardware/kitchen-timer.kicad_pcb
kicad-cli sch erc -o timer-schematic.rpt hardware/kitchen-timer.kicad_sch
```
