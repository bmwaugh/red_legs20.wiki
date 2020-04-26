# Overview

The Control Board was created in an attempt to unify existing control systems on Red Legs. Using a STM32F4 microcontroller, in the hope that it will take in sensor data and drive the motors accordingly.

# Main microcontroller
The brain of the board is a [STM32F427](https://www.mouser.com/ProductDetail/STMicroelectronics/STM32F427VGT6?qs=sGAEpiMZZMtVW3vklm5uP9JJkZAX7yme) high performance microcontroller, with 1Mb of flash and CPU capable of operating at 168MHz. Though the chip will not be fully utilized for this project, hopefully it will get more use in the future for more applications.

[[https://www.st.com/content/ccc/fragment/product_related/class_information/class_level_diagram/group0/c7/8f/0b/3c/5f/f0/43/04/stm32_cl1734/files/stm32_cl1734.png/_jcr_content/translations/en.stm32_cl1734.png]]

# Power

The board can be powered using the on board USB micro port, or via the J13 header, using the same connector as the power board. 

Voltage isolation protection is done by two diodes D4 and D5, to prevent shorting when both the USB is plugged in and battery is turned on. 

The board offers two voltage levels, 3.3V and 5V. Most pins on the STM32F427 are 5V-compliant, which means there is no need for level shifters, however using 3.3V is recommended. 

# Clock

The microcontroller is equipped with two external clock, a 31.768kHz for low speed peripherals, and 8MHz as a high speed clock. 

# Programming Interface

Programming the microcontroller is done via a JTAG/SWD interface, connected to J11 header on the PCB. Flashing can be done by pulling boot header J1 low and use ST-LINK programmer on the board.

# Communication
The board can communicate through a serial interface with the help of the on board FTDI chip. This can be done by connecting an USB cable to the Micro USB port. This can be useful for debugging purposes.

# Breakout header
Most of the pins on the STM32 chip is connected to four rows of breakout headers on the board. The exceptions are pins `PH0`, `PH1`, `PC14`, and `PC15` as they are being used for the external oscillators. These pins are otherwise marked as `NC` (Not Connected) on the control board
