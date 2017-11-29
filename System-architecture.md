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

The design, as mentioned before, is based on [NiKiZe](https://github.com/NiKiZe/EMT707CTL) reverse engineering project but with particular modifications by our own. First we thought in the implementation of a differential current sensor that avoids to cut the wires of the system. We built a Rogowski coil and we succeed in measure the current in a system. However, the signal obtained capture a great quantity of noise. For that reason we decided to use another device for the current measurement. Finally we used a shunt whose response is cleaner in comparison with the Rogowski coil.

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/Rogowski coil.jpg">
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/Rogowski reponse.jpg">
</p>

The shunt has a gain approximately of 100 [mV/A], then it is necessary use a resistor's power for avoid a problem with the power in the PCB. With all this considerations it is possible measure the system's power.

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/Shunt.jpg">
</p>


Otherwise for measuring the voltage of the system it will be use a resistive divider. This divider allows to power the system with a nominal voltage of 120 [V]. The complete PCB circuit is showed in the follow figure:

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/PCB.png">
</p>   

The nucleus of the PCB is the ADE7753 energy sensor. This chip give multiple dates about the energy. These dates have to be configurated with the code.

## Functional block diagram

Functional block diagram illustrates how the peripheries of the system are linked.

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/Block diagram.png">
</p>
