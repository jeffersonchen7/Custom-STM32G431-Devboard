# Custom STM32G431 Development Board

I started this project because I wanted to learn about embedded hardware and microcontrollers. I picked to build my dev board around the STM32G431 chip since it is specifically designed for motor control, and that eventually this board can integrate alongside my [BLDC motor controller](https://github.com/jeffersonchen7/bldc-motorcontroller-pcb).

For this project I found Phil's Lab online tutorials and the STMicroelectronics datasheets to be the most valuable resources. 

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
- Test USB, I²C and CAN
