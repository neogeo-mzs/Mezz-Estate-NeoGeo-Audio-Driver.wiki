# MZS NeoGeo Audio Driver Usage Guide

The driver's code and score data is stored into the M1ROM, which is the memory accessible by the NeoGeo's sound coprocessor.
The release only contains the code section, an MLM data section needs to be appended to obtain a correctly working M1ROM.<br/>
The driver's 68k to z80 communication protocol expects most commands to be composed of two bytes (User Commands), the only exceptions are commands used by the NeoGeo's BIOS (BIOS Commands).<br/>

## Using the MZS driver library (mzs.h)

mzs.h is a header-only library to allow the main cpu to issue commands to the driver, it is written in C.<br/>
To use it, the mzs.h header needs to be included in **one** file after a macro definition of "MZS_IMPLEMENTATION"

```c
#define MZS_IMPLEMENTATION
#include "mzs.h"

// ...
```

Check the user command section for more information on how to communicate with the driver.