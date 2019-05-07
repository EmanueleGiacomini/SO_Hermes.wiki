# [Sistemi_Operativi] Hermes
![](https://s2.gifyu.com/images/HERMES.gif)

According to some, Hermes is considered the personification of the wind, in fact, he inherits: lightness, speed, inconstancy in purposes, joking mood.

* [Task](#Task)
* [Project Structure](#project_structure)
* [Installation Guide](#install-guide)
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

It will be possible to see communication stats like transmitted/received packets, communication errors and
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

<a name="install-guide"/>

## Installation guide
In order to install Hermes you have to clone it first: 

__In Linux Terminal__

    git clone https://github.com/EmanueleGiacomini/SO_Hermes.git
    cd SO_Hermes


Inside you will find two build folders:

* firmware_build/atmega2560
* host_build

### Firmware
In order to compile the client code, plug the client module and follow the instructions. Replace _<serial-dev>_ with the device where the relay is connected to (ex: /dev/ttyACM0):

__In Linux Terminal__

    cd firmware_build/atmega2560
    make hermes_client.hex AVRDUDE_PORT=<serial-dev>
    make clean

Now unplug the client and plug in the relay module. Again follow the instructions and replace _<serial-dev>_ with the device where the relay is connected to:

__In Linux Terminal__

    make hermes_relay.hex AVRDUDE_PORT=<serial-dev>
    make clean
    cd ../../

### Host
In order to compile the host .elf files simply:

__In Linux Terminal__

    cd host_build
    make

It is possible now to run __hermes_host.elf__. You will need to connect your joystick device and hermes relay via USB.

Usually the serial device is _/dev/ttyACM0_ and the joystick device is _/dev/input/js0_.

If you want to enable the GUI you have to download the gtk library:

```sudo apt install libgtk-3-dev```

You can now use it setting _gui-enable_ to 1. If you don't need it _gui-enable_ must be set to 0.

__In Linux Terminal__

    ./hermes_host.elf <serial-dev> <js-dev> <gui-enable>




