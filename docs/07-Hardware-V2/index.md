---
title: Hardware V2.0
---

## Overview

The first version of the pressure-sensing subsystem
successfully demonstrated pressure measurement,
analog signal conditioning, microcontroller processing,
and UART communication.

However, several opportunities for improvement were
identified during the design, assembly, and testing
process. A second hardware revision would focus on
improving assembly, reducing unnecessary component
complexity, improving connectivity, and increasing
maintainability.

## Proposed Hardware Improvements

### Through-Hole Pressure Sensor

The current pressure sensor presented difficulties during
assembly due to its small connections and mounting
requirements.

For Hardware V2.0, I would select a pressure sensor with
a through-hole package. This would simplify soldering,
provide stronger mechanical connections, and reduce
the likelihood of damaging the sensor during assembly.

A through-hole sensor would also be more consistent
with the other components used on the PCB.

### Single-Channel MOSFET-Input Operational Amplifier

The current design uses an MCP6004, which contains four
operational amplifiers in a single package. However,
the pressure-sensing subsystem only requires one
operational amplifier.

For Hardware V2.0, I would select a single-channel
MOSFET-input operational amplifier compatible with
the existing 5V power supply and analog signal range.

This would reduce the number of unused connections,
simplify the schematic, and reduce the amount of PCB
space required for signal conditioning. It could also
reduce overall power consumption.

### Dedicated Ribbon Cable Connector

The current design uses an 8-pin header to establish
communication between the individual subsystems.

For Hardware V2.0, I would incorporate a dedicated
keyed ribbon cable connector directly onto the PCB.

This would provide a more secure connection between
subsystems, simplify system assembly, and reduce
the possibility of connecting the ribbon cable in
the incorrect orientation.

It would also make connecting and disconnecting the
subsystem easier during testing and troubleshooting.

### Replaceable Fuse

The current design incorporates a 750 mA fuse that
is soldered directly onto the PCB. If the fuse fails,
it must be desoldered before it can be replaced.

For Hardware V2.0, I would incorporate a PCB-mounted
fuse holder with a replaceable fuse. This would allow
the fuse to be replaced without soldering equipment
or modifications to the PCB.

This improvement would increase maintainability,
reduce repair time, and reduce the risk of damaging
the PCB during fuse replacement.

The fuse rating would also be reevaluated based on
the measured operating and startup current of the
subsystem.

## Supporting Schematic

The following schematic illustrates the original
hardware design and provides the basis for the
proposed Hardware V2.0 improvements.

<img width="2445" height="1680" alt="Electrical schematic of the pressure-sensing subsystem" src="https://github.com/user-attachments/assets/0497d139-c314-4e0d-a9e7-9b561a600dd1" />


## Conclusion

Hardware V2.0 would prioritize ease of assembly,
maintainability, component efficiency, and reliable
connections between subsystems.

Replacing the pressure sensor with a through-hole
alternative, utilizing a single-channel operational
amplifier, incorporating a dedicated ribbon cable
connector, and implementing a replaceable fuse
would improve the overall design without significantly
changing the primary functionality of the subsystem.
