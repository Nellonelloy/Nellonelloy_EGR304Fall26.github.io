---
title: Individual Block Diagram
tags:
- tag1
- tag2
---

## Overview

This block diagram illustrates the power distribution, pressure
sensing, signal conditioning, processing, and communication
functions of the final pressure-sensing PCB.

The board receives 9 V DC power through a barrel jack.
A 750 mA fuse provides overcurrent protection before the
L7805ABV voltage regulator reduces the supply voltage to 5 V.
The regulated voltage supplies the components within the
5 V power domain indicated by the dotted boundary.

The XGZP6878A15115KPA pressure sensor produces an analog
voltage corresponding to atmospheric pressure. The signal
is conditioned using an MCP6004 non-inverting operational
amplifier and an RC low-pass filter before being transferred
to the RA0 ADC input of the PIC18F57Q43 Curiosity Nano.

The microcontroller processes the pressure measurement and
transmits the resulting data to the team system through an
8-pin ribbon cable connector using UART1. A pushbutton
connected to RD0 and an LED connected to RF5 provide
additional functionality for testing and troubleshooting
the subsystem.

## Final Individual Block Diagram

<img width="725" height="747" alt="image" src="https://github.com/user-attachments/assets/1b5ee65e-2a5e-4224-a4b7-9e55a49bd581" />

## Product Requirements

Each element of the block diagram contributes to meeting
the team's product requirements.

| Component | Contribution to Product Requirements |
|---|---|
| 9 V Barrel Jack | Provides an external power connection for independent subsystem operation. |
| 750 mA Fuse | Provides overcurrent protection to improve electrical safety and reliability. |
| L7805ABV Voltage Regulator | Provides a stable 5 V supply for the subsystem components. |
| XGZP6878A15115KPA Pressure Sensor | Measures atmospheric pressure to provide the required environmental data to the team system. |
| MCP6004 Operational Amplifier | Conditions the analog pressure signal before microcontroller processing. |
| RC Low-Pass Filter | Reduces high-frequency noise in the analog pressure signal to improve measurement stability. |
| PIC18F57Q43 Curiosity Nano | Converts the analog sensor signal into digital data, calculates pressure, and communicates with the team system. |
| Pushbutton | Provides a manual input for testing microcontroller functionality. |
| LED | Provides visual feedback to assist with subsystem verification and troubleshooting. |
| UART1 | Enables serial communication between the pressure-sensing subsystem and the team system. |
| 8-Pin Ribbon Cable Connector | Provides a standardized electrical interface between team subsystems, including communication signals, spare connections, and common ground. |

## Resources

The final block diagram and its source files are available below.

[Download Block Diagram PDF](Individual-Block-Diagram-Final.pdf)

[Download Block Diagram Source Files](Individual_Drawing.zip)
