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

Size of the data field.

**Example**

```C++
void rfPacketReceived(CCPACKET *packet){
  if (packet->length > 1)
  {   
    Serial.print("Length: ");Serial.println(packet->length);
  }
```
***
## data

```C++
unsigned char data[CCPACKET_DATA_LEN]
```

**Description**

Data buffer. Up to 61 bytes per packet.

**Example**

```C++
void rfPacketReceived(CCPACKET *packet){
  if (packet->length > 1)
  {   
    Serial.print("Data0/destination: ");Serial.println(packet->data[0]);
    Serial.print("Data1: ");Serial.println(packet->data[1]);
  }
```

***
## crc_ok

```C++
bool crc_ok
```

**Description**

Only for CCPACKETs received, crc_ok shows whether the packet passed the CRC filter or not.

**Example**

```C++
void rfPacketReceived(CCPACKET *packet){
  if (packet->length > 1)
  {   
    Serial.print("Is CRC ok?(1/0): ");Serial.println(packet->crc_ok);
  }
```
***
## rssi

```C++
unsigned char rssi
```

**Description**

Received Strength Signal Indication level. Only for packets received.

**Example**

```C++
void rfPacketReceived(CCPACKET *packet){
  if (packet->length > 1)
  {   
    Serial.print("RSSI/Signal Strength: ");Serial.println(packet->rssi);
  }
```
***
## lqi

```C++
unsigned char lqi
```

**Description**

Link Quality Index. Only for packets received.

**Example**

```C++
void rfPacketReceived(CCPACKET *packet){
  if (packet->length > 1)
  {   
    Serial.print("LQI/Link Quality: ");Serial.println(packet->lqi);
  }
```