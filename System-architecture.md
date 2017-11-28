# System architecture

This section contains the technical information about the architecture of the system, in other words, the way everything is connected in order to accomplish the proposed goals in the previous sections. It will be a more technical approach, so more advanced language will be used.

## Element list

Taking the list of elements enumerated in other sections, a more detailed explanation of the connections is presented. In order to be more accurate, the used elements will be listed and specified first, defining the pinout of each one and the particular hardware and software tasks. 

| Element | SW Task | HW Task | Reference | Protocol |
| ------------- |-------------|-------------|-------------|-------------|
| IOT Computer | Contains the OS (ChibiOs) and runs the main program | --- | Onion 2+ | --- |
| STM32 | Manage the peripherals on the board | None | Custom board | --- |
| Energy sensor | Measure the energy consumption features | Build common use circuit | ADE7753 | I2C |
| Communication module | Bidirectional communication of measured data | ---| HC-05 (ZS-040) | USART |

***

## ADE7753 related tasks

This integrated circuit from Analog Devices, more formally defined as an Active and Apparent Energy Metering IC with di/dt sensor interface-active and Apparent Energy Metering IC with di/dt sensor interface. All the detailed information about it could be found [here](http://pdf.datasheetcatalog.com/datasheet/analogdevices/296876643ADE7753_prf.pdf).

In the datasheet, a basic use for energy measuring is specified and it was the base of our hardware manufacturing. Taking it as a reference, we design and build a circuit with our own design choices, also a PCB with Kicad software and finally build an actual peripheral. Each phase is detailed below:

**Build common use circuit**

The design, as mentioned before, is based on [NiKiZe](https://github.com/NiKiZe/EMT707CTL) reverse engineering project but with particular modifications by our own. First we have implemented a differential current sensor that avoids using 


## Functional block diagram


