* [Introduction](#introduction)
* [Installing the board cores](#installing-the-board-cores)
* [Installing the libraries](#installing-the-libraries)
* [Installing the basic sample sketches](#installing-the-basic-sample-sketches)

# Introduction

Starting from version 1.6.4 of Arduino, third-party boards can be installed from the Boards Manager. This is a fantastic features since panStamp and other vendors can maintain their own servers and ask the Arduino IDE to download the board cores from there.

# Installing the board cores

Firstly, we have to tell the IDE where the panStamp installable files are located. Open the _Files->Preferences_ menu and enter the following URL into _"Additional Boards Manager URL's"_:

```
http://panstamp.org/arduino/package_panstamp_index.json
```

![Arduino File->Preferences](http://panstamp.org/pictures/arduino_file_preferences.jpg)

In case you want to enter multiple URL's you can separate them by commas. Close the menu by pressing _"OK"_ and then open the _Tools->Board_ menu.

![Arduino board menu](http://panstamp.org/pictures/arduino_tools_board.jpg)

Click on _"Boards Manager"_ and scroll down the window until you find the board that you want to install. Depending on the model of your target boards you will want to install _"panStamp NRG"_ or _"panStamp AVR"_.

![Arduino Boards Manager](http://panstamp.org/pictures/arduino_board_manager.jpg)

Once installed you will see the boards listed in _Tools->Board_.

![Arduino Boards Manager](http://panstamp.org/pictures/arduino_board_panstamp.jpg)

You need to know that this procedure no longer installs the core files in the Arduino application folder. Instead, core files are saved into the _Arduino15_ folder. According to [Arduino's Boards Manager FAQ](https://github.com/arduino/Arduino/wiki/Boards-Manager-FAQ#where-are-installed-cores-located):

* On GNU/Linuxes: ~/.arduino15/packages/
* On Windows: %APPDATA%\Arduino15\packages\
* On MacOSXes: ~/Library/Arduino15/packages/

# Installing the libraries

Arduino libraries are installed differently. We provide a list of libraries, necessary to build some of our sample applications:

* [SWAP (Simple Wireless Abstract Protocol)](https://github.com/panStamp/swap)
* [NTC thermistor](https://github.com/panStamp/thermistor)
* [SPI SRAM](https://github.com/panStamp/sram)
* [MMA8652 3-axis accelerometer](https://github.com/panStamp/mma8652)

But libraries from other vendors are installed in the same way. Simply click on _"releases"_ and download the latest release.

If you want to use SWAP with your panStamps (most probably) you will need to install this library at least.

![Arduino Include Library](http://panstamp.org/pictures/arduino_include_library.jpg)

Open _Sketch->Include Library_ and select _"Add .ZIP library"_. Then enter the zip folder downloaded. This process will automatically install the library into the user Arduino folder.

At the moment of writing this tutorial all our libraries are being included in the Arduino Library Manager so we will be able to install the libraries from there soon.

# Installing the basic sample sketches

Sample sketches for panStamp need to be downloaded apart. Visit our [Download section](Downloads#sample-sketches-for-arduino-ide) or click on "releases" from [our repository in Github](https://github.com/panStamp/panstamp_sketches)

Note than SWAP applications are not contained in this package. Instead, the SWAP reference sketches are located in the _"examples"_ folder of the [SWAP library](https://github.com/panStamp/swap).