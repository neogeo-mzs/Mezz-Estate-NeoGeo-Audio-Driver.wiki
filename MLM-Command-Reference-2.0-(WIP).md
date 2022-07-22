*MOST OF THIS ISN'T FINAL AND IS UNTESTED, IT REFERS TO THE WIP 2.0 BRANCH*

### Command 0: End of event list
**format: `$00`**

this command ends the playback for the current channel

### Command 1: Note off
**format: `$01 %TTTTTTTT (Timing)`**

### Command 2: Change instrument
**format: `$02 %IIIIIIII (Instrument)`**

### Command 3: Wait ticks (byte)
**format: `$03 %TTTTTTTT (Timing-1)`**

This command's range is 1\~256

### Command 5: Set channel volume
**format: `$05 %VVVVVVVV (Volume)`**

### Command 6: Set panning
**format: `$06 %LRTTTTTT (Left on; Right on; Timing)`**

*ADPCM-A and FM only*

### Command 7: Set master volume
**format: `$07 %VVVVVVTT (Volume; Timing)`**

*ADPCM-A only*

### Command 8: Set base time
**format: `$08 %BBBBBBBB (Base Time)`**

### Command 9: Jump to sub-event list
**format `$09 %AAAAAAAA (Address LSB) %AAAAAAAA (Address MSB)`**

Does NOT allow nesting. Do not use this command in a sub event list.
Additionally, each sub event list will start with a standard volume 
($FF) and instrument ($00)

### Command 10: Small position jump
**format: `$0A %OOOOOOOO (Offset)`**

Offset = destination addr. - (current event addr. + 1 + current event argc)

### Command 11: Big position jump
**format: `$0B %AAAAAAAA (Address LSB) %AAAAAAAA (Address MSB)`**

### Command 16\~31: Wait ticks (nibble)
**format: `$1T (Timing-1)`**

This command will wait 1\~16 ticks, since the timing used
is incremented by one. this means that if a 0 is specified, 
one tick will be waited.

### Command 32: Return from sub event list
**format: `$20`**

### Command 36~39: FM TL Set
**format: `%001001OO (Operator) %0TTTTTTT (Tl)`**