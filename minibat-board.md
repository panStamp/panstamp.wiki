* [Introduction](#introduction)
* [Pinout and ports](#pinout-and-ports)
* [Hardware specifications](#hardware-specifications)
* [Available sketches](#available-sketches)
* [Links](#links)

# Introduction

Minibat is a simple battery-powered carrier board designed to host a panStamp and one or multiple sensors. Minibat can also be used as a DIP adapter for panStamp and is pin-compatible with other mini-carrier boards made by the company. This means that minibat can be stacked on top of a panStick or plugged onto a bread board during the prototyping process.

![minibat carrier board](http://panstamp.org/pictures/minibat_2.0_08.jpg)

# Pinout and ports

Minibat has the same pinout as the rest of mini-carrier boards. This means that minibat can be stacked under (or onto) other carrier boards, as far as only one of the carrier boards has a panStamp module assembled.

## Minibat 2.0

![minibat pinout and options](http://panstamp.org/pictures/minibat_2.0_pinout.jpg)

## Minibat 1.0 (deprecated)

![minibat pinout and options](http://panstamp.org/pictures/minibat_pinout.jpg)

# PCB antenna

Starting from minibat 2.0 the board comes with a printed PCB meander antenna. This antenna is designed for 863-873 MHz and 902-928 MHz and can be enabled on bare minibat boards by bridging L1 between the panStamp module and the antenna:

<p align="center">
<img src="http://panstamp.org/pictures/minibat_2.0_bridge.jpg" alt="minibat pinout and options">
</p>

This is only necessary for bare boards. Minibat boards preassembled with any sensor option already includes a 0 Ohm resistor providing this bridge.

# Hardware specifications

* Size: 1.0 x 2.2 in (25.4 x 55.8 mm)
* Pin spacing: 0.1 in (2.54 mm)
* Optional on-board sensors:
  * 10KOhm NTC temperature sensor
  * SI7021 I2C humidity/temperature sensor
  * BMP180 I2C pressure/temperature sensor
  * MMA8652FC I2C 3-axis accelerometer (minibat 2.0 only)
* Voltage supply: 2.0 to 3.6 VDC
* PCB meander antenna for 863-873 MHz and 902-928 MHz (minibat 2.0 only)
* Footprint for optional U.FL antenna connector and wire antenna (minibat 2.0 only)
 
# Available sketches

Minibat works with different sample sketches, depending on the sensor mounted on the board.

* With on-board 10KOhm NTC -> [ntc sample sketch](https://github.com/panStamp/swap/tree/master/examples/ntc)
* With on-board SI7021 humidity/temperature sensor -> [htusensor sample sketch](https://github.com/panStamp/swap/tree/master/examples/htusensor)
* With on-board BMP180 pressure/temperature sensor -> [bmpsensor sample sketch](https://github.com/panStamp/swap/tree/master/examples/bmpsensor)
* With on-board MMA8652FC 3-axis accelerometer and 10KOhm NTC thermistor -> [vibrodetector sample sketch](https://github.com/panStamp/swap/tree/master/examples/mmamotion)

# Links

* [Schematics in PDF format](https://github.com/panStamp/kicad/blob/master/cb-minibat/cb-minibat.pdf)
* [Link to the web store](http://panstamp.com/store/index.php?id_product=77&controller=product#/sensor-bare_board)
