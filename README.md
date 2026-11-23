# Custom STM32G431 Development Board

A custom STM32G431 board I designed to run my [BLDC motor controller](https://github.com/jeffersonchen7/bldc-motorcontroller-pcb) for the University of Toronto Supermileage Team (UTSM). It replaces the off-the-shelf microcontroller boards I used before (Raspberry Pi Pico H, then NUCLEO-G431KB). Each motor-control signal has its own screw terminal, and the sensor inputs are filtered on the board.

I designed it myself, from schematic and component selection through PCB layout and manufacturing files.

**Result:** wired to my V1 motor controller in place of its Pico H, the board **ran the motor** using my trapezoidal (six-step) commutation firmware, in the DRV8353RH's 3x PWM mode. This confirmed the PWM and Hall-sensor pins work on real hardware.

![Devboard, KiCad 3D render](docs/board-top.png)

## At a glance

| | |
| --- | --- |
| Board | 2-layer PCB, 52 × 40 mm, assembled by JLCPCB |
| Microcontroller | [STM32G431CBT6](https://www.st.com/en/microcontrollers-microprocessors/stm32g431cb.html), Arm Cortex-M4F at 170 MHz |
| Motor-control I/O | Six complementary PWM outputs (TIM1), three Hall inputs (TIM3), throttle ADC input, SPI to the gate driver |
| Other interfaces | CAN bus (SN65HVD230), I²C, USB-C with ESD protection, SWD debug |
| Power | 5 V from USB-C or a screw terminal, diode-ORed, with a 3.3 V LDO |
| Tools | KiCad, STM32CubeMX, STM32CubeIDE |

## What I worked on

- **Input filtering.** I added RC low-pass filters with cut-offs chosen for each signal: about 159 kHz on the Hall inputs, which removes switching noise but keeps fast edges at high motor speed, and about 1.6 kHz on the slow-changing throttle signal.
- **Power and analog supply.** The 5 V inputs are diode-ORed, so the board runs from USB on the bench or from the vehicle supply without back-feeding either one. A ferrite bead isolates the analog supply from the digital 3.3 V rail.
- **Schematic.** I based the MCU circuitry on ST's [AN5093](https://www.st.com/resource/en/application_note/an5093-getting-started-with-stm32g4-series--hardware-development-boards-stmicroelectronics.pdf) hardware guide, calculated the crystal load capacitors, and checked every pin assignment in STM32CubeMX.
- **Layout and manufacturing.** Decoupling sits at the MCU pins, the crystal is placed close to the MCU, and connectors are grouped along the board edges by function. I produced the Gerber, BOM and placement files for JLCPCB assembly.

## Repository guide

Design files are in [`STM32Devboard/`](STM32Devboard/): the [schematic](STM32Devboard/STM32Devboard.kicad_sch), the [PCB layout](STM32Devboard/STM32Devboard.kicad_pcb), and the [production files](STM32Devboard/production/).

## Next steps

- Drive the V4 vehicle controller (DRV8353RS), using 6x PWM mode and SPI configuration
- Test USB, I²C and CAN
