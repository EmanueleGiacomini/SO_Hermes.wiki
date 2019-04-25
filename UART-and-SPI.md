UART and SPI are the basis of the transmissions in our project. This is a small summary of how we used and implemented them.

***

## UART

![](http://www.circuitbasics.com/wp-content/uploads/2016/01/Introduction-to-UART-Basic-Connection-Diagram.png)

The communication between the Host and the Relay is wired: to do this efficiently we used UART, an individual (or part of an) integrated circuit (IC) used for serial communications over a computer or peripheral device serial port. One or more UART peripherals are commonly integrated in microcontroller chips. Data format and transmission speeds are configurable: in Hermes we will use a speed of 57600 baud rate.

To implement it with the ATMega2560 we will use a struct that contains and rx and tx buffer. There are several functions to make the magic happens; the most important are: init, read and write (which uses buffers in the struct). The init function clears the global interrupt flag, sets the desired baud rate and the registers (such as UCSR0A/B/C) and switches interrupts on. We also provide the interrupt service routines to read and write bytes from/to UDR0. All that the read and write functions do is fill or read the buffers inside the struct. Accurate details can be found [here](https://github.com/EmanueleGiacomini/SO_Hermes/blob/master/src/arch/atmega2560/uart.c). To setup the serial on the Host we will use **termios**, a simple library that permits you to create a termios struct and manage communication from UART. We'll open the ATMega2560 device like a file (/dev/ttyACM0) and then we'll setup termios with the file descriptor and the other required parameters. Look [here](https://github.com/EmanueleGiacomini/SO_Hermes/blob/master/src/hermes_host/serial.c).

## SPI

![](http://www.circuitbasics.com/wp-content/uploads/2016/01/Introduction-to-SPI-Master-and-Slave.png)

The Serial Peripheral Interface (SPI) is a synchronous serial communication interface specification used for short-distance communication. We will use it for the communication between the Relay and the Client. In Hermes the master will obviously be the transmitter and the slave the reader: the roles depends on the situation.

Setting the SPI is really as easy as the ABC. There are only 2 functions: init and writereadbyte. In the first one we need to set input/output bits on the SPI DDR (in our case [DDRB](https://github.com/EmanueleGiacomini/SO_Hermes/wiki/nRF24L01-module#pinout)). After this all we need to do is set a bunch of flags in the SPCR register. The second function permits us to read or write a byte in the SPDR. It's important to wait until the transmission is complete checking SPSR and SPIF. [Here](https://github.com/EmanueleGiacomini/SO_Hermes/blob/master/src/arch/atmega2560/spi.c) is the code.

