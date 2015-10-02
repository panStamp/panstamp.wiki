* [Introduction](#introduction)
* [Hardware specifications](#hardware-specifications)
* [Available sketches](#available-sketches)
* [Configuration](#configuration)
* [Links](#links)

# Introduction

output-board features eight 10A relays and four 0-10V proportional outputs, making this board really suitable to control loads wirelessly. 
 
**Relays are rated for AC mains use but you should only consider connecting relay outputs to mains if you really have the necessary skills and experience. Mains voltage can kill so proceed at your own risk.**

![output-board](http://panstamp.org/pictures/output-board_2_04.jpg)

This version of output-board works better with panStamp NRG since the AVR module can not drive relays 5 and 6 from A6 and A7.

# Hardware specifications

* Power supply: 12VDC.
* 8 x Relays: 10A @ 230VAC, 7 with NO and NC contacts and 1 with NC contact
* 4 x 0-10V outputs: low-current control signals.
* Status LED for each relay.
* Optional footprint for through-hole SMA connector
* Optional enclosure
 
The shield includes a real time IC (Maxim DS1338) with battery backup so that we don't depend on remote NTP servers and Internet connections to get the current time, even after a power outage.

# Available sketches

The shield needs a panStamp programmed with either [binouts](https://github.com/panStamp/swap/tree/master/examples/binouts) or [binouts2](https://github.com/panStamp/swap/tree/master/examples/binouts2).

# Links

* [Schematics in PDF format](https://github.com/panStamp/kicad/tree/master/output-board)
* [Web store](http://panstamp.com/store/index.php?id_product=17&controller=product)
