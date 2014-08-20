The SWAP (Simple Abstract Wireless Protocol) API is implemented in a separate library located in _libraries/swap/_. This API provides a set of classes and methods to interface with the SWAP communication stack without having to deal with low-level communication tasks and protocol details.

Using SWAP in your application leads you to understanding what SWAP registers are and how to declare them. Registers are the core of the SWAP protocol. Every wireless packet makes reference to a specific register in the node so this API makes extensive use of registers.

This API relies on the **swap** object, automatically instantiated from the SWAP class. The following is a list of methods provided by this class:

***
## init

```C++
void init(void)
```

**Description**

Initialize SWAP registers and communication settings

**Example**

```C++
#include "swap.h"

void setup()
{
  swap.init()
  ...
}
```
***
## enterSystemState
