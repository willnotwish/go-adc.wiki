## Background
I purchased an ELM327L directly from the manufacturer in Canada. I avoided the temptation to buy a much cheaper Chinese clone. It runs directly from a 3.3V supply, so it should connect directly to the pi.

**UPDATE** I since found out that's not true, and some interface circuitry is necessary. The [ELM327 data sheet](https://www.elmelectronics.com/wp-content/uploads/2017/04/ELM327L_DSB.pdf) has full details. To make the system more flexible, easier to test, and to find out more about serial comms, I decided to use a full blown RS232 link to talk to the device. Later, I may investigate how to interface directly to the pi.

I rigged up an RS232 interface made from discrete components as suggested in the ELM data sheet and tested it using my FTDI USB-to-serial cable. It worked OK.

## Serial communication using the Raspberry pi

When I started to look at the pi's serial port offerings, I got confused. Here's my take on it, from https://www.raspberrypi.org/documentation/configuration/uart.md

There are two UARTs: a PL011 (aka "full") and a cut down "mini". The full is (by default) used for Bluetooth on the zero W. I want to investigate Bluetooth eventually, so I decided to leave the full UART alone.

To use the mini, I had to do two things:

* reduce the pi's core_freq on of the GPU to 250MHz from its default of 400MHz. Do this by adding enable_uart=1 to config.txt. I'm not sure of the side effects, if any. Something will be slower, I presume. We'll have to wait and see.

* tell Raspbian not to use the mini for Linux console access. You can do this by editing /boot/cmdline.txt directly, removing the text console=serial0,115200 (but leaving the rest of the line intact).

I was able to do both these things with raspi-config, using options 5 & 6.

After a reboot, I could see /dev/ttyS0 and its symlink /dev/serial0.

The mini's transmit and receive pins are GPIO pins 14 & 15, which translate to pins 8 & 10 on the GPIO header.

**Note.** When I accessed the pi via a Docker container, I was unable to see the /dev/serial0 symlink, but I could access /dev/ttyS0 OK using minicom. I shorted pins 14 & 15 together, and I could see the output transmitted back to the input.

## RS232 hardware interface
In order to generate the RS232 signals at suitable voltage levels, I decided to use an [ADM3202 line driver/receiver](https://www.analog.com/media/en/technical-documentation/data-sheets/ADM3202_3222_1385.pdf). It's pretty simple, requiring four 100nF capacitors for a charge pump and another as a supply bypass.

To check it was working, I repeated the loopback test, but this time at the RS232 level. Then I tried two minicom sessions: one using /dev/ttyS0 (the mini uart), and the other using my FTDI serial port /dev/ttyUSB0. I checked that the two could communicate OK, using a null modem (crossover) cable.

First, I used a breadboard to get something going quickly. Later I made a more permanent version using a small prototype board needing soldering, some thin wire and a lot of patience. Here you can see it hooked up to the pi zero w.

![ADM3202 serial port driver](https://github.com/willnotwish/go-adc/blob/master/docs/images/serial-port-hardware.jpg)

![ADM3202 hooked up to pi 0w](https://github.com/willnotwish/go-adc/blob/master/docs/images/adm3202-connected-to-pi-0w.jpg)

## Initial software development

I decided not to use Go, but to try some serial port programming using node.js. Let's see how it goes. I found a couple of useful libraries to get me started:

- https://serialport.io/en/
- https://github.com/EricSmekens/node-serial-obd

First up, get talking to the serial port in loopback using js. Kind of a hello world...
