# Introduction

This is the command-line version of the original [graphical utility](SWAPdmt-(GUI-version)). This command-line application was developed in order to avoid most installation and compatibility problems of wxPython on recent versions of Windows. Due to its simplicity and ease of maintenance, SWAPdmt-cmd includes some features lacking in the GUI version, like control of regular outputs and wireless upload of firmware. SWAPdmt-cmd is in fact called to become the reference configuration tool for SWAP networks to the detriment of the GUI version.

SWAPdmt-cmd (SWAP Device Management Tool) is a command-line application designed to configure, read, control and upgrade SWAP nodes wirelessly. This application is based on [pyswap](https://github.com/panStamp/panstamp/tree/master/python/pyswap) and is entirely written in [Python](https://www.python.org)

# Installation

Before installing _SWAPdmt_, you should check that your computer meets the following requirements:

* [Python](http://www.python.org) 2.6 or 2.7
* [pyserial](http://pyserial.sourceforge.net/) installed

Once the above requirements met, you can start installing SWAPdmt as follows:

1- Download the latest version of our [Python tools](http://www.panstamp.org/downloads/panStamp_apps.zip). You will find there all the necessary to install [pyswap](https://github.com/panStamp/panstamp/tree/master/python/pyswap) and _SWAPdmt_.

2- Enter the pyswap directory and install the package with this command

```
# python setup.py install
```

3- Now enter the swapdmt-cmd folder and run the application as follows:

```
# python swapdmt.py
```
