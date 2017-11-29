### State machine

The state machine indicates how the system works. The image below illustrates the base process of the system. First at all the system has to initialize. By definition it will last at least one minute before begin the measures. Once the measures begin, the PCB begin its work measuring the energy (Inside the system there is a code that allow to process the collected data of the ADE7753). After this step, the BlueTooth send the legible data to the Central User and it tries to recognize the information. If the Central User recognize everything the data is saved in a database (MySQL) and send the information to the web. This process is repeated constantly.     

<p align="center">
<img src="https://raw.githubusercontent.com/nicosquare/wat_harvester/master/img/State machine.png">
</p>