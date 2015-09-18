* [Thermistors](#thermistors)
* [Wiring](#thermistors)
* [Power](#power)
* [Sample code](#sample-code)
* [SWAP packets](#swap-packets)

# Thermistors

[Thermistors]((http://en.wikipedia.org/wiki/Thermistor)) provide a simple and inexpensive way to measure temperatures. They are resistors whose resistance change significantly with temperature. Compared with other solutions like the [TP36](http://www.analog.com/en/mems-sensors/digital-temperature-sensors/tmp36/products/product.html) or [LM35](http://www.ti.com/product/lm35) IC's, thermistors are cheaper and more accurate. They can work at any voltage, they are very robust and can be simply powered from an output pin.

Among thermistors, [NTC](http://en.wikipedia.org/wiki/Thermistor#NTC)'s (Negative Temperature Coeficient) are easier to use for temperature measurements whilst PTC's are mostly used in switching applications. The downside of thermistors is that they are not linear so look-up tables or more complex formulas have to be implemented in order to transform voltage (or resistance) into temperature readings. For this aplication we will apply the [Steinhart–Hart equation](http://en.wikipedia.org/wiki/Thermistor#Steinhart.E2.80.93Hart_equation) wich will release us from having to create our own look-up table.

# Wiring

The simplest thermistors circuit consists of a thermistor and a series resistor. We are using the following parts in our example:

 * 10 Kohm 1% thermistor
 * 10 Kohm 1% series resistor

[Minibat NTC](minibat-board) includes SM0603 footprints for a NTC circuit. panStamp [sell this board](http://panstamp.com/store/index.php?id_product=55&controller=product) with the NTC circuit in place.

![minibat with on-board NTC](http://www.panstamp.org/pictures/minibat_ntc_2.jpg)

# Power

Our NTC circuit can be powered from any voltage so sensor and panStamp can share the same source of power. This lets us power the NTC from an output pin for example and, as result, we can power the whole wireless module from a simple 3V battery. This makes this wireless temperature sensor really simple, cheap and low-power. Current consumption is under 2 uAmps during sleep mode and around 30 mAmps when measuring and transmitting.

![minibat with panStamp NRG powered from a couple of AAA batteries](http://www.panstamp.org/pictures/minibat_01.jpg)

# Sample code

We provide a [SWAP](Simple%20Wireless%20Abstract%20Protocol)-compatible sample application called [ntc](https://github.com/panStamp/swap/tree/master/examples/ntc). This application or sketch works out of the box with minibat-ntc so no other changes have to be made in the code.

Thes code is quite simple. It relies on our [thermistor library](https://github.com/panStamp/thermistor) and [SWAP stack](How-the-SWAP-stack-works). If you don't want to dive into the code, simply grab the application into your panStamp and configure your desired transmission interval from [SWAPdmt](SWAPdmt-(command-line-version)).

# SWAP packets

SWAP status packets transmitted by this application are very simple. Data payload simply consists of two bytes. [temp.xml](https://github.com/panStamp/panstamp/blob/master/devices/panStamp/temp.xml) is the device definition file used for this application. In order to transform this 2-byte number into a readable temperature you have to apply the formulas defined in the units section of this XML file:

* Celsius degrees: _Temperature (ºC) = data x 0.1 - 50_
* Fahrenheit degrees: _Temperature (ºF) = data x 0.18 - 58_
* Kelvin degrees: _Temperature (ºK) = data x 0.1 + 223.15_