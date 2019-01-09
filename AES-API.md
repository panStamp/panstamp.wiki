The AES (Advanced Encryption Standard) is a symmetric encryption technology that the CC430 chip has embedded in it for accelerating AES related tasks. Symmetric meaning that both the transmitter and the receiver must have a predefined common key stored for encrypting and decrypting the data sent between them. Bellow are the instructions, in order, for encrypting and then decrypting a message:

```C++
#include "HardwareSerial.h"
#include "cc430aes.h"

void setup()
{ 
  Serial.begin(38400);
  
  // Predefined 128-bit key
  byte key[] = {0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09, 0x0A, 0x0B, 0x0C, 0x0D, 0x0E, 0x0F};
  
  //Place data here. Data does not need to be aligned to 16 bytes.
  byte data[] = "Some message";
  long nonce = 1654; //Difficulty of decrypting in case of an attack
  Serial.println("Setting AES-128 key");
  // Set key
  CC430AES::setKey(key);
    
  Serial.print("Input string: ");Serial.println((char*) data);
  Serial.println("Encripting...");
  // Encrypt
  CC430AES::ctrCrypto(data, sizeof(data)-1, nonce);
  Serial.print("Data encrypted: ");Serial.println((char*) data);
  Serial.println("");
  
  Serial.println("Now decripting...");
  // Decrypt
  CC430AES::ctrCrypto(data, sizeof(data)-1, nonce);
  Serial.print("Data decrypted: ");Serial.println((char*) data);
}

void loop()
{
}

```