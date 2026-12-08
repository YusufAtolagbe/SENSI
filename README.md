# SENSI: Single Environmental Sensing Instrument

A small, hobbyist-friendly I²C breakout board that puts temperature, humidity, pressure, altitude, light and gas sensing on one tiny PCB. Designed in KiCad for the **8th PCB Design Contest by PCBWay**.

<!-- Add a photo or render of the board here -->
<!-- ![SENSI board](images/sensi-board.png) -->

## Overview

SENSI is built around two sensors, the **BME680** and the **TSL25911FN**, and talks to your microcontroller over I²C using just six pins. It works with 5V systems (through an onboard LDO) and with 3-3.3V systems (through a dedicated pin), so it plugs into most hobby boards without level-shifting headaches.

## Features

- Temperature, humidity, gas and atmospheric pressure sensing (BME680)
- Altitude estimation, derived from the pressure reading
- Ambient light sensing (TSL25911FN)
- Wide input range: 5-13.25V on the input pin
- 3.3V operation, with a 3-3.3V pin that works as either an input or an output
- Onboard power LED
- Schottky OR-ing so power from the 3.3V pin never back-feeds the regulator
- Can power small external circuits from the 3.3V pin (up to 150mA) when running from the regulator
- Simple 6-pin, 0.1" header

## Pinout

| Pin | Name | Description |
|-----|------|-------------|
| 1 | 5V-13V IN | Main power input, feeds the onboard LDO |
| 2 | 3-3.3V IN/OUT | Power in for 3-3.3V systems, or 3.3V output when powered from pin 1 |
| 3 | SCL | I²C clock |
| 4 | SDA | I²C data |
| 5 | INT | Interrupt output |
| 6 | GND | Ground |

## Power

There are two ways to power SENSI:

1. **From 5-13V on pin 1.** The AP2210N-3.3TRG1 LDO steps this down to 3.3V for the board. Pin 2 then acts as a 3.3V output you can use to power external circuitry (max 150mA).
2. **From 3-3.3V on pin 2.** Use this if your system already has a 3.3V rail. The regulator isn't needed in this case.

A BAT54 Schottky diode ORs the two sources on the 3.3V bus, so current from an external 3.3V supply doesn't flow back into the regulator. The red power LED lights whenever the board is powered.

## Specifications

| Parameter | Value |
|-----------|-------|
| Input voltage range | 5 to 13.25V |
| Operating voltage | 3.3V |
| Supply current | 14mA |
| Max output current (3.3V pin) | 150mA |
| Operating temperature | 0 to 65°C |
| Storage temperature | -40 to 85°C |
| Interface | I²C (SCL, SDA) plus INT |

## Bill of Materials

### Main components

| Part | Part number | Function | Approx. price |
|------|-------------|----------|---------------|
| Environmental sensor | BME680 | Temperature, humidity, gas, pressure | $8.65 |
| Light sensor | TSL25911FN | Ambient light | $1.67 |
| LDO regulator | AP2210N-3.3TRG1 | 5-13V to 3.3V | |
| Schottky diode | BAT54 | 3.3V bus OR-ing | |
| LED | LTST-C170KRKT | Power indicator | |
| Header | Samtec TSW-106-07-T-S | 6-pin male header | |

### Passive components

| Value | Part number | Notes |
|-------|-------------|-------|
| 470Ω resistor | ERA-6AEB471V | LED current limiting |
| 4.7kΩ resistor | ERA-6AEB472V | I²C pull-ups |
| 0.1µF capacitor | CL21B104KBCNNNC | Samsung Electro-Mechanics |
| 1µF capacitor | CL21B105KBFNNNE | Samsung Electro-Mechanics |
| 2.2µF capacitor | CL21B225KPFNNNE | Samsung Electro-Mechanics |
| 10µF capacitor | CL21B106KOQNNNE | Samsung Electro-Mechanics |
| 22µF capacitor | CL21A226MAYNNNE | Samsung Electro-Mechanics |

All passives are available from Digi-Key.

## Repository contents

```
SENSI/
├── hardware/        # KiCad project: schematic and PCB layout
├── docs/            # Schematic PDF, board renders
└── README.md
```

<!-- Adjust the tree above to match your actual folders -->

## Getting started

1. Connect **GND** to your microcontroller's ground.
2. Power the board using either pin 1 (5-13V) or pin 2 (3-3.3V).
3. Connect **SDA** and **SCL** to your microcontroller's I²C pins. The 4.7kΩ pull-ups are already on the board.
4. Optionally connect **INT** to a GPIO if you want to use the interrupt output.
5. Read the sensors with your favourite I²C libraries (for example, the Bosch BME68x driver and a TSL2591 library).

## Design files

Both the schematic and the PCB layout were created in **KiCad**. Open the project file in the `hardware/` folder to view or modify them.

## Contest

This project is an entry in the **8th PCB Design Contest by PCBWay**.

## Author

Made by Oladotun, Lagos State University (LASU).

## License

<!-- Add your license of choice here, e.g. MIT for software, CERN-OHL or CC BY-SA for hardware -->
