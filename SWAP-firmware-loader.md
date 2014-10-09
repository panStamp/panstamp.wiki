# Introduction

SWAP firmware loader (or RF loader as named in the source files) is a wireless bootloader developed to download code from a central server in the SWAP network. This wireless bootloader is only compatible with panStamp NRG. Adding support on the AVR modules for this bootloader is still pending.

# Flash architecture

This bootloader sits on top of user flash and takes only 3.2 KB. I can co-exist with other serial bootloaders as [GDB](GDB-bootloader) or Texas Instrument's BSL.

![Bootloader - Flash architecture](http://www.panstamp.org/pictures/boot_flash_arch.png)
