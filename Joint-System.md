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

***

# PID System

![](https://upload.wikimedia.org/wikipedia/en/thumb/1/11/PID-feedback-loop-v1.png/640px-PID-feedback-loop-v1.png)

The PID control system is a feedback loop system used to control (usually industrial) processes. It works by computing an error **e(t)** by comparing the desired speed (or setpoint) with the measured speed

    e(t) = ds - ms

The output of the system is formed by 3 different components:

* Proportional
* Integrative
* Derivative

It is possible to fine tune the PID behaviour by editing its 3 main parameters (Kp, Ki, Kd).

## Proportional
The proportional control (__P__) is the most straightforward: high error means high output.
The output formula is:

    outP=Kp*e

This control alone cannot ensure the convergence to 0 of the error. A low Kp results in an high steady state error; on the other hand an high Kp causes oscillations of the systems, if not unstability. In order to fix this, I and D controls are used.

![](https://circuitdigest.com/sites/default/files/inlineimages/u/PID-controller-Proportional-response.png)

## Integrative
The Integral control is used to reduce the steady state error to 0. It works by integrating the error over time, ensuring a convergence to zero in a finite ammount of time (can become a large ammount of time). The output formula is:

    outI(t)=outI(t-1) + Ki*e*dt

The I system alone can be used to control a process, but usually in a slow time. This is why often PI control system are used.

![](https://circuitdigest.com/sites/default/files/inlineimages/u/PID-controller-Integral-response.png)

## Derivative
The derivative control output is proportional to the change of error in respect of time. This ensures a rapid response in case of rapid error variations. The output formula is:

    outD(t)=Kd*(e(t)-e(t-1))/dt

The D control alone cannot be used to control a process, as it cannot correct steady state errors. This is why PD or PID systems must be used.

The 1/dt value has been precomputed in order to speed up the handling... It is accessible from the _idt_ value.

![](https://circuitdigest.com/sites/default/files/inlineimages/u/PID-controller-Derivative-response.png)

## PID Output
The final formula for the PID output is:

    outPID=Kp*e + Sum(Ki*e(i)*dt)[i in 0,t] + Kd*(e(t)-e(t-1))/dt

In order not to create instability, the outPid has been clamped to the integer interval [-255, 255], making encoding to PWM signals easier.

Also the integral component has been clamped to the same interval, in order to limit its divergence

![](https://circuitdigest.com/sites/default/files/inlineimages/u/Disturbance-Rejection-by-PID-controller-tunner.png)