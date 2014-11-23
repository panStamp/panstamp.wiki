* [SI7021 sensor](#si7021-sensor)
* [Wiring](#thermistors)
* [Power](#power)
* [Sample code](#sample-code)
* [SWAP packets](#swap-packets)

# SI7021 sensor

[SI7021](http://www.silabs.com/Support%20Documents/TechnicalDocs/Si7021.pdf) is an I2C temperature and (relative) humidity sensor made by Silicon Labs. This sensor has a wide operating voltage (1.9 to 3.6 V), is very low power (60 nA standby current) and provides a good precision and accuracy (±3 % RH and ±0.4 °C).

This sensor is pin and software compatible with [HTU21D](http://www.meas-spec.com/downloads/HTU21D.pdf) and works with [Sparkfun's Arduino library](https://github.com/sparkfun/HTU21D_Breakout) for this sensor.

# Wiring

[panStamp NRG](panStamp%20NRG.-Technical%20details) provides a footprint for the SI7021 sensor and a decoupling capacitor.

![panStamp NRG with on-board SI7021](http://www.panstamp.org/pictures/panStamp_NRG_nsi7021_00.jpg)

In case you want to integrate the sensor with a [panStamp AVR](panStamp%20AVR.-Technical%20details) or you don't feel comfortable with SMD soldering, [Sparkfun's HTU21D](https://www.sparkfun.com/products/12064) breakout board can be used instead.

![panStamp NRG with on-board NTC](http://www.panstamp.org/pictures/panStamp_NRG_ntc_00.jpg)

# Power

SI7021 and HTU21D can be powered from a wide voltage range so sensor and panStamp can share the same source of power. Standby current is very low so we don't need to unpower the sensor during the sleeping periods.

![panStamp NRG powered from CR2032 battery](http://www.panstamp.org/pictures/panstamp_nrg_03_s.jpg)

A panStamp + SI7021 circuit can be typically powered from a 3V battery. Current consumption is under 2 uAmps during sleep mode and around 30 mAmps when measuring and transmitting.

# Sample code

We provide a [SWAP](Simple%20Wireless%20Abstract%20Protocol)-compatible sample application called [htusensor](https://github.com/panStamp/panstamp/tree/master/arduino-1.5/sketches/htusensor). This sketch is quite simple. It relies on [Sparkfun's Arduino library](https://github.com/sparkfun/HTU21D_Breakout) and our [SWAP stack](How-the-SWAP-stack-works). If you don't want to dive into the code, simply grab the application into your panStamp and configure your desired transmission interval from [SWAPdmt](SWAPdmt-(command-line-version)).

# SWAP packets

SWAP status packets transmitted by this application are very simple. Data payload simply consists of four bytes. [temphum.xml](https://github.com/panStamp/panstamp/blob/master/devices/panStamp/temphum.xml) is the device definition file used for this application. In order to transform this 4-byte number into readable temperatures and humidities you need to apply the formulas defined in the units section of this XML file:

First two bytes are related to the temperature:

* Celsius degrees: _Temperature (ºC) = data x 0.1 - 50_
* Fahrenheit degrees: _Temperature (ºF) = data x 0.18 - 58_
* Kelvin degrees: _Temperature (ºK) = data x 0.1 + 223.15_

Last two bytes show the humidity information:

* _Relative humidity (%) = data x 0.1_
