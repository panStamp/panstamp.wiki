This is the API containing all basic core and radio functions. **PANSTAMP** is the main class and an object of this class, called **panstamp**, is automatically instantiated by the IDE. We need to point out that this API, the PANSTAMP class and the panstamp object do not implement SWAP or any other wireless protocol. The following list shows the methods provided by this object:

* [init](#init)
* [reset](#reset)
* [rxOn](#rxon)
* [rxOff](#rxoff)
* [sleep](#sleep)
* [sleepSec](#sleepsec)
* [wakeUp](#wakeup)
* [attachInterrupt](#attachinterrupt)

[basicradio](https://github.com/panStamp/panstamp/blob/master/arduino-1.5/sketches/basicradio/basicradio.ino) and [basicbeacon](https://github.com/panStamp/panstamp/blob/master/arduino-1.5/sketches/basicbeacon/basicbeacon.ino) are good examples showing the use of the panstamp API.

***
## init

```C++
void init(uint8_t freq)
```

**Description**

Initialize board and peripherals. This method is automatically called by Arduino so you don't have to do it unless you want to set a center frequency different than 868 MHz.

**Parameters**

**freq** : carrier frequency (CFREQ_868, CFREQ_915, CFREQ_433, CFREQ_918). Default frequency is CFREQ_868 if the value is omitted.

**Example**

```C++
panstamp.init(CFREQ_915);  // Init panStamp at 915 MHz as the center frequency
```
***
## reset

```C++
void reset(void)
```

**Description**

Restart panStamp board

**Parameters**

None

**Example**

```C++
panstamp.reset();  // Restart module
```
***
## rxOn

```C++
void rxOn(void)
```

**Description**

Enable RF reception. Reception is enabled by default.

**Parameters**

None

**Example**

```C++
panstamp.rxOn();  // RF reception enabled
```
***
## rxOff

```C++
void rxOff(void)
```

**Description**

Disable RF reception. This will avoid the MCU being interrupted on each wireless packet received.

**Parameters**

None

**Example**

```C++
panstamp.rxOff();  // RF reception disabled
```
***
## sleep

```C++
void sleep(void)
```

**Description**

Enter sleep mode forever. Only a pin interrupt can wake-up the module. This mode is the one with the lowest current consumption (under 1 uA). After waking-up, the program continues with the following instruction after sleep(). This instruction can be typically called from loop().

**Parameters**

None

**Example**

```C++
panstamp.sleep();  // Enter sleep mode
```
***
## sleepSec

```C++
void sleepSec(uint16_t time)
```

**Description**

Enter sleep mode for a given period of time. This mode is the one with the lowest current consumption (under 1 uA). After this period has elapsed, the module will automatically wake-up and continue with the following instruction. This instruction can be typically called from loop().

**Parameters**

**time** : Sleep time in seconds

**Example**

```C++
panstamp.sleepSec(5);  // Sleep 5 seconds
```
***
## wakeUp

```C++
void wakeUp(void)
```

**Description**

Wake-up from the sleep mode. This function needs to be called from the ISR (Interrupt Service Routine) having interrupted the module from its sleeping state.

**Example**

```C++
void myISR()
{
  panstamp.wakeUp();
}
```
***
## attachInterrupt

```C++
inline void attachInterrupt(void (*funct)(CCPACKET*))
```

**Description**

Specifies a named Interrupt Service Routine (ISR) to call when a wireless packet is received. Replaces any previous function that was attached to the interrupt. This instruction allows declaring custom callback functions where to parse incoming packets from.

**Parameters**

**funct** : callback function with the follosing prototype: void myISR(CCPACKET *packet), where _packet_ is the wireless packet received.

**Example**

```C++
void myISR(CCPACKET *packet)
{
  // Do whatever we need with packet->data[], packet->length, packet->crc, packet->rssi and packet->lqi`
}
```
```C++
void setup()
{
  ...
  panstamp.attachInterrupt(myISR);  // Declare custom ISR
  ...
}
```