* [Introduction](#introduction)
* [Details](#details)
* [Data container](#data-container)
* [Updater and setter functions](#updater-and-setter-functions)
* [Updater function](#updater-function)
* [Setter function](#setter-function)

## Introduction

The panStamp stack has been designed to simplify adoption by developers, reducing the need of custom code to the minimum and still occupy very low footprint (less than 6 Kb of Flash and less than 1 Kb of RAM). The stack also intends to isolate user code from SWAP communications so that developers can really focus on their applications without having to worry about incoming commands or queries or about having to send status packets.

## Details

But, what is behind this magic? [SWAP](Simple-Wireless-Abstract-Protocol) is a protocol that allows the creation of a register-centered stack. From a practical point of view, we can say that the core of the stack is a table of register objects. This table consists of a mix of standard registers and custom ones. Moreover, the index of each register within the table matches the register ID. This fact lets the stack link [SWAP](Simple-Wireless-Abstract-Protocol) packets and registers quickly and efficiently without having to use intermediary look-up tables.

![Table of standard SWAP registers](http://www.panstamp.org/pictures/registers.png)

Register objects are simple collections of pointers that help trigger actions and access data upon reception of SWAP packets. Registers consist of a pointer to a data container (an array of bytes) and a couple of optional pointers to an updater and a setter function.

![](http://www.panstamp.org/pictures/regpointers.png)

## Data container

Data containers can take any length so that, despite the limitation to 255 registers, panStamps' data limits actually reside in the amount of available RAM and not in the stack itself. When transmitting SWAP command and status packets, data is copied to/from these arrays, keeping the same format and length.

![Table of standard SWAP registers](http://www.panstamp.org/pictures/datacontainer_packet.png)

## Updater and setter functions

Updater and setter functions are user callback methods made to work with registers and to interface the SWAP network in a simple way.

![Register pointers](http://www.panstamp.org/pictures/regpointers2.png)

## Updater function

Updater functions take care of updating register values after the reception of a SWAP query or simply when calling [REGISTER::getData()](REGISTER-class#getdata) These functions are usually implemented by developers to read sensors, switches or just for updating internal parameters. For example, if we define the following updater function for one of our custom registers:

```C++
const void updtADCinput(byte rId)
{
  // Read ADC input 0 (panStamp pin 4)
  int reading = analogRead(0);
  // Pace reading into the first two bytes of the register. Big endian representation
  getRegister(rId)->value[0] = (reading >> 8) & 0xFF;
  getRegister(rId)->value[1] = reading & 0xFF;
}
```

whenever our application or the stack itself calls getRegister(REGI_OURREG)->getData() the above updater_function is called by the stack. As result, The reading of ADC0 is placed into our register and finally a SWAP status packet is brodcasted.

## Setter function

Setter functions are responsible for modifying registers when calling [REGISTER::setData(byte value)](REGISTER-class#setdata). Although setData may be used from the user sketch, it is mainly called by the panStamp stack whenever a SWAP command packet is received by our device. If a custom register is modifiable from the outside (relay, PWM output, LCD text, configuration parameter, etc.) then this register needs a setter function.

In summary, updater functions, used by [REGISTER::getData](REGISTER-class#getdata), are called by the stack when a SWAP query is received. On the other hand, setter_functions, used by [REGISTER::setData()](REGISTER-class#setdata), are called by the stack after receiving a SWAP command. In both cases, a SWAP status packet is returned to the network.

Example of setter function:

```C++
const void setRGBlevel(byte rId, byte *levels)
{
  // Update register
  memcpy(dtRGBlevel, levels, sizeof(dtRGBlevel));

  // Control RGB LED
  rgbLed.setColor(levels[0], levels[1], levels[2]);
}
```
