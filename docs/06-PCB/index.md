# PCB Design

## Pressure Sensor PCB

This page documents the final PCB design, manufacturing,
assembly, and verification of my EGR 304 pressure-sensing
subsystem.

The PCB incorporates voltage regulation, atmospheric
pressure sensing, analog signal conditioning, microcontroller
processing, and UART communication.

The PCB was designed using KiCad, manufactured by JLCPCB,
and subsequently assembled, soldered, and functionally
tested.

## PCB Layout

### Front Copper Layer

![Front PCB Layout](Screenshot%202026-11-10%20091611.png)

[View Front PCB Layout (PDF)](PCB-Front.pdf)

### Back Copper Layer

![Back PCB Layout](PCB-Bottom.png)

[View Back PCB Layout (PDF)](PCB-Back.pdf)

## Physical PCB

### Unpopulated PCB - Front

The front of the manufactured PCB before component
installation and soldering.

<img width="570" height="580" alt="image" src="https://github.com/user-attachments/assets/905882d4-547d-4cf2-b2f9-4e14ef16df9e" />


### Unpopulated PCB - Back

The back of the manufactured PCB before component
installation and soldering.

<img width="605" height="623" alt="image" src="https://github.com/user-attachments/assets/f4f14e7c-65f3-4f14-9214-3f2c19cfc485" />


### Completed PCB - Front

The front of the finalized PCB after component
installation, soldering, and functional testing.

<img width="464" height="474" alt="image" src="https://github.com/user-attachments/assets/f9bb0a30-5f7c-4f76-bade-29b988a5d71d" />


### Completed PCB - Back

The back of the finalized PCB showing the soldered
connections following assembly.

<img width="564" height="576" alt="image" src="https://github.com/user-attachments/assets/24b717b0-8874-4d4f-96c8-f61738e133d7" />

[Download Complete PCB Photographs (PDF)](PCB-Pictures.pdf)

## PCB Manufacturing and Verification

The following files contain the completed PCB design,
manufacturing outputs, and verification documentation.

### Manufacturing Verification

#### JLCPCB Design for Manufacturing (DFM)

The following images document the PCB manufacturing
verification performed using JLCPCB's DFM analysis tool.

**PCB Overview**

![JLCPCB PCB Overview](JLCDFM-PCB.png)

**DFM Analysis 1**

![JLCPCB DFM Analysis 1](JLCDFM-DFM1.png)

**DFM Analysis 2**

![JLCPCB DFM Analysis 2](JLCDFM-DFM2.png)

[View Complete JLCPCB DFM Report (PDF)](DFM%20analysis%20report_JLCDFM_GERBER.zip.pdf)

#### KiCad Design Rules Check (DRC)

The following image shows the results of the KiCad
Design Rules Checker.

![KiCad DRC Results](DRC-Analysis.png)

[View KiCad DRC Report (PDF)](DRC-Analysis.pdf)

### Functional Verification

The completed PCB was successfully powered and
functionally tested. The subsystem demonstrated its
ability to acquire pressure measurements, process
analog sensor signals, and transmit digital pressure
data using UART communication.

The successful functional verification demonstrated
that the manufactured PCB was capable of performing
its intended subsystem functions.

### Manufacturing Files

- [Gerber and Drill Files](Brendan-Team202.zip)

### Complete KiCad Project

- [Download Complete KiCad Project](EGR304_PressureSensor_Project.zip)
