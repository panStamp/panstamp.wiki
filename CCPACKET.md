CCPACKET is the basic container structure for panStamp's raw RF packets and the [panStamp API](panStamp-API). CCPACKET consists of the following attributes:

* [length](#length)
* [data](#data)
* [crc_ok](#crc_ok)
* [rssi](#rssi)
* [lqi](#lqi)

## length

```C++
unsigned char length
```

**Description**

Size of the data field

***
## data

```C++
unsigned char data[CCPACKET_DATA_LEN]
```

**Description**

Data buffer. Up to 61 bytes per packet.

***
## crc_ok

```C++
bool crc_ok
```

**Description**

Only for CCPACKETs received, crc_ok shows whether the packet passed the CRC filter or not
***
## rssi

```C++
unsigned char rssi
```

**Description**

Received Strength Signal Indication level. Only for packets received.
***
## lqi

```C++
unsigned char lqi
```

**Description**

Link Quality Index. Only for packets received
