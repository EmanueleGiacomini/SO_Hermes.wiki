# [Sistemi_Operativi] Hermes
![](https://www.petitademas.com/wp-content/uploads/2016/06/hermes_loop.gif)

## Task
Hermes' goal is to provide the user with a simple interface to control in both open and closed loops a servo motor.
Using two nrf24l01 radio modules, it is possible to remote control the servo motor.
The communication between the modules is **Error Checked** in order to avoid transmission and reception errors.
The user will be able to set the motor's parameters like
* pinout
* PID parameters:
    * Kp
    * Ki
    * Kd

And will be able to see communication stats like transmitted/received packets and communication errors
In the future we will implement re transmission of lost packets

## Project Structure


