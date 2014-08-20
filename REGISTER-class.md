Registers are the basis of the SWAP protocol. Every endpoint or set of endpoints is represented by its own register so writing or reading each register is the way to control and read each value.

The REGISTER class is then the way to control things but it is also used to transmit statuses about the register. The following is a list of methods provided by the class:

## Class constructor

```C++
REGISTER(uint8_t *value, const uint8_t length, const void (*updater)(uint8_t rId), const void (*setter)(uint8_t rId, uint8_t *v), const SWDTYPE typ=SWDTYPE_OTHER, const int eepromAddr=-1, const uint16_t bank=DEFAULT_NVOLAT_SECTION)
```
**Description**

Class constructor.

**Parameters**
**value** : pointer to the variable containing the endpoint value.

**length** : size (bytes) of the variable containing the endpoint value

**updater** : pointer to a custom value called whenever [getData](#getdata) is called from user application or whenever a SWAP query is addressed to the register from another node. Set to NULL if the register is not an input (binary input, sensor data, ADC, etc).

**setter** : pointer to a custom value called whenever [setData](#setdata) is called from user application or whenever a SWAP command is addressed to the register from another node. Set to NULL if the register does not contain output information (binary outputs, PWM's, DAC, etc.).

**type** : type of register. Options: SWDTYPE_INTEGER or SWDTYPE_OTHER, which is the default type if no type is specified.

**eepromAddr** : address in EEPROM or in non-volatile memory where the register value needs to be stored. Don't specify or set to -1 if the register does not need to be saved in non-volatile memory.

**bank** : Non-volatile bank, in case that the register needs to be saved.

** Example**

```C++
unsigned int sensorData;
REGISTER regSensor(&sensorData, sizeof(sensorData), &updtSensorData, NULL);
byte dtPwmOutput[4]; // 4 x 8-bit PWM outputs
REGISTER regPwmOutput(dtPwmOutput, sizeof(dtPwmOutput), NULL, &setPwmOutput);
```
