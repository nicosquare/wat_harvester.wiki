# State machine

The state machine indicates how the system works. The image below illustrates the base process of the system. First at all the system has to initialize. By definition it will last at least one minute before begin the measures. Once the measures begin, the PCB begin its work measuring the energy (Inside the system there is a code that allow to process the collected data of the ADE7753). After this step, the BlueTooth send the legible data to the Central User and it tries to recognize the information. If the Central User recognize everything the data is saved in a database (MySQL) and send the information to the web. This process is repeated constantly.     

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/State machine.png">
</p>

# Prototype

## PCB

First we built the PCB model like showed below. For testing it we used a 60 [W] bulb, a variac for varying the voltage, and an oscilloscope for reading the exit signal. However, we had a problem with the voltage regulator of the circuit. The Vcc tension that power the sensor were just of approximately 1.5 [Vdc]. 

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/final PCB .jpg">
</p>

Otherwise, as an effect of the change for measuring current, we had to put other resistances for avoid problems of dissipated power. The experimentation is like we show in the second figure below. In effect, there is a problem with Vcc that has to be resolved.   

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/Failed test.jpg">
</p>

## BlueTooth

We succeed in send messages from the BT module to a mobile phone using an Android application. 

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/BT working.jpg">
</p>
