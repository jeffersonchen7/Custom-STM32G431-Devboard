# Custom STM32G431 Development Board

I started this project because I wanted to learn about embedded hardware and microcontrollers. I built it around the STM32G431chip since it is specifically designed for motor control, and that eventually this board can integrate alongside my [BLDC motor controller](https://github.com/jeffersonchen7/bldc-motorcontroller-pcb).

For this project I found Phil's Lab online tutorials and the STMicroelectronics datasheets to be the most valuable resources.

I validated the board by using it to run [V1.3 of my motor controller](https://github.com/jeffersonchen7/bldc-motorcontroller-pcb/tree/v1.3), which spun a 24 V BLDC motor. (Both boards used screw terminals so I was able to connect them nicely. The dev board replaced the Pico H). I also used it to feed digital test signals into my [FPGA logic analyzer](https://github.com/jeffersonchen7/FPGA-Mixed-Signal-Oscilloscope).

![Devboard, KiCad 3D render](docs/board-top.png)

## At a glance

| | |
| --- | --- |
| Board | 2-layer PCB, 52 × 40 mm, assembled by JLCPCB |
| Microcontroller | [STM32G431CBT6](https://www.st.com/en/microcontrollers-microprocessors/stm32g431cb.html), Arm Cortex-M4F at 170 MHz, LQFP-48 |
| Motor-control I/O | Six complementary PWM outputs (TIM1), three Hall inputs (TIM3), throttle ADC input, SPI to the gate driver |
| Other interfaces | CAN bus (SN65HVD230), I²C, USB-C with ESD protection, SWD debug |
| Power | 5 V from USB-C or a screw terminal, diode-ORed, with a 3.3 V LDO |
| Tools | KiCad, STM32CubeMX, STM32CubeIDE |

## Repository guide

Design files are in [`STM32Devboard/`](STM32Devboard/): the [schematic](STM32Devboard/STM32Devboard.kicad_sch), the [PCB layout](STM32Devboard/STM32Devboard.kicad_pcb), and the [production files](STM32Devboard/production/).

## Next steps

- Drive the V4 vehicle controller (DRV8353RS), using 6x PWM mode and SPI configuration
