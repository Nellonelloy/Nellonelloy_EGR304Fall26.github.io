---
title: Welcome
---

<center>
<font size="6">Brendan's Datasheet</font><br>
as part of<br>
<font size="8">Weather Reader</font><br>
for<br>
<font size="5">Team 202</font><br>

**Final Submission: 12/7/2026**
</center>

## Introduction

My name is Brendan, an Electrical Systems Engineering
student at Arizona State University. This datasheet
documents my individual contributions to the design,
development, manufacturing, programming, and verification
of our team's environmental monitoring system.

## Project Summary

Our EGR 304 team project involved designing and developing
an environmental monitoring system capable of measuring
environmental conditions.

My individual contribution focused on designing and
manufacturing a PCB that incorporates a pressure sensor,
operational amplifier, low-pass filter, voltage regulator,
and PIC18F57Q43 Curiosity Nano microcontroller to measure
and process atmospheric pressure data.

The subsystem communicates with the team's other PCBs
through UART, allowing the collected measurements to be
displayed on a central LCD screen.

My pressure-sensing subsystem is one of four PCBs that
make up our environmental monitoring system. The other
subsystems measure light and humidity and display the
collected environmental data.

For a more detailed explanation of the overall system
design, objectives, and integration, visit our
[Team Report](https://asu-egr304-2026-f-202.github.io/ASU-EGR304-2026-F-202/).

## My Contribution

My contribution to the Weather Reader is the
pressure-sensing subsystem. The subsystem measures
absolute atmospheric pressure as an analog voltage,
conditions the signal, converts it into digital data,
and calculates the corresponding pressure measurement.

The processed pressure measurement is transmitted
through UART over a ribbon cable to the team's
display subsystem.

My responsibilities included component selection,
electrical design, power budgeting, PCB layout,
manufacturing preparation, soldering, firmware
development, troubleshooting, and subsystem verification.

## Project Documentation

The following sections document the design, development,
manufacturing, and verification of my pressure-sensing
subsystem.

### 1. Block Diagram

This section presents the subsystem architecture,
including signal flow, power distribution, and
communication with the other team subsystems.

[View Block Diagram](01-Block-Diagram/)

### 2. Component Selection

This section compares potential components for the
pressure-sensing subsystem and provides engineering
justification for the selected components, including
the pressure sensor, voltage regulator, and power supply.

[View Component Selection](02-Component-Selection/Component-Selection.md)

### 3. Bill of Materials

This section provides a detailed list of the components
required to construct the final pressure-sensing subsystem,
including component specifications, quantities,
manufacturers, suppliers, and associated costs.

[View Bill of Materials](03-BOM/BOM.md)

### 4. Schematic

This section presents the electrical schematic for the
pressure-sensing subsystem. The design includes a
PIC18F57Q43 microcontroller, pressure sensor,
voltage regulator, operational amplifier,
low-pass filter, and ribbon cable connector.

[View Schematic](04-Schematic/EGR_304_Schematic_First.pdf)

### 5. Power Budget

This section provides the estimated power consumption
of the subsystem and verifies that the selected
power supply and voltage regulator can provide
sufficient current to operate the subsystem.

[View Power Budget](05-Power-Budget/Power-Budget.md)

### 6. PCB Design and Manufacturing

This section documents the final PCB layout,
manufacturing preparation, design rule checks,
design for manufacturing verification, Gerber files,
and supporting KiCad design files.

[View PCB Design](06-PCB/)

### 7. Resources

This section provides the complete MPLAB X firmware
project used to operate the final pressure-sensing
subsystem, including analog-to-digital conversion,
pressure calculations, and UART communication.

[View Resources](07-Resources/)

## Conclusion

The pressure-sensing subsystem was successfully designed,
manufactured, assembled, programmed, and verified.

The completed subsystem measures atmospheric pressure,
processes the sensor output, and transmits pressure
measurements through UART for integration with the
team's environmental monitoring system.
