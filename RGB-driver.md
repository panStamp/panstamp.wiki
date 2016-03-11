* [Introduction](#introduction)
* [Pinout and ports](#pinout-and-ports)
* [Hardware specifications](#hardware-specifications)
* [Available sketches](#available-sketches)
* [Links](#links)

# Introduction

This carrier board can drive a common anode RGB LED strip, up to 2 Amps per channel. The board shares the same "minibat" form factor as other carrier boards made by panStamp. This means that RGB driver can be stacked onto a panStick or a long-distance carrier board for example.

![RGB driver carrier board](http://panstamp.org/pictures/cb-rgb_01.jpg)

# Pinout and ports

RGB driver has the same pinout as the rest of mini-carrier boards. This means that RGB driver can be stacked under (or onto) other carrier boards, as far as only one of the carrier boards has a panStamp module assembled.

<div style="text-align:center">
<img src="http://panstamp.org/pictures/rgb_pinout.jpg" width="450">
</div>

# Hardware specifications

* Size: 1.0 x 2.2 in (25.4 x 55.8 mm)
* Pin spacing: 0.1 in (2.54 mm)
* On-board N-channel mosfets: FDN339AN
* Input voltage (Vcc): 12 VDC
 
# Available sketches

RGB driver works with [rgbdriver sample sketch](https://github.com/panStamp/swap/tree/master/examples/rgbdriver).

# Links

* [Schematics in PDF format](https://github.com/panStamp/kicad/blob/master/cb-rgb/cb-rgb.pdf)
* [Link to the web store](http://panstamp.com/store/index.php?id_product=55&controller=product)
