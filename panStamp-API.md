This is the API containing all basic core and radio functions. **PANSTAMP** is the main class and an object of this class, called **panstamp**, is automatically instantiated by the IDE. The following list shows the methods provided by this object:

Method:

void init(uint8_t freq)

Description:

Initialize board and peripherals

Parameters:

freq : carrier frequency (CFREQ_868, CFREQ_915, CFREQ_433, CFREQ_918). Default frequency is CFREQ_868 if the value is omitted.
