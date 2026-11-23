# Custom STM32G431 Development Board

A custom STM32G431 microcontroller board I designed to drive my [three-phase BLDC motor controller](https://github.com/jeffersonchen7/bldc-motorcontroller-pcb) for the University of Toronto Supermileage Team (UTSM). It replaces the off-the-shelf NUCLEO-G431KB on that controller with a board built for the job. Every motor-control signal the controller needs comes out on its own labelled screw terminal, and the Hall sensor and throttle inputs are filtered on-board.

I did the full design myself: requirements, schematic, component selection, PCB layout and manufacturing outputs. The assembled board has **driven a BLDC motor controller with my own commutation firmware**, confirming the pinout and motor-control peripherals on real hardware.

![Devboard, KiCad 3D render](docs/board-top.png)

## Results

| Test | Result |
| --- | --- |
| Driving my V1 [BLDC motor controller](https://github.com/jeffersonchen7/bldc-motorcontroller-pcb) (DRV8353RH gate driver) | **Ran the motor** with trapezoidal (six-step) commutation in the gate driver's 3x PWM mode |
| Pin assignment | TIM1 PWM, Hall inputs and gate-driver control all worked as assigned in the schematic |
| Integration | Replaced the controller's Raspberry Pi Pico H. Both boards use screw terminals, so I wired them together with jumper wires and made no changes to either board |

## At a glance

| | |
| --- | --- |
| Board | 2-layer PCB, 52 × 40 mm, ground pours on both layers and copper pours for the 5 V power paths |
| Microcontroller | [STM32G431CBT6](https://www.st.com/en/microcontrollers-microprocessors/stm32g431cb.html): Arm Cortex-M4F at 170 MHz, 128 KB flash, LQFP-48 |
| Clock | External crystal, with load capacitors calculated from the crystal's load capacitance and estimated stray capacitance |
| Power | 5 V from USB-C or a screw terminal, diode-ORed through Schottky diodes. AP2112K 3.3 V LDO. Ferrite bead and local decoupling isolate the analog supply (VDDA) |
| USB | USB-C (USB 2.0) with 5.1 kΩ CC pull-downs and USBLC6-2SC6 ESD protection |
| Motor-control I/O | Six complementary PWM outputs (TIM1), three Hall inputs (TIM3), throttle input, SPI to the gate driver |
| Other interfaces | CAN bus (SN65HVD230 transceiver), I²C with pull-ups, 3 spare ADC inputs, 2 GPIOs |
| Debug | SWD header for ST-LINK, reset button, power LED |
| Tools | KiCad, STM32CubeMX |

## Why build it

The motor controller originally used a NUCLEO-G431KB. That worked, but it meant fly-wiring the gate-driver, Hall sensor and throttle signals to header pins, with no filtering on the inputs. This board is designed around the motor controller's actual interface:

- **Gate-driver PWM.** TIM1's three complementary channel pairs (CH1–3 and CH1N–3N) go to a 6-pin terminal in order, matching the six-input mode of the DRV8353RS gate driver.
- **Gate-driver configuration.** SPI1 has its own terminal for setting the DRV8353RS's gate-drive current, dead time and protection thresholds.
- **Hall sensors.** The three Hall inputs go to TIM3 CH1–3, so the timer's built-in Hall-sensor interface can do the commutation timing in hardware. The terminal also supplies 5 V and GND for the sensors.
- **Vehicle bus.** An on-board CAN transceiver connects the controller to the rest of the car's electronics.

## What I worked on

- **Input filtering.** The motor controller is electrically noisy, so I added RC low-pass filters on the sensor inputs and sized the cut-off frequency for each signal:
  - Hall sensors: 1 kΩ / 1 nF, f<sub>c</sub> ≈ 159 kHz. This removes switching spikes but still passes fast Hall edges at high motor speed.
  - Throttle: 1 kΩ / 1 µF, f<sub>c</sub> ≈ 1.6 kHz. The throttle changes slowly, so a much lower cut-off gives a cleaner ADC reading.
- **Power design.** Diode-ORed 5 V inputs let the board run from USB on the bench or from the vehicle's 5 V supply, without back-feeding either source. The analog supply is separated from the digital 3.3 V rail by a ferrite bead, and the ADC uses the MCU's internal voltage reference (VREFBUF).
- **Schematic from the reference designs.** I based the MCU core circuitry (decoupling, reset, boot configuration, crystal) on ST's [AN5093](https://www.st.com/resource/en/application_note/an5093-getting-started-with-stm32g4-series--hardware-development-boards-stmicroelectronics.pdf) hardware guide and the NUCLEO-G431RB schematic, and checked every pin assignment against the peripherals in STM32CubeMX.
- **PCB layout.** Placed decoupling capacitors at the MCU's supply pins and kept the crystal close to the MCU with short traces. USB D+/D− pass through the ESD protection right at the connector. The 5 V input and USB power paths use copper pours rather than thin traces. Connectors sit along the board edges, grouped by function, so the wiring harness to the motor controller stays tidy.
- **Manufacturing outputs.** Produced Gerbers, drill files, BOM and pick-and-place files for JLCPCB assembly, and fixed silkscreen issues (text over vias and overlapping labels) before release.

### Design notes

- **PB8 / BOOT0.** On the STM32G431 the I²C1 SCL pin (PB8) is shared with BOOT0. To use it for I²C, the firmware has to set the option bytes so the MCU ignores the BOOT0 pin, otherwise a pull-up on the I²C line can start the MCU in the bootloader.

## Pinout

| Connector | Signals |
| --- | --- |
| J5: Gate-driver PWM | TIM1 CH1N, CH2N, CH3N, CH1, CH2, CH3 |
| J7: SPI | NSS, SCK, MISO, MOSI |
| J8: Hall sensors | 5 V, H1, H2, H3, GND |
| J6: Analog | ADC1 IN1, IN2, IN3, throttle |
| J3: CAN | CAN−, CAN+ |
| J4: Power | 5 V in, GND |
| J10: GPIO | GPIO 1, GPIO 2 |
| J1: SWD | 3.3 V, SWDIO, SWCLK, GND |
| J2: I²C | 3.3 V, SCL, SDA, GND |
| J9: USB-C | 5 V power and USB 2.0 data |

## Repository guide

Design files are in [`STM32Devboard/`](STM32Devboard/):

- [`STM32Devboard.kicad_sch`](STM32Devboard/STM32Devboard.kicad_sch): schematic
- [`STM32Devboard.kicad_pcb`](STM32Devboard/STM32Devboard.kicad_pcb): PCB layout
- [`production/`](STM32Devboard/production/): Gerbers, BOM and placement files for JLCPCB
- [`Footprints.pretty/`](STM32Devboard/Footprints.pretty/), [`Symbols.kicad_sym`](STM32Devboard/Symbols.kicad_sym) and [`Models/`](STM32Devboard/Models/): custom footprints, symbols and 3D models

## Status and next steps

The board has been manufactured, assembled by JLCPCB, and tested driving the V1 motor controller. Next:

- Test it with the V4 vehicle controller (DRV8353RS), using 6x PWM mode and SPI configuration
- Test the remaining interfaces: USB, I²C and the spare ADC inputs
- Use the CAN interface to send motor telemetry to the rest of the vehicle

> [!NOTE]
> This is an active student engineering project, not a certified product.
