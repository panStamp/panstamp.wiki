* [SI7021 sensor](#si7021-sensor)
* [Wiring](#thermistors)
* [Power](#power)
* [Sample code](#sample-code)
* [SWAP packets](#swap-packets)

# SI7021 sensor

[SI7021](http://www.silabs.com/Support%20Documents/TechnicalDocs/Si7021.pdf) is an I2C temperature and (relative) humidity sensor made by Silicon Labs. This sensor has a wide operating voltage (1.9 to 3.6 V), is very low power (60 nA standby current) and provides a good precision and accuracy (±3 % RH and ±0.4 °C).

This sensor is pin and software compatible with [HTU21D](http://www.meas-spec.com/downloads/HTU21D.pdf) and works with [Sparkfun's Arduino library](https://github.com/sparkfun/HTU21D_Breakout) for this sensor.

# Wiring

[Minibat SI7021](minibat-board) provides a footprint for the SI7021 sensor and a decoupling capacitor. panStamp [sells this board](http://panstamp.com/store/index.php?id_product=56&controller=product) with the sensor assembled so that you only have to assemble the panStamp module onto the carrier board and then program the module as explained later.

![minibat with on-board Si7021 humidity+temperature sensor](http://www.panstamp.org/pictures/minibat_si7021_2.jpg)

# Power

SI7021 and HTU21D can be powered from a wide voltage range so sensor and panStamp can share the same source of power. Standby current is very low so we don't need to unpower the sensor during the sleeping periods.

![minibat with panStamp NRG powered from a couple of AAA batteries](http://www.panstamp.org/pictures/minibat_01.jpg)

A panStamp + SI7021 circuit can be typically powered from a 3V battery. Current consumption is under 2 uAmps during sleep mode and around 30 mAmps when measuring and transmitting.

# Sample code

We provide a [SWAP](Simple%20Wireless%20Abstract%20Protocol)-compatible sample application called [htusensor](https://github.com/panStamp/swap/tree/master/examples/htusensor). This sketch is quite simple. It relies on [Sparkfun's Arduino library](https://github.com/sparkfun/HTU21D_Breakout) and our [SWAP stack](How-the-SWAP-stack-works). If you don't want to dive into the code, simply grab the application into your panStamp and configure your desired transmission interval from [SWAPdmt](SWAPdmt-(command-line-version)).

# SWAP packets

SWAP status packets transmitted by this application are very simple. Data payload simply consists of four bytes. [temphum.xml](https://github.com/panStamp/panstamp/blob/master/devices/panStamp/temphum.xml) is the device definition file used for this application. In order to transform this 4-byte number into readable temperatures and humidities you need to apply the formulas defined in the units section of this XML file:

First two bytes are related to the temperature:

* Celsius degrees: _Temperature (ºC) = data x 0.1 - 50_
* Fahrenheit degrees: _Temperature (ºF) = data x 0.18 - 58_
* Kelvin degrees: _Temperature (ºK) = data x 0.1 + 223.15_

Last two bytes show the humidity information:

* _Relative humidity (%) = data x 0.1_