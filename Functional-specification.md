# Functional specification

As described before, the main goal of the *WAT Harvester* is to gather information about energy consumption and send it to a central unit that is in charge of saving the data in the cloud. It means that the main task to develop are:

1. Energy measuring
2. Measure transfer to central unit
3. Receive and store measures
4. Show measures to the user (homeowner)

The implementation of those functions is defined by the technology constraints regarding the accessible elements, next, we'll detail the used elements and how they work, also the projection to future versions of the prototype.

***

## 1. Energy measuring
### Main element: ADE7753

This energy sensor is the core element of the system. It allows us to get all the features of energy consumption in a non-invasive way. It could be installed as a common electric outlet without needing to break electric connections in the house.

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/wat_harvester_outlet.png">
</p>

A net of harvesters will perform the entire process of getting information of the house energy consumption in order to make profiles. The output of this process is data of Active, Reactive and Apparent Energy, Sampled Waveform, Current and Voltage RMS vs. Time each minute.

## 2. Measure transfer to central unit
### Main element: Bluetooth module HC-05 (Z-040)

Each minute, the **WAT Harvester** sends the measured data via a Bluetooth module as a continuous process to a central unit. It is the local communication interface for the device.

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/wat_bluetooth_send.png">
</p>

## 3. Receive and store measures
### Main element: Local Bluetooth adapter in laptop/pc

A central unit, that will be represented for this prototype by a computer with its Bluetooth adapter, will process data from all the harvesters and store it in the cloud.

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/wat_bluetooth_receiev.png">
</p>

## 4. Receive and store measures
### Main element: Local LAMP stack

Finally, in the cloud, a LAMP server will allow us to have a user interface in order to communicate in real time the measures of the house, predictions on consumption, the history of consumption and the current savings.

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/wat_lamp.png">
</p>

***

## Limitations

* Bluetooth technology does not suit all the needs of the system. The principal constraints are related to the reach of the communication.
* Using Bluetooth brings a problem of noise due to the mix of low-frequency signals with high-frequency.
* Bluetooth connections are limited, having in mind that many harvesters will connect to the central unit
* The central unit must be another device, not a laptop/pc, another hardware implementation must be implemented.
* A LAMP server is not flexible enough to manage a data traffic as the proposed, a server migration to a NoSQL based architecture will suit better the needs.

## Aiming to the future:

* Bluetooth communication will be changed to a LoRa (Low Range) protocol based communication, allowing us to create a better network of harvesters.
* The central unit will be an independent hardware element.
* An integration of hardware with IBM services will be fully implemented (Machine learning, Blockchain, CloudantNoSQL).