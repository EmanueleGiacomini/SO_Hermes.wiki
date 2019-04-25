# [Sistemi_Operativi] Hermes
![](https://s2.gifyu.com/images/HERMES.gif)

According to some, Hermes is considered the personification of the wind, in fact, he inherits: lightness, speed, inconstancy in purposes, joking mood.

* [Task](#Task)
* [Project Structure](#project_structure)
***
<a name="task"/>

## Task
Hermes goal is to provide a simple interface to control both in open and closed loop a brushed motor.
Using two nRF24L01 radio modules, it is possible to remote control the servo motor.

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

The Hermes project consists of a computer, 2 ATMega2560, 2 nRF24L01 modules, a joystick and a handful of cables.
Like in the picture, the communication is **full duplex** and there are mainly 3 roles: Host, Relay and Client.

### Host
Composed of a pc and a USB connected joystick, it is the core of the structure. All the commands to control the motor start from here following joystick's pulses.
### Relay
The second protagonist is composed of a ATMega2560 and an nRF24L01 module [correctly connected](https://github.com/EmanueleGiacomini/SO_Hermes/wiki/nRF24L01-module). It is USB connected to the pc and its task is to forward Host's messages to the Client using nRF24L01 via ether or viceversa.
### Client
Last but not least, the Client has the same components as the Relay with a connected motor. It receives Host's packets from the Relay and directly controls the motor using the parameters that were provided in the transmission. It can also generates status packets to be sent to the Host.

