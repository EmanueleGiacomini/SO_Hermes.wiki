# [Sistemi_Operativi] Hermes
![](https://s2.gifyu.com/images/HERMES.gif)

According to some, Hermes is considered the personification of the wind, in fact, he inherits: lightness, speed, inconstancy in purposes, joking mood.

* [Task](#Task)
* [Project Structure](#project_structure)
***
<a name="task"/>

## Task
Hermes goal is to provide a simple interface to control both in open and closed loop a brushed motor.
Using two nrf24l01 radio modules, it is possible to remote control the servo motor.

The communication between the modules is **Error Checked** in order to avoid transmission and reception errors.

The user will be able to receive incoming data from the motor, and to set the following parameters:
* Motor pinout
* PID parameters:
    * Kp
    * Ki
    * Kd

It will be possible to see communication stats like transmitted/received packets and communication errors and
we will also implement the retransmission of lost packets.
  
<a name="project_structure"/>

## Project Structure
![](https://i.ibb.co/mRbNrzr/Hermes-scheme.jpg)

TODO

