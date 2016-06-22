* [Introduction](#introduction)
* [Pinout and ports](#pinout-and-ports)
* [Hardware specifications](#hardware-specifications)
* [Supported current transformers](#supported-current-transformers)
* [Known problems](#known-problems)
* [Available sketches](#available-sketches)
* [Links](#links)

# Introduction

Current meter is a simple carrier board for panStamp capable to read from up to three current transformers. Current readings can be taken at the desired interval and then transmitted with panStamp's low power radio. This board also contains a NTC thermistor. This board was originally designed to be powered from batteries (3.6 to 6.0 VDC) but can also be powered from an external power supply.

![panStamp current-meter](http://panstamp.org/pictures/current-meter_01.jpg)

# Pinout and ports

This picture shows the main parts forming the current meter board:

![Main parts](http://panstamp.org/pictures/current-meter_pinout_00.jpg)

Once the panStamp module assembled, port P4 can be used to program the module from a panStick, according to this picture:

![Programming port](http://panstamp.org/pictures/current-meter_pinout.jpg)

# Hardware specifications

* Size: 2.16 x 1.58 in (55 x 40 mm)
* Supported current transformers : 1 VAC ([SCT-013-0NN](http://panstamp.com/store/index.php?id_product=79&controller=product) type)
* Current consumption: Around 6 uA in sleep mode. 20 mA in active mode.
* Input voltage (Vcc): 3.6 to 6.0 VDC

# Supported current transformers

Only [SCT-013-30](http://panstamp.com/store/index.php?id_product=79&controller=product) and SCT-013-005 have been tested with this board but any other split-core current transformer providing 1 VAC should work as well.

![Split-core current transformer](http://panstamp.org/pictures/current_transformer_01.jpg)

# Known problems

The battery voltage divider (R11 = R12 = 1MOhm) was designed to provide half the voltage level of the battery (or PSU voltage) whilst sinking very low current (around 1.5 uA). However, 1MOhm x 2 has resulted to be a too high resistance for panStamp ADC's input impedance. This makes the voltage level read by the panSTamp module go 200-400 mV under the real voltage powering the board. Of course lowering the value of R11 and R12 to something around 100 KOhm fixes the problem but then this circuit's consumption raises to 15 uA.

Assembly of jack females are resulting to be too weak for continuous jack operation. Sometimes they may pop off from the PCB when inserting sensor connectors. We recommend then to hold the female against the PCB with your hand whilst plugging the male jack. This will avoid for sure this problem.

# Available sketches

Current-meter works out-of-the-box with the [current-meter sketch](https://github.com/panStamp/swap/tree/master/examples/current-meter)

This application sends RMS current values, temperature and and battery voltage periodically, based on the value of [Tx Interval](https://github.com/panStamp/panstamp/wiki/Standard-SWAP-registers#periodic-tx-interval). If you are powering the board from a battery pack, we recommend setting Tx Interval to something between 30 and 255 seconds. Configuring values for Tx Interval below that will probably drain the battery too quickly. In any case, if you are powering the board from an external power supply then you can set Tx Interval even below 5 seconds or replace swap.goToSleep() by a simple delay().

This application only provides RMS current in mA. If you want to get active power or power consumption then you will need to do some calculations on the receiver. For active power, simply assume an AC voltage level and a power factor. Power factor is typically assumed to be 0.8 in most domestic cases so for a 240VAC system we would apply this formula:

_Active_Power (W) = RMS_Current/1000 x 240 x 0.8_

Power consumption (in Wh) requires the receiver or main controller to run some accumulative work. Here the controller needs to know the time (in seconds) elapsed between transmissions and use this value in the following formula:

_Power_Consumption (Wh) = Power_Consumption + Active_Power x time_elapsed/3600_

# Links

* [Schematics in PDF format](https://github.com/panStamp/kicad/blob/master/cb-current/cb-current.pdf)
* [Webstore](http://panstamp.com/store/index.php?id_product=78&controller=product)

