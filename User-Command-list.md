Commands used by the 68k to communicate with the Z80 audio driver. 

## Command 0: NOP
**format: `%10000000'10000000`**

## Command 1: Play song
**format: `%10000001'1SSSSSSS (Song index)`**

## Command 2: Stop song
**format: `%10000010'10000000`**

## Command 3: Buffer SFXPS CVOL
**format: `%10000011'1LRVVVVV (Left enable, Right enable, Volume)`**

## Command 4: Buffer SFXPS Priority
**format: `%10000100'1PPPPPPP (Priority)`**

## Command 5: Play SFXPS sample
**format: `%10000101'1SSSSSSS (Sample)`**
By default, the priority is $00, the panning is set to center and the volume is $1F

## Command 6~7: Set MLM master volume
**format: `%1000011L'1MMMMMMM (volume LSB, volume MSB)`** 

## Command 8~9: Begin Fade in/out
**format: `%1000100M'1LLLLLL (offset MSB, offset LSB)`**

The offset is a signed 8bit number.<br/>
The offset is added to the current master volume every tick (TODO: TMA or TMB?).<br/>
If a fade out is executed (negative offset), the song will be stopped when the master volume becomes 0.<br/>
An offset equal to 0 stops the fade in/out.

## Command 11: Retrigger SFXPS sample
**format: `%10001011'1SSSSSSS (Sample)`**
Similar to the Play SFXPS sample command, except this prioritizes using channels
that are already playing or have just played the specified sample