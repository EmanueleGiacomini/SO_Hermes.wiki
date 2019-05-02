It is the Hermes final purpose to be able to remote control an electric motor. We decided to use a Pololu 25D 75:1 High Power gearmotor equipped with a 48 CPR quadrature encoder.

![](https://a.pololu-files.com/picture/0J3799.600x480.jpg?03a71976857bd4e6d447a7cd8817f31c)

This motor offers great performance in terms of precision and power efficency. It is not possible to directly control it using Arduino as it draws more than 20mA supplied by any digital pin. We use a [VHN5019](https://www.pololu.com/product/1451) motor driver.


Each motor (named Joint in the hermes space) is defined by a 4-tuple 

    (Control, Status, Params, encoder_idx)

Each element contains a set of variables needed to sense/control the joint.
## Control
Control is the interface to handle the joint, in particular it is formed by two parmeters:
* mode
    * Disabled
    * Direct
    * PID
* speed [0, 255]

The Direct mode let the user control the joint in direct PWM mode or Open loop mode. While in this mode, encoder data will be recorded but not used by the system.

The PID mode will enable a closed feedback loop between the joint and the encoder module, therby garanting a precise encoder ticks per cycle.

![](https://upload.wikimedia.org/wikipedia/en/thumb/1/11/PID-feedback-loop-v1.png/640px-PID-feedback-loop-v1.png)

## Status
Status interface gives the user status data of the joint.
* Encoder ticks
* Desired speed
* Measured speed

Encoder ticks and desired speed will be updated by the joint system regardless of the mode used.
Measured speed however, makes sense only in PID mode.

## Params
Params interface let user set multiple parameters regarding the joint system:
* Direction pin
* PWM pin
* Kp
* Ki
* Kd
* Max I
* Max Output
* dt (Delta Time)
* idt (Inverse dt)

## Encoder_idx
In order to work in PID mode, each joint requires an encoder. In the ATmega2560, we decided to use the entire I/O Register B for encoder sensing. Each pair of close pins may be used for quadrature decoding. This enables the chip to handle 4 different encoders. It is possible to see encoder configuration in the following scheme
    
    /-J3-/  /-J2-/  /-J1-/  /-J0-/ 
    0 - 0 - 0 - 0 - 0 - 0 - 1 - 1    <- Encoder mask
    13  12  11  10  50  51  52  53   <- Arduino mapped pins
    PB7 PB6 PB5 PB4 PB3 PB2 PB1 PB0  <- ATmega2560 PORTB

The Encoder index represent the pair of pins on which the encoder is attached (example: e_idx = 0 => PB1-PB0 are used).

***

Except the Encoder Index, each of the other interfaces is represented by a specific packet that can be transmitted / received to/from the client:

* Control -> MotorControlPacket
* Status -> MotorStatusPacket
* Params -> MotorParamsPacket