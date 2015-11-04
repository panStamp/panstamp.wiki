* [Introduction](#introduction)
* [Pinout and ports](#pinout-and-ports)
* [Hardware specifications](#hardware-specifications)
* [Available sketches](#available-sketches)
* [Links](#links)

# Introduction

CO2-meter is a battery-powered carrier board designed to host a panStamp, a [CoZIR CO2 sensor](http://www.co2meter.com/collections/co2-sensors/products/cozir-0-2-co2-sensor) and a [SI7021 Temperature+Humidity sensor](http://www.silabs.com/products/sensors/humidity-sensors/Pages/si7013-20-21.aspx). The whole can be used as a wireless air quality sensor for indoor spaces, where monitoring the CO2 level is necessary.

<p align="center">
<img src="http://panstamp.org/pictures/co2meter_01.JPG" alt="CO2 meter carrier board" width="300px"/>
</p>

# Pinout and ports

CO2-meter has two pin rows: one (P1) is used to program the on-board panStamp and the other (P2) provides some input-output pins to expand the board with more functionality.

![Co2-meter pinout and ports](http://panstamp.org/pictures/co2meter_pinout.jpg)

The current version of the board provides no way to disconnect Rx (UART) from the CO2 sensor. This means that the CO2 sensor can not be attached to the board at the moment of programming a new firmware into the panStamp module. This is solved however by attaching the sensor to the board with a female connector and unplugging the sensor before flashing a new program.

# Hardware specifications

* Size: 2.9 x 3.7 in (75 x 95 mm)
* Pin spacing: 0.1 in (2.54 mm)
* Current consumption: Less than 5 uA in sleep mode. 40 mA in active mode.
* On-board sensors:
  * [SI7021 I2C humidity/temperature sensor](http://www.silabs.com/products/sensors/humidity-sensors/Pages/si7013-20-21.aspx)
    *  ± 3% RH (max), 0–80% RH
    * ±0.4 °C (max), –10 to 85 °C
    * 150 μA active current
  * [CoZIR CO2 sensor](http://www.co2meter.com/collections/co2-sensors/products/cozir-0-2-co2-sensor)
    * 0-2000 ppm detection range
    * ±50 ppm accuracy
    * 33 mA peak current
* Input voltage (Vcc): 2.0 to 3.6 VDC

# Available sketches

CO2-meter works out-of-the-box with the [co2meter sketch](https://github.com/panStamp/swap/tree/master/examples/co2meter)

This application sends CO2 level, temperature and humidity values periodically, based on the value of [Tx Interval](https://github.com/panStamp/panstamp/wiki/Standard-SWAP-registers#periodic-tx-interval).

# Links

* [Schematics in PDF format](https://github.com/panStamp/kicad/blob/master/cb-co2/cb_co2.pdf)