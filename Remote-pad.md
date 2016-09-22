* [Introduction](#introduction)
* [Pinout and ports](#pinout-and-ports)
* [Hardware specifications](#hardware-specifications)
* [Available sketches](#available-sketches)
* [Links](#links)

# Introduction

Remote pad is a poly-functional device made by panStamp to integrate with other systems through ISM radio. This device is powered from a single CR2032 coin battery and features four push buttons that can be programmed to transmit custom packets to any remote device. Remote pad also includes an on-board accelerometer and a temperature sensor, making this little piece of hardware much more than a simple remote commander.

![Remote pad](http://panstamp.org/pictures/remotepad_03.jpg)

Remote pad can be used to open doors, control lights or connect to the cloud through [lagarto-swap](lagarto-swap) or [liberiot](http://www.liberiot.org). Once in the cloud, remote pad can be used to send pre-programmed messages via Telegram, Twitter or e-mail and also to trigger events on [Node-RED](http://nodered.org/) or [IFTTT](https://ifttt.com/). Remote pad can also be integrated into any professional software by means of MQTT or HTTP.

# Pinout and ports

Remote pad comes fully assembled with an on-board panStamp NRG module and the enclosure. This device can be ordered for the 863-873 MHz or the 902-928 MHz bands. The board can be programmed through the bottom pin row available on one of the board edges:

![Remote pad pinout](http://panstamp.org/pictures/remotepad_pinout.jpg)

A panStick or any other USB-UART(3.3V) converter with DTR and RTS can be used to program the board. Otherwise, users can ask panStamp to program remote pad with the _remote4_ application for wither SWAP (lagart-swap) or GWAP (liberiot).

# Hardware specifications

* PCB Size: 1.01 x 2.26 in (26 x 58 mm)
* 4 push buttons with plastic enclosure
* MMA8652FC 3-axis accelerometer
* 10KOhm NTC temperature sensor
* CR2032 battery holder
* PCB antenna for 863-873 MHz or 902-928 MHz

# Available sketches

Battery works with different sample sketches, depending on the sensor mounted on the board.

* With on-board 10KOhm NTC -> [ntc sample sketch](https://github.com/panStamp/swap/tree/master/examples/ntc)
* With on-board SI7021 humidity/temperature sensor -> [htusensor sample sketch](https://github.com/panStamp/swap/tree/master/examples/htusensor)
* With on-board BMP180 pressure/temperature sensor -> [bmpsensor sample sketch](https://github.com/panStamp/swap/tree/master/examples/bmpsensor)
