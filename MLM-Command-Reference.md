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

### Command 12: Clamped portamento slide 
**format: `$0C %OOOOOOOO (Unsigned pitch offset per tick) %LLLLLLLL (Limit lsb) %LLLLLLLL (Limit msb)`**

The sign of the pitch offset is determined by whether the limit is less than the current pitch (negative offset) or higher (positive offset)

This command can be used, for example, for portamento to note effects.

### Command 13: YM2610 Port A write
**format: `$0D %AAAAAAAA (Address) %DDDDDDDD (Data)`**

### Command 14: YM2610 Port B write
**format: `$0E %AAAAAAAA (Address) %DDDDDDDD (Data)`**

### Command 15: Set timer A frequency
**format: `$0F %AAAAAAAA (timer A MSB) %TTTTTTAA (Timing; timer A LSB)`**

### Command 16\~31: Wait ticks (nibble)
**format: `$1T (Timing-1)`**

This command will wait 1\~16 ticks, since the timing used
is incremented by one. this means that if a 0 is specified, 
one tick will be waited.

### Command 32: Return from sub event list
**format: `$20`**

### Command 33: Pitch Upward slide
**format: `$21 $OO (unsigned pitch Offset per tick)`**

*disables channel's pitch macro*

### Command 34: Pitch Downward slide
**format: `$22 $OO (unsigned pitch Offset per tick)`**

*disables channel's pitch macro*

### Command 35: Reset pitch slide
**format: `$23`**

### Command 36~39: FM TL Set
**format: `%001001OO (Operator) %0TTTTTTT (Tl)`**

### Command 40: Set pitch macro
**format: `%00101000 %IIIIIIII (pointer to Init. data LSB) %IIIIIIII (pointer to Init. data MSB)`**

The values used in the macro are 8bit signed pitch offsets

### Command 41: Set note 
**format `$29 %-NNNNNNN (Note)`**

Like a note event, but does not trigger the note again.

*UNTESTED*

### Command 48~63: Set Volume (byte)

FM, ADPCM:
	**format: `%0011SOOO (Sign bit; Offset)`**

The sign bit signifies whether the offset is positive (cleared) or negative (set). The offset is incremented (if positive) or decremented (if negative) by one; Thus the range is -8\~-1 and 1\~8.
The offset operates based on the YM2610 volume range ($00\~$7F for FM, $00\~$1F for ADPCMA), not the MLM range, this is done by shifting the offset to the left once for FM and thrice for ADPCMA. This is done after the offset is incremented.
WARNING: The volume isn't clamped, it can overflow and underflow! just know that it's stored in a single byte.

SSG:
	**format: `%0011VVVV (Volume)`**

In the case of SSG channels, the volume is set directly. The volume
range is the oned used in SSG registers, 0\~15