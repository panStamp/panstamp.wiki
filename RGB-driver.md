* [Introduction](#introduction)
* [Pinout and ports](#pinout-and-ports)
* [Hardware specifications](#hardware-specifications)
* [Available sketches](#available-sketches)
* [Links](#links)

# Introduction

This carrier board can drive a common anode RGB LED strip, up to 2 Amps per channel. Each channel can be individually controlled or all three channels can be driven as a single 3-byte RGB channel.

![RGB driver carrier board](http://panstamp.org/pictures/cb-rgb_01.jpg)

# Pinout and ports

RGB driver has the same pinout as the rest of mini-carrier boards. This means that RGB driver can be stacked under (or onto) other carrier boards, as far as only one of the carrier boards has a panStamp module assembled.

<p align="center">
<img src="http://panstamp.org/pictures/rgb_pinout.jpg" width="450">
</p>

# Hardware specifications

* Size: 1.0 x 2.2 in (25.4 x 55.8 mm)
* Pin spacing: 0.1 in (2.54 mm)
* On-board N-channel mosfets: FDN339AN
* Input voltage (Vcc): 12 VDC
 
# Available sketches

RGB driver works with [rgbdriver sample sketch](https://github.com/panStamp/swap/tree/master/examples/rgbdriver), our most popular swap-enabled application for the RGB driver. This sketch makes the board controllable via SWAP through register number 11 (0x0B).

# Links

* [Schematics in PDF format](https://github.com/panStamp/kicad/blob/master/cb-rgb/cb-rgb.pdf)
* [Link to the web store](http://panstamp.com/store/index.php?id_product=18&controller=product)
