# Schematic

## Overview

This schematic illustrates the final electrical design of my
pressure-sensing subsystem for the EGR 304 environmental
monitoring project.

The circuit incorporates a PIC18F57Q43 Curiosity Nano,
a CFSensor XGZP6878A15115KPA pressure sensor, an MCP6004
operational amplifier, and an L7805ABV-DG 5V voltage regulator.

The subsystem receives 9V DC through a barrel jack.
A 750 mA fuse provides overcurrent protection, while
the voltage regulator supplies regulated 5V power.

The pressure sensor produces an analog voltage corresponding
to the measured atmospheric pressure. The MCP6004 operational
amplifier and RC low-pass filter provide signal conditioning
before the signal is processed through the RA0 ADC input
of the microcontroller.

The microcontroller processes the pressure measurement and
transmits the resulting data through UART1 using an 8-pin
ribbon cable connector. The circuit also incorporates an LED,
a pushbutton, jumpers, and additional connections for
testing and future expansion.

The manufactured PCB was successfully powered and
functionally tested.

## Final Schematic

<img width="2445" height="1680" alt="Electrical schematic of the pressure-sensing subsystem" src="https://github.com/user-attachments/assets/0497d139-c314-4e0d-a9e7-9b561a600dd1" />

**Figure 1:** Final electrical schematic of the pressure-sensing
subsystem.

## Resources

The final electrical schematic and editable KiCad project
are available below.

[Download Schematic PDF](EGR-304_Pressure-Sensor.pdf)

[Download KiCad Project ZIP](EGR_304_Schematic_First_Updated_Nov09.zip)
