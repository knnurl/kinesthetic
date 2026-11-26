# Driver board (Kinesthetic v1)

Custom controller PCB for the counter-rotating disc sculpture. One board drives the stepper that turns the bevel differential, two addressable LED channels, and a local pot and button interface or a ToF gesture sensor. It is designed in KiCad 9 (project `KineticRotation_Buck`).

![Top render](images/board-v1-top.png)

## Built boards

Ten boards were built and brought up.

![Assembled driver boards on the bench](images/boards-assembled.jpg)

## Summary

| | |
|---|---|
| Size | 50 x 80 mm, 2 layers, 1.6 mm FR-4, 3 x M3 mounting holes |
| MCU | ESP32-C3 SuperMini (Wi-Fi, through-hole module) |
| Motor driver | TMC2209 SilentStepStick, single-wire UART control, 3.3 V logic |
| Input | 9 to 20 V DC barrel jack (12 V nominal), feeds the motor directly |
| 5 V rail | MP1584EN buck module, then the ESP32 module's own 3.3 V LDO |
| LED output | 2 channels, 3.3 V to 5 V through a 74HCT245, 330 R series resistors |
| Local control | JST-EH 5-pin: pot plus 2 buttons, or a ToF sensor over I2C |

## Circuit notes

- **Power.** The input rail goes straight to the TMC2209 motor supply, with 220 uF bulk and 100 nF local decoupling. An MP1584EN buck module steps it down to 5 V for the LEDs, the level shifter and the ESP32 module. The 5 V rail has 1000 uF of bulk capacitance for LED inrush, plus 100 uF and 100 nF. Using a buck instead of a linear regulator keeps the board cool at 20 V in with LEDs lit.
- **Stepper.** STEP, DIR and EN come from GPIO6, GPIO5 and GPIO7. The TMC2209 UART is wired single-wire: GPIO4 (TX) feeds GPIO10 (RX) through a 1 k resistor, and GPIO10 connects to the driver's PDN_UART pin. MS1 and MS2 are tied to GND, so the driver's UART address is 0. VIO runs at 3.3 V to match the ESP32. Motor current, microstepping and StealthChop are set in firmware over UART.
- **LEDs.** GPIO20 and GPIO21 are buffered by a 74HCT245 powered from 5 V. The HCT input threshold accepts 3.3 V logic, so the WS2812-class LEDs see a full 5 V data swing. Each output has a 330 R series resistor to damp ringing on the cable. In practice only GPIO20 is used: the ESP32-C3 has two RMT TX channels and FastAccelStepper takes one, so the two LED rings are chained on one data line and addressed as segments.
- **Control header (J2).** It has two uses, chosen at build time. In pot and button builds, the pot wiper is on GPIO3 (ADC1), the enable button on GPIO1 and the mode button on GPIO2. In gesture builds, a ToF10120 distance sensor uses GPIO1 (SDA) and GPIO3 (SCL) over I2C. The header supplies 3.3 V, so the pot output stays inside the ADC range.

## Connectors

| Ref | Function | Pinout |
|---|---|---|
| J3 | Power in | Barrel jack, centre positive, 9 to 20 V |
| J4 | Stepper | 1 B1, 2 A1, 3 A2, 4 B2 (bipolar NEMA 17) |
| J1 | LEDs | 1 GND, 2 data 1, 3 data 2, 4 +5 V |
| J2 | Pot and buttons, or ToF | 1 GND, 2 GPIO3 (pot / SCL), 3 GPIO1 (enable button / SDA), 4 GPIO2 (mode button), 5 +3.3 V |

## Files

```
kicad/      KiCad 9 project: schematic, PCB, project file
fab/        Gerbers, Excellon drill, zipped Gerber set for ordering, BOM (CSV)
schematic.pdf
images/     3D renders, top and bottom, and a photo of the built boards
```

The fab outputs were regenerated from the current PCB with `kicad-cli` 9.0. DRC: 0 violations, 0 unconnected items. ERC flags 3 `power_pin_not_driven` errors because the input and buck output rails have no PWR_FLAG symbols. This is a schematic annotation gap, not a circuit fault. C6 is 220 uF in the schematic and BOM but still labelled 200 uF on the PCB footprint, so fit 220 uF.

The custom footprints (`aa_footprints`: ESP32-C3 SuperMini, TMC2209, MP1584EN module, 74HCT245) are embedded in the PCB file, so the board opens without extra libraries.

## Firmware

The firmware is [kinetic_sculpture.ino](../../kinetic_sculpture.ino) in the repo root, built with FastAccelStepper and TMCStepper. Its pin constants match this board. It has three build variants: ToF hand gestures with a web UI and OTA, ToF only, or pot and buttons only.
