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

## User Command Structure

A user command is composed by two bytes whose most significant bit is always set, thus they allow to carry up to 14 bits of information. The first byte is the command identifier, the second is the command's parameter.<br/>
The code to execute a single user command is the following:
```c
void Z80_send_user_command(u8 command, u8 parameter)
{
    const u8 user_com_mask = 0x80;
    command |= user_com_mask;
    parameter |= user_com_mask;

    *REG_SOUND = command;
    u8 neg_command = command ^ 0xFF;
    while (*REG_SOUND != neg_command);
    wait_loop(64); // TODO: Write how many exacts cycles is this.

    *REG_SOUND = parameter;
    u8 neg_parameter = parameter ^ 0xFF;
    while (*REG_SOUND != neg_parameter);
    wait_loop(64);
}
```

## User Command List

### Command 0: NOP
**format: %10000000'10000000**

### Command 1: Play song
**format: %10000001'1SSSSSSS (Song index)**

### Command 2: Stop song
**format: %10000010'10000000**

### Command 3: Buffer SFXPS CVOL
**format: %10000011'1LRVVVVV (Left enable, Right enable, Volume)**

### Command 4: Buffer SFXPS Priority
**format: %10000100'1PPPPPPP (Priority)**

### Command 5: Play SFXPS sample
**format: %10000101'1SSSSSSS (Sample)**
By default, the priority is $00, the panning is set to center and the volume is $1F

### Command 6~7: Set MLM master volume
**format: %1000011L'1MMMMMMM (volume LSB, volume MSB)** 

### Command 11: Retrigger SFXPS sample
**format: %10001011'1SSSSSSS (Sample)**
Similar to the Play SFXPS sample command, except this prioritizes using channels
that are already playing or have just played the specified sample
